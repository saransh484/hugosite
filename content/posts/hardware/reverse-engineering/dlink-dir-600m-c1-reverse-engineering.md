---
title: "Reverse-Engineering & Modernizing a D-Link DIR-600M C1 (UART, Desoldering SPI Flash, ESP32 Recovery & Bare-Metal Bootloader)"
date: 2026-12-29T02:46:00+05:30
draft: false
subject: "Hardware"
topic: "Reverse Engineering"
weight: 1
tags:
  - hardware-hacking
  - reverse-engineering
  - embedded
  - rtl8196e
  - esp32
  - firmware
  - homelab
description: "How I cracked a 2019 RTL8196E router firmware, hit a white screen from hardcoded flash slots, desoldered its 2 MB SPI NOR chip, recovered it with an ESP32-CAM, and built OpenBox 600M — a zero-dependency dark-mode UI."
summary: "How I cracked a 2019 RTL8196E router firmware, hit a white screen from hardcoded flash slots, desoldered its 2 MB SPI NOR chip, recovered it with an ESP32-CAM, and built OpenBox 600M — a zero-dependency dark-mode UI."
---
Every homelabber has at least one dusty ISP/budget router sitting in a drawer. Mine was a **D-Link DIR-600M Rev. C1** (`AP699E9N.BW6-4`, firmware `V3.08`, built May 29, 2019). The original UI looks straight out of 2006, and I wanted to find out: *how far can you push this tiny router?*

What started as "maybe I'll add dark mode" turned into a full-blown hardware hacking saga:

