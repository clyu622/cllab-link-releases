# clLAB Spatial Audio Link Firmware Releases

Official binary firmware releases for **Spatial Audio Link**.

- **Landing page:** https://clyu622.github.io/cllab-link-releases/
- **Latest release (pre-release):** [`v0.1.6`](https://github.com/clyu622/cllab-link-releases/releases/tag/v0.1.6)
- **Direct archive download:** [`spatial-audio-link-v0.1.6-native-full.zip`](https://github.com/clyu622/cllab-link-releases/releases/download/v0.1.6/spatial-audio-link-v0.1.6-native-full.zip) (`3,204,649` bytes)
- **Metadata & checksums:** [`SHA256SUMS`](SHA256SUMS) · [`latest.json`](latest.json)

## Highlights (`v0.1.6`)

- **`0.13` TE Studio Deck + STAGE UI:** Reclaimed studio layout with unified `VOL / NAV / EDIT / OFF` encoder grammar, in-place `LINK · FLOW` output monitor, `LINK · ROUTE` matrix, and Down–Up touch lock.
- **6-In 2-Out USB Audio:** USB capture provides `ch 1–2 = LINE IN`, `ch 3–4 = RX 1`, and `ch 5–6 = RX 2` alongside stereo playback.
- **Independent Input Gains (`-12..+48 dB`):** Separate persisted gains for `LINE` (`+12 dB` default) and `MIC` (`+36 dB` default).
- **Audio Clocking:** APLL I2S clock source and updated codec initialization.
- **Self-Service `.zip` Browser OTA:** Connect via USB-C, open `http://cllab-link.local` or `http://192.168.7.1`, and upload the `.zip` archive directly.

> **Settings Reset (`schema 10`):** Upgrading to `0.1.6` resets persisted NVS settings to `0.1.6` factory defaults (`LINE` `+12 dB`, `MIC` `+36 dB`, `LINE OUT` muted at `-40 dB`). Short device ID and microSD recordings are preserved.

## 4-Step Update Guide

1. Connect **one Link** via USB-C, open `SYS → CONFIG` on the panel, and hold the knob on `ENTER` to enter Maintenance Mode.
2. Open `http://cllab-link.local` (or `http://192.168.7.1`) in Chrome or Edge.
3. On the **UPDATE** tab, pick `spatial-audio-link-v0.1.6-native-full.zip`, verify the version card, and click **Upload and verify on device**.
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
certutil -hashfile spatial-audio-link-v0.1.6-native-full.zip SHA256
```
Expected SHA-256: `f12082115054c5bc0739c01cabc5413ee1fc4a2723d432681767e4f1a0c50426`
