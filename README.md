# clLAB Spatial Audio Link Firmware Releases

Official binary firmware releases for **Spatial Audio Link**.

- **Landing page:** https://clyu622.github.io/cllab-link-releases/
- **Latest release (pre-release):** [`v0.1.7`](https://github.com/clyu622/cllab-link-releases/releases/tag/v0.1.7)
- **Direct archive download:** [`spatial-audio-link-v0.1.7-native-full.zip`](https://github.com/clyu622/cllab-link-releases/releases/download/v0.1.7/spatial-audio-link-v0.1.7-native-full.zip) (`3,326,550` bytes)
- **Metadata & checksums:** [`SHA256SUMS`](SHA256SUMS) · [`latest.json`](latest.json)

## Highlights (`v0.1.7`)

- **`0.13.1` TE Monochrome + STAGE UI & Full Navigation Overhaul:** Borderless `#181818` dark tiles on pure black glass, Warm Chalk White (`#F7F3EF`) focus bezel, restrained Signal Orange (`#FF6918`) & Editorial Rose (`#D6799C`) status pins, vivid 24-swatch stage palette, Direct Lit-Trace `LINK · ROUTE` matrix, fixed `ROUTE → FLOW → DECK` back stack, top `StatusBand` `‹` back and `•◦` view-cycle touch zones, and direct 1-tap `LINK · FLOW` `MUTE`.
- **Production `TS-4` Two-Way Clock Sync & Low-Latency `RX DATA`:** Capture-anchored playout (`O2` credit, `±40 µs` phase lock) in production `native-full`, plus decoupled `RX DATA` event path (`0..240 ms` lead & `5/10/20 ms` audio-free cadence) and 5-slot `RX DATA` Core-0 optimization.
- **24-Bit Studio Audio & 6-In 2-Out USB Stability:** Unified `signed_s24` 24-bit capture rounding, ES8390 POR register restoration, 6-in 2-out capture (`ch 1–2 = LINE IN`, `ch 3–4 = RX 1`, `ch 5–6 = RX 2`), verified over `608.10 s` continuous 48 kHz 24-bit full-duplex with `0` underflows/overflows/xruns.
- **Route Persistence (`schema 11`), `CARD` Playback, `FORMAT`, `AUTO OFF`, Panel Proposals & Native USB Host:** Persists `ROUTE` selections (including `NET↑` and `CARD`) and `AUTO OFF` presets across reboot; unlocks `TAKES PLAY` / `ROUTE CARD`, `SYS · CARD FORMAT`, battery-idle `SYS · POWER AUTO OFF`, panel `ACCEPT`/`REJECT` for computer config proposals, bounded BQ27427 gauge auto-recovery, and `SYS · USB ROLE` (`DEVICE` ↔ `HOST`).

> **Settings Reset (`schema 11`):** Upgrading to `0.1.7` resets persisted NVS settings to `0.1.7` factory defaults (`LINE` `+12 dB`, `MIC` `+36 dB`, `LINE OUT` muted at `-40 dB`, `AUTO OFF` `NEVER`). Short device ID and microSD recordings are preserved.

## 4-Step Update Guide

1. Connect **one Link** via USB-C, open `SYS → CONFIG` on the panel, and hold the knob on `ENTER` to enter Maintenance Mode.
2. Open `http://cllab-link.local` (or `http://192.168.7.1`) in Chrome or Edge.
3. On the **UPDATE** tab, pick `spatial-audio-link-v0.1.7-native-full.zip`, verify the version card, and click **Upload and verify on device**.
4. Once `VERIFIED`, hold the knob on `UPDATE` on the panel and keep **RUN ON** for **60 seconds** of normal running to confirm the update.

## Verify Download Checksums

**Linux:**
```bash
sha256sum -c SHA256SUMS
```

**macOS:**
```bash
shasum -a 256 -c SHA256SUMS
```

**Windows (Command Prompt / PowerShell):**
```powershell
certutil -hashfile spatial-audio-link-v0.1.7-native-full.zip SHA256
```
Expected SHA-256: `046f24856dd70a59abf256e0da8d0679c872ee23a41c053d83dd8f3f25e4439d`