- Correcting wrong hardware specs floating around the web
- Writing a custom LZMA1 decoder for a non-standard compressed kernel stream
- Soldering UART pads and taking checksum-verified flash backups without desoldering
- Soft-bricking the UI to a blank white screen because of **28 hardcoded flash pointers**
- Discovering CLI TFTP was broken on stock firmware — then **desoldering the 2 MB SOIC-8 SPI NOR flash chip**
- Building a **3.3V ESP32-CAM SPI flasher**, debugging a sneaky `BEB6C14C` CRC32 erase bug, and bringing the router back to life
- Releasing **[OpenBox 600M](https://github.com/saransh484/openbox-600m/blob/main/README.md)** — a drop-in dark-mode UI with 1-click DNS presets, inline SVG charts, and live hardware verification
- And finally, catching the hidden `<RealTek>` bootloader monitor so future **bare-metal experiments require zero soldering**

Here is the full technical story, every dead end included.

---

## 1. Opening the Case: Forget What the Internet Says

Multiple specs online claim the DIR-600M has 4 MB flash and 32 MB RAM. Cracking the enclosure open immediately told a very different story:

| Component | Chip / Marking | Verified Spec |
| :--- | :--- | :--- |
| **SoC** | `RTL8196E` | Realtek Lexra `RLX4181` (MIPS BE, 380 MHz, 379.28 BogoMIPS), embedded 5-port 10/100 switch |
| **Wi-Fi** | `RTL8188ER` | PCIe (`10ec:8179`), 2.4 GHz 1×1 802.11b/g/n |
| **RAM** | `EM638165TS-6G` | EtronTech 64 Mbit = **8 MB** SDRAM, 3.3V, TSOP-54 *(Pin 36 is `NC`)* |
| **Flash** | `GD25Q16B` (`25Q16BSIG`) | GigaDevice 16 Mbit = **2 MB** SPI NOR, 3.3V, SOIC-8, JEDEC `C8 40 15` |

That immediately ruled out stock OpenWrt, local WireGuard, HTTPS, and AdGuard Home:

1. **Tiny footprint:** 2 MB flash and 8 MB RAM total.
2. **Lexra CPU quirk:** The `RLX4181` core is big-endian MIPS *missing* hardware unaligned load/store instructions (`lwl`, `lwr`, `swl`, `swr`).
3. **Closed-source Wi-Fi & RTOS:** Stock firmware isn't Linux or eCos — it's Realtek's proprietary **`rsdk-1.5.7` RTOS**, flattened into a single binary loaded at `0x80000000`, with a closed-source `RTL8188ER` radio driver (`88ER-2013-09-29-r3062(*)`).

So instead of chasing an impossible OpenWrt port on stock chips, I aimed for what *is* feasible and genuinely useful: **understand the firmware completely, modernize the entire Web UI into a fast zero-dependency dark console, and unlock a clean path to bare-metal tinkering.**

---

## 2. Cracking the Firmware Image

### The 71-Byte `DIR600M` Upload Header (`0x00–0x46`)

Before writing a byte back to a router, you need to understand its header and checksum rules. Using [`fw_tool.py`](https://github.com/saransh484/openbox-600m/blob/main/fw_tool.py), I mapped every field of the stock V3.08 `.img` file:

| Offset | Length | Value / Meaning |
| :--- | :---: | :--- |
| `0x00–0x06` | 7 B | `"DIR600M"` upload magic *(stripped when flashed to `0xBFC10000`)* |
| `0x07–0x0A` | 4 B | `0xA0000003` (`imgHdr.key` — LZMA-compressed OSK image) |
| `0x0B–0x0E` | 4 B | `0x80000000` (SDRAM decompression load address) |
| `0x0F–0x12` | 4 B | `payload_len` (`file_size - 0x47`) |
| `0x13–0x16` | 4 B | `0x802B81A8` (MIPS entry stub) |
| `0x17–0x18` | 2 B | **RFC 1071 16-bit BE ones'-complement checksum** of `img[0x47:]` (`~fold16`) |
| `0x19` | 1 B | `0x05` flag byte |
| `0x1A–0x32` | 25 B | Build `ctime()` string + `\0` |
| `0x33–0x3D` | 11 B | `"router.img\0"` |
| `0x3E` | 1 B | `0x00` pad |
| `0x3F–0x42` | 4 B | `web_len` (`0x0002B40C` = `177,164` B — length of Stream 1) |
| `0x43–0x46` | 4 B | `0xBFC10000` (target flash write address) |

### Stream 1 (Web UI): The Hidden 18-Byte Prefix

Right after the 71-byte header sits **Stream 1**: **28 concatenated LZMA1 chunks** (`5D 00 00 80 00`, each ≤ 32,758 B uncompressed) holding all **90** HTML, JS, CSS, and image files.

During round-trip verification, my unpacked-then-repacked output kept coming up **486 bytes short**. That wasn't random: `27 × 18 = 486` — every LZMA chunk begins with a literal 18-byte marker header:

```text
13<@>&&*&&en**&**\n
```

Once `fw_tool.py` framed every chunk with that header, Stream 1 round-tripped cleanly.

### Stream 2 (OSK Core): Why `liblzma` Rejected It

Immediately following Stream 1 sits **Stream 2** — the entire compressed RTOS binary (`1,063,731` B compressed). Trying to unpack it with standard `liblzma` failed immediately (`Input format not supported` / `Internal error`).

The reason was its LZMA1 properties byte: **`0x6F`** (`lc=3, lp=2, pb=2`). Standard `liblzma` rejects streams where `lc + lp > 4` — and `3 + 2 = 5`. Writing a small standalone C LZMA1 decoder decoded all **`2,871,384` bytes (`0x2BD058`)** cleanly and revealed the embedded build config (`config.func`):

```text
CONFIG_RUN_ON_FLASH=n
CONFIG_HTTPS_SUPPORT=n
CONFIG_DROPBEAR=n
CONFIG_HTTP_MAINTAIN_ONLY_ONE_CLIENT=y
CONFIG_CHECK_IMAGE_SIG=y
CONFIG_LZMA_MULTI_LANGUAGE_HTML=y
```

That single flag — **`CONFIG_HTTP_MAINTAIN_ONLY_ONE_CLIENT=y`** — explained *so much* about why the stock UI felt sluggish: the embedded HTTP server literally serves one client connection at a time.

### Complete 2 MB Flash Layout (`0xBFC00000–0xBFFFFF`)

*(The same 2 MB SPI NOR chip is also aliased at `0xBD000000–0xBD1FFFFF`.)*

```mermaid
flowchart LR
    B["0x000000 (40 KB)<br/>bootcode"] --> H["0x00A000 (8 KB)<br/>hwcfg (RF cal / MACs)"]
    H --> SD["0x00C000 (8 KB)<br/>swdef (defaults)"]
    SD --> G["0x00E000 (8 KB)<br/>gap"]
    G --> FW["0x010000 (~1.24 MB)<br/>imgHdr + Stream 1 + Stream 2"]
    FW --> U["0x140000 (~736 KB)<br/>unused / erased on boot"]
    U --> SC["0x1F8000 (32 KB)<br/>swcfg (runtime config)"]
```

*(Note: stock firmware actually calls `eraseUnusedFlash fromSector=0xbfd40000` on every boot, wiping `0x140000–0x1F7FFF` automatically.)*

---

## 3. Soldering UART & Zero-Desolder Backups

On the PCB there's an unpopulated UART header. I soldered pins for **`TX`, `RX`, and `GND`** (leaving the **`3.3V` pin disconnected** — let the router power itself!) and hooked up a 3.3V USB-to-TTL adapter at **`115200` baud, 8N1**.

Powering it on dumped the entire boot sequence — including the SPI chip probe (`GD25Q16`), memory pool creation (`5,517,224` B), task registrations (`CFGTASK`, `CLITASK`, `XTCPIP`, `EWSTSK`, `TFTPD`, `Telnet`, etc.), and the RTL8188ER PCIe probe.

Even better, logging into the UART console drops you into a privileged **`AP#`** CLI with commands like:

- `memory show <addr> length <len>` — dump raw memory / memory-mapped SPI flash
- `chksum <addr> <len>` — compute the router's own 16-bit `fold16` checksum
- `show web`, `show memory`, `show version`
- `tftp`, `copy`, `xfile`, `ping`, `trace`, `ethmirror`, `capture`, `led`

Using [`uart_backup.ps1`](https://github.com/saransh484/openbox-600m/blob/main/uart_backup.ps1), I dumped all **4 unique flash regions** (88 KB total) directly over UART and verified every single one against the router's live `AP#chksum`:

| Region | Address | Size | Checksum Match |
| :--- | :--- | :---: | :---: |
| `bootcode` | `0xBFC00000` | `40,960` B | ✅ `0xB3D5` |
| `hwcfg` | `0xBFC0A000` | `8,192` B | ✅ `0x24EA` |
| `swdef` | `0xBFC0C000` | `8,192` B | ✅ `0x1C5A` |
| `swcfg` | `0xBFDF8000` | `32,768` B | ✅ `0x3344` |

Combining those dumps with the stock firmware payload gave me a complete, checksum-verified **2 MB full recovery image** (`2,097,152` B, payload `fold16 = 0x6A57`) before modifying a single byte on the router.

---

## 4. Building OpenBox 600M (Zero-Dependency Dark UI)

With a full backup safe on disk, I extracted all 90 Web UI files into `webui/` and built [`preview.py`](https://github.com/saransh484/openbox-600m/blob/main/preview.py) — a lightweight local Python server that mocks Realtek's `<VWS_FUNCTION>` and `<VWS_SCREEN>` template tags so I could iterate on the UI in Chrome without flashing every 2 minutes.

### Key Upgrades & Fixes
- **Offline dark theme (`stylemain.css`):** Zero external fonts or CDNs. Added `!important` overrides to squash legacy inline `bgcolor="#b7b7b7"` / `#C0C0C0` table cells.
- **Faster on single-client HTTP:** Removed the random-query `*help.htm?rnd=...` extra script fetch and the `300 ms` blank-page hide delay on navigation.
- **1-Click DNS Presets (`menu.js`):** Injected directly into both `lan.htm` and `wan.htm` for **Cloudflare** (`1.1.1.1` / `1.0.0.1`), **AdGuard** (`94.140.14.14` / `94.140.15.15`), **Quad9** (`9.9.9.9` / `149.112.112.112`), and **Google** (`8.8.8.8` / `8.8.4.4`).
- **Fixed login double-MD5 bug (`login.htm`):** On the stock login form, retrying a failed password re-hashed the already-MD5'd value in `#password`. Separating the visible `#pwView` input from a hidden `#password` field — plus adding a `Show`/`Hide` toggle — fixed it permanently.
- **Inline SVG traffic chart (`stats.htm`):** Zero-dependency RX/TX bar chart that also handles the stock table's `LAN1` `rowspan="4"` quirk cleanly as `LAN1-4`.
- **Rebranded & decluttered:** Renamed to **OpenBox 600M**, fixed `MAC Filter` sidebar highlighting (`GetSidepos()` URL-first match), wrapped `routetbl.htm` in the main app shell, rebuilt `version.htm` in full dark mode, fixed `ddns.htm`'s wrong `<title>` (with a CGNAT note), and removed dead `Guest Wi-Fi` (`form2WlanGuestSetup.cgi` missing in core) and empty `System Log` (`xsyslogtable` unpopulated on stock).

### Screenshots

*(Rendered via `preview.py` using mock placeholder data — no real device info.)*

![OpenBox 600M dark login card](https://raw.githubusercontent.com/saransh484/openbox-600m/main/docs/screenshots/login.png)

![OpenBox 600M status dashboard with KPI cards](https://raw.githubusercontent.com/saransh484/openbox-600m/main/docs/screenshots/status.png)

![LAN DHCP settings with Cloudflare, AdGuard, Quad9, and Google DNS presets](https://raw.githubusercontent.com/saransh484/openbox-600m/main/docs/screenshots/lan-dns.png)

![Inline SVG RX/TX traffic chart and interface statistics table](https://raw.githubusercontent.com/saransh484/openbox-600m/main/docs/screenshots/stats.png)

![DHCP clients page with KPIs and live search filter](https://raw.githubusercontent.com/saransh484/openbox-600m/main/docs/screenshots/dhcp-clients.png)

---

## 5. The White-Screen Bug (And the 28-Slot Discovery)

I repacked my first DarkUI build (`v0`, 24 LZMA chunks), uploaded it, watched the upgrade dots march across UART, and rebooted.

The kernel booted perfectly:

```text
OSK image found src=0xbd03646c
decompress
startBuf=0xbd036479, compressedSize=1063731, outBuf=0x80000000, outSizeFull=2871384
  ok!
```

Then I opened `http://192.168.0.1/` and got... **a solid white screen.** `login.htm` was completely blank.

### What Happened?

First, Stream 2 has to stay **4-byte aligned** on Lexra MIPS (so we initially padded to `0xBD03646C`). That let the kernel boot — *but* digging deeper into `stream2.bin` uncovered the real killer:

> **Stream 2 hardcodes all 28 Stream 1 chunk flash addresses** (`0x9FC10040–0x9FC3AA79`) in `all_htm[0..27]` (`0x23DB1C`) and in the internal web page table (`0x1880C4`).

Changing chunk count from 28 to 24 — or shifting *any* chunk by even a single byte — made the embedded HTTP server read garbage offsets instead of HTML.

### The Permanent Fix: [`slot_pack.py`](https://github.com/saransh484/openbox-600m/blob/main/slot_pack.py)

Instead of repacking Stream 1 as one sliding blob, I wrote a **surgical 28-slot packer**:

1. Keep **all 28 chunks** at their **exact stock flash addresses and slot sizes**.
2. Keep **all 90 files** inside their original stock chunk index.
3. Keep unmodified chunks **byte-for-byte identical** to stock.
4. Compress modified chunks with `LZMA_PROPS_MAX` (`preset 9 | EXTREME`), verify `len <= stock_slot_size`, and zero-pad spare bytes inside the slot.
5. Keep **Stream 2 completely untouched** at its exact stock offset **`0xBD03B44C`**.
6. Keep total image size strictly equal to stock: **`1,240,979` bytes**.

To make every edited file fit its fixed slot budget, I added safe CSS/HTML/JS minification, split `menu.js` across Chunks 3 → 4 and `login.htm` across Chunks 17 → 18, moved `renderChart()` into `menu.js`, trimmed 13 unused `*help*.htm` stubs, and left `wizard_*.htm` untouched (Chunks 21–24).

---

## 6. The Recovery Saga: Desoldering the `25Q16BSIG` & Building an ESP32-CAM Flasher

With a fixed slot-packed image ready, I just needed to flash it back onto the white-screened router. Easier said than done:

1. **Web UI:** Dead (blank `login.htm`).
2. **`AP#tftp get` & `AP#copy tftp://... flash`:** Both aborted immediately with `tftp open file ... error` (`ERROR code=0` on Block 1) across every filename and port layout I tried. `debug tftp` printed nothing.
3. **Router's `TFTPD`:** Read-only (`Access violation.` on writes).

Time for hardware surgery.

### Why You Can't Just Clip Onto It In-Circuit

I tried probing the `25Q16BSIG` in-circuit first with a spare **AI-Thinker ESP32-CAM** (3.3V native — no level shifters needed!). Here's what it returned:

- MISO unplugged: `ID 00 00 00`
- MISO plugged in: `ID FF FF FF`
- After replugging: `ID 4C 7F 0F`

Classic in-circuit SPI failure: powering the flash chip back-powers the `RTL8196E` SoC through its rails/pins, pulling the SPI bus into contention. Lifting *only* Pin 8 (`VCC`) isn't safe either — the chip can still phantom-power through ESD protection diodes on `CS#`/`CLK`/`MOSI`, and bending one SOIC-8 leg risks snapping it off permanently.

### Desoldering & Wiring the ESP32-CAM

I carefully desoldered all 8 pins of the `25Q16BSIG` from the PCB and wired it straight to my AI-Thinker ESP32-CAM (any standard 3.3V ESP32 works — I just happened to have an ESP32-CAM lying around, so I moved `MISO` off `IO4` to avoid its onboard flash LED):

| ESP32-CAM Pin | `25Q16BSIG` Pin | Function |
| :--- | :--- | :--- |
| `IO15` | Pin 1 (`CS#`) | Chip Select *(10 kΩ pull-up to 3.3V handy)* |
| `IO12` | Pin 2 (`SO / MISO`) | Native HSPI MISO *(no LED!)* |
| `3V3` | Pin 3 (`WP#`) | Write Protect (pulled high) |
| `GND` | Pin 4 (`GND`) | Ground |
| `IO13` | Pin 5 (`SI / MOSI`) | MOSI |
| `IO14` | Pin 6 (`SCLK`) | Clock |
| `3V3` | Pin 7 (`HOLD#`) | Hold (pulled high) |
| `3V3` | Pin 8 (`VCC`) | Power (3.3V) |

*(Remove the microSD card first! There's also an alternative [`uno_spi_flasher/`](https://github.com/saransh484/openbox-600m/blob/main/uno_spi_flasher/uno_spi_flasher.ino) sketch if you only have a 5V Arduino Uno — just add 5V→3.3V logic shifters or resistor dividers on `D10`, `D11`, and `D13`.)*

The very first JEDEC probe off the board came back crystal clear:

```text
JEDEC ID: ID C8 40 15
```

### The Sneaky `BEB6C14C` CRC32 Bug

I ran `esp32_flash_tool.py COM4 flash-fw` to erase and write the 19 blocks (`0x010000..0x140000`). After 323.8 seconds:

```text
Expected CRC32: 0EC5B933
Flash    CRC32: CRC 858CF869
```

Checking block-by-block revealed **16 of 19 blocks were BAD**, and block `0x010000` consistently returned CRC **`BEB6C14C`**.

Dumping the first 64 bytes with `dump-hdr` told the whole story instantly:

```text
EXP: a0 00 00 03 80 00 00 00 00 12 ef 4c 80 2b 81 a8 ...
GOT: ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ...
```

**`BEB6C14C`** turned out to be the *exact* CRC32 of block `0x010000` with **only its first 256-byte page (`0x010000–0x0100FF`) still erased (`0xFF`)**!

The root cause was a subtle timing bug on jumper wires: right after issuing the 64 KB block erase command (`0xD8`, which takes ~150–500 ms on a `GD25Q16`), a single glitched status-register read made `waitBusy()` think `WIP == 0` early. So page 0 was written while the chip was still busy erasing — and silently dropped!

I hardened [`esp32_spi_flasher/esp32_spi_flasher.ino`](https://github.com/saransh484/openbox-600m/blob/main/esp32_spi_flasher/esp32_spi_flasher.ino) with four defenses:

1. **Lowered SPI clock to `100 kHz`** and set **`GPIO_DRIVE_CAP_0`** (tames ringing on dupont wires).
2. **`waitBusy(200)`** — waits 200 ms after a 64 KB erase and requires **3 consecutive valid `status != 0xFF && (status & 0x01) == 0` reads**.
3. **`writeEnable()` verification** — loops up to 5 times confirming the `WEL` bit (`0x02`) actually latched.
4. **Per-page 256-byte readback verify** with retries immediately after every write.

Then I ran `esp32_flash_tool.py COM4 fix-fw` to rewrite *only* the 16 bad blocks. Every single one passed on the first try:

```text
Final full CRC32: exp=0EC5B933  got=CRC 0EC5B933
[SUCCESS] Repaired & full CRC32-verified!
```

I soldered the `25Q16BSIG` back onto the board, plugged in power, and watched UART print:

```text
OSK image found src=0xbd03b44c
decompress
startBuf=0xbd03b459, compressedSize=1063731, outBuf=0x80000000, outSizeFull=2871384
  ok!
```

**First clean boot into the new dark-mode UI!**

---

## 7. Live Audit, Polish & Final Release

Once the router was alive, I logged in and audited all **27 live pages** — every single one returned `HTTP 200 OK` with zero unexpanded `<VWS_>` tags. Testing on real silicon also caught a handful of tiny quirks that mock previews hid:

- `version.htm` still had legacy `#757575` grey styling and GIFs → rebuilt in full dark mode (and freed `+1,634 B` in Chunk 7).
- `routetbl.htm` was a bare popup without the app shell → wrapped cleanly inside `mainTableStart()`.
- `stats.htm` had the `LAN1` `rowspan="4"` layout quirk → labeled cleanly as `LAN1-4`.
- Clicking **MAC Filter** highlighted **Advanced Wireless** → fixed `GetSidepos()` to match URL first.
- `Guest Wi-Fi` and `System Log` pointed at missing/empty backend handlers → removed from the sidebar.
- Added the **1-click DNS presets** (Cloudflare, AdGuard, Quad9, Google) right inside `menu.js`.

Final repacked release image:

- **File:** [`DIR-600M-C1-DarkUI.img`](https://github.com/saransh484/openbox-600m/blob/main/DIR-600M-C1-DarkUI.img) (`1,240,979` B exact, 28/28 slots verified, Stream 2 untouched at `0xBD03B44C`)
- **Header Checksum:** `0xCBB3`
- **SHA-256:** `A59388409910335E1FF2714FCC184CD2036988EF53A5CBC53F6FEBCE00435CE1`
- **Upgrade method:** Normal browser upload via `http://192.168.0.1/upload.htm` — **no soldering needed** on any `DIR-600M Rev. C1`!

---

## 8. Bonus: Unlocking `<RealTek>` for Zero-Soldering Bare-Metal Hacking

Before wrapping up, I decompressed **`bootcode` Stage 2** from my UART backup (LZMA1 `prop=0x5D` at offset `0x1430`, `60,336` B uncompressed, executes at `0x80400000`). Inside sits a full interactive **`<RealTek>`** monitor with 10 commands:

- `LOADADDR <addr>` — set TFTP receive RAM address
- `J <addr>` — jump directly to code in RAM (**zero flash writes!**)
- `FLR` / `FLW` — raw SPI flash read/write
- `MDIOR` / `MDIOW`, `PHYR` / `PHYW`, `PORT1`, `?`
- Plus a built-in **TFTP server** at **`192.168.0.1`** (`0xC0A80001`).

Disassembling the `ESC` (`0x1B`) check explained why hitting it manually felt impossible: `bootcode` checks for `ESC` inside a tiny window *after* printing `OSK image found` / `mapping IMEM/DMEM`. Writing [`enter_realtek.py`](https://github.com/saransh484/openbox-600m/blob/main/enter_realtek.py) (spamming `0x1B` every 10 ms on power-cycle, then releasing `COM4`) caught `<RealTek>` cleanly on the very first try and verified `LOADADDR 80000000` live on hardware.

Even better, Stage 2's OSK loader only checks `imgHdr.key == 0xA0000003` — no cryptographic signature lock. That opens the door for **Part 2**: a **zero-soldering bare-metal `RTL8196E` homelab bench appliance** (TCP↔UART serial console server with a 1 MB RAM boot-log buffer, ICMP watchdog + Wake-on-LAN + plain-HTTP `ntfy` alerts, hardware `RTL865x` port-mirroring TAP, and a built-in `/flash` switcher to flip right back to `OpenBox 600M` or stock in the browser).

Verified `RTL8196E` MMIO bases straight from `bootcode` Stage 2:

| Peripheral | Base Address |
| :--- | :--- |
| System / Clocks / Pinmux | `0xB8000000` |
| SDRAM / SPI Flash Ctrl | `0xB8001000` / `0xB8001200` |
| UART0 (16550-compatible) | `0xB8002000` (`THR/RBR` `+0x00`, `LCR` `+0x0C`, `LSR` `+0x14`) |
| Interrupts / Timers / WDT | `0xB8003000` / `0xB8003110` |
| GPIO (LEDs / Buttons) | `0xB8003508–0xB8003528` |
| 5-Port 10/100 Switch ASIC | `0xBB800000` / `0xBB804000` |

---

## 9. Lessons Learned

1. **Always verify silicon with your own eyes.** Don't trust online spec sheets — the DIR-600M C1 really is 2 MB / 8 MB `rsdk-1.5.7`.
2. **Back up and checksum *before* modifying anything.** Four tiny UART dumps (88 KB) saved the entire project.
3. **Hardcoded flash offsets are a silent trap.** Just because a kernel prints `decompress ok!` doesn't mean its embedded HTTP table survived repacking.
4. **Never trust a single status-register read on jumper wires.** Slow SPI (`100 kHz`), low drive strength, `WEL` checks, `3× WIP == 0`, and per-page readback turned a flaky breadboard flasher into a rock-solid recovery tool.
5. **Your factory bootloader is a superpower.** Discovering `<RealTek>` + `LOADADDR` + `J` turned a painful desolder-to-flash workflow into a 5-second zero-soldering RAM loop.

---

*Full source code, packer scripts, ESP32/Arduino flashers, screenshots, and the prebuilt `DIR-600M-C1-DarkUI.img` are available in the repository — see [README.md](https://github.com/saransh484/openbox-600m/blob/main/README.md). Only flash on **D-Link DIR-600M Rev. C1** (`AP699E9N.BW6-4_HW_V1.00`).*
