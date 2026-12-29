# clLAB Spatial Audio Link Firmware Releases

Official binary firmware releases for **Spatial Audio Link**.

- **Landing page:** https://clyu622.github.io/cllab-link-releases/
- **Latest release (pre-release):** [`v0.2.2`](https://github.com/clyu622/cllab-link-releases/releases/tag/v0.2.2)
- **Direct archive download:** [`spatial-audio-link-v0.2.2-native-full.zip`](https://github.com/clyu622/cllab-link-releases/releases/download/v0.2.2/spatial-audio-link-v0.2.2-native-full.zip) (`3,006,988` bytes). Keep the ZIP intact. **Do not unzip before uploading.** 上传前请勿解压。
- **Metadata & checksums:** [`SHA256SUMS`](SHA256SUMS) · [`latest.json`](latest.json)

> **Before you update:** read the [release notes](https://github.com/clyu622/cllab-link-releases/releases/tag/v0.2.2). Use the current version on every Link in the room. Save your setup in step 3 (settings format 17).
>
> 更新前请读发布说明。房间里的 Link 都用当前版本。按第 3 步备份设置（格式 17）。

## Update Guide · 更新指南

1. Turn speakers down, stop recording and wait for the take to save. Connect one Link with a USB-C data cable. On the current panel open `MENU → SETUP → ABOUT` and hold `UPDATE MODE` for 0.8 seconds. If the panel differs, follow the release notes for this step. Wait for Link to restart.
   调小音箱，停录并等录音存好。用 USB-C 数据线只接一台 Link。在当前面板打开 `MENU → SETUP → ABOUT`，按住 `UPDATE MODE` 0.8 秒。若面板不同，这一步请看发布说明。等 Link 重启。
2. Open `http://cllab-link.local` (or `http://192.168.7.1`) in Chrome or Edge.
   用 Chrome 或 Edge 打开 `http://cllab-link.local` 或 `http://192.168.7.1`。
3. On the **CONFIG** tab, click **Export link.json** at the bottom of the page under **COMPARISON** and keep the file.
   在 CONFIG 页底部的 COMPARISON 下点 Export link.json，保存文件。
4. On the **UPDATE** tab, pick `spatial-audio-link-v0.2.2-native-full.zip`, verify the version card, and click **Upload and verify on device**. If you see `Project mismatch`, check that you selected the Link archive.
   在 UPDATE 选 `spatial-audio-link-v0.2.2-native-full.zip`，核对版本，点 Upload and verify on device。若出现 `Project mismatch`，先确认选的是 Link 的更新包。
5. When the browser says `VERIFIED` and Link says `CHECKED`, hold `UPDATE` on Link for 0.8 seconds. Keep RUN on through the restart and for 60 seconds of normal running afterwards. Change no setting, map or connection during that minute.
   网页写 `VERIFIED`、机器写 `CHECKED` 后，在机器上按住 `UPDATE` 0.8 秒。保持 RUN 开着，重启后正常运行 60 秒。这一分钟别改设置、映射或连接。
6. Open `MENU → SETUP → ABOUT`. Wait for `CHECKING` to clear and check that `FIRMWARE` shows `0.2.2`. If the old version returns, the update did not finish.
   打开 `MENU → SETUP → ABOUT`，等 `CHECKING` 消失，确认 `FIRMWARE` 显示 `0.2.2`。若回到原版本，更新就没完成。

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
certutil -hashfile spatial-audio-link-v0.2.2-native-full.zip SHA256
```
Expected SHA-256: `5a01cdd041dd1b135dcebc2a67123592f8c8c3caf541dbeb1b9c38a277aa9fb3`
