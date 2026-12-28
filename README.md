# clLAB Spatial Audio Link Firmware Releases

Official binary firmware releases for **Spatial Audio Link**.

- **Landing page:** https://clyu622.github.io/cllab-link-releases/
- **Latest release (pre-release):** [`v0.2.1`](https://github.com/clyu622/cllab-link-releases/releases/tag/v0.2.1)
- **Direct archive download:** [`spatial-audio-link-v0.2.1-native-full.zip`](https://github.com/clyu622/cllab-link-releases/releases/download/v0.2.1/spatial-audio-link-v0.2.1-native-full.zip) (`2,858,204` bytes). Keep the ZIP intact. **Do not unzip before uploading.** 上传前请勿解压。
- **Metadata & checksums:** [`SHA256SUMS`](SHA256SUMS) · [`latest.json`](latest.json)

> **Before you update:** read the [release notes](https://github.com/clyu622/cllab-link-releases/releases/tag/v0.2.1). An update can reset saved settings (this image stores settings in format 17): save yours first (step 3). Update all the Links of a room together: two versions may not hear each other.
>
> 更新前请读发布说明。设置可能重置（本版格式为 17），先按第 3 步备份。同一房间的 Link 请一起更新，否则可能互相听不到。

## Update Guide · 更新指南

1. Connect **one Link** via USB-C. On the panel open `SYS → CONFIG` (Link 0.1) or `MENU → SETUP → ABOUT → UPDATE` (Link 0.2), and hold `ENTER` (on 0.1 with the knob) to enter Maintenance Mode.
   用 USB-C 只接一台 Link。打开 SYS → CONFIG（0.1）或 MENU → SETUP → ABOUT → UPDATE（0.2），长按 ENTER（0.1 按住旋钮），重启进入维护模式。
2. Open `http://cllab-link.local` (or `http://192.168.7.1`) in Chrome or Edge.
   用 Chrome 或 Edge 打开 `http://cllab-link.local` 或 `http://192.168.7.1`。
3. On the **CONFIG** tab, click **Export link.json** at the bottom of the page under **COMPARISON** and keep the file.
   在 CONFIG 页底部的 COMPARISON 下点 Export link.json，保存文件。
4. On the **UPDATE** tab, pick `spatial-audio-link-v0.2.1-native-full.zip`, verify the version card, and click **Upload and verify on device**. Link 0.1.6 and 0.1.7 show a yellow `Project mismatch` there. This warning is a false alarm on those pages. Continue the upload.
   在 UPDATE 选 `spatial-audio-link-v0.2.1-native-full.zip`，核对版本，点 Upload and verify on device。0.1.6 和 0.1.7 网页上的黄色 Project mismatch 是误报，可继续上传。
5. Once `VERIFIED`, hold the knob on `UPDATE` on the panel and keep **RUN ON** for **60 seconds** of normal running to confirm the update. Change no setting, map or Link in that minute.
   看到 VERIFIED 后，在 Link 的 UPDATE 上长按旋钮。保持 RUN ON，让设备正常运行 60 秒，确认更新。这一分钟里先别改设置和映射，也别接或放 Link。
6. If settings reset, return to maintenance mode. In CONFIG → AFTER THE UPDATE, choose your file and press Put back for name, colour, screen light, rest time and the LINE and laptop mix levels. For maps, import under FILE and check COMPARISON before Save to device. A map list replaces all maps. The file can also set LINE and PHONES output levels.
   若设置重置，重进维护模式。在 CONFIG → AFTER THE UPDATE 选文件，点 Put back，恢复名称、颜色、亮度、熄屏时间和 LINE、电脑的混音电平。要恢复映射，在 FILE 导入，核对 COMPARISON，再点 Save to device。映射列表会替换全部映射，文件也可改变 LINE 和 PHONES 音量。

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
certutil -hashfile spatial-audio-link-v0.2.1-native-full.zip SHA256
```
Expected SHA-256: `866e2ec1c546fb69952807eb4df90e7f4e6beed82468d019a6fe387c624a90cd`
