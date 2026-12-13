<div align="center">

<img src="assets/icon-only.png" alt="Digiwall icon" width="120">

# Digiwall

**Your private files, sealed in a password-protected ZIP.**

![Version](https://img.shields.io/badge/Version-1.0.0-blue)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Encryption](https://img.shields.io/badge/Encryption-AES--256-6750A4)
![Offline](https://img.shields.io/badge/Works-Offline-0F6B4F)
![Capacitor](https://img.shields.io/badge/Capacitor-7-119EFF?logo=capacitor&logoColor=white)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

An offline Android app that locks photos, videos, music and fonts.<br>
No account, no ads, no trackers.

</div>

---
## Supported files

**76 extensions** across images, audio, video and fonts.

<details>
<summary><b>Images (27)</b></summary>

<br>

`.ai` `.arw` `.avif` `.bmp` `.cr2` `.cr3` `.dng` `.eps` `.gif` `.heic` `.heif` `.ico` `.jpeg` `.jpg` `.nef` `.orf` `.pef` `.png` `.psd` `.raw` `.rw2` `.sr2` `.svg` `.tif` `.tiff` `.webp` `.xcf`

</details>

<details>
<summary><b>Audio (19)</b></summary>

<br>

`.aac` `.ac3` `.aif` `.aiff` `.alac` `.amr` `.ape` `.dsd` `.flac` `.m4a` `.m4b` `.mp3` `.oga` `.ogg` `.opus` `.pcm` `.wav` `.wma` `.wv`

</details>

<details>
<summary><b>Video (20)</b></summary>

<br>

`.3g2` `.3gp` `.avi` `.braw` `.flv` `.m2ts` `.m4v` `.mkv` `.mov` `.mp4` `.mpeg` `.mpg` `.mts` `.mxf` `.ogv` `.r3d` `.ts` `.vob` `.webm` `.wmv`

</details>

<details>
<summary><b>Fonts (10)</b></summary>

<br>

`.afm` `.dfont` `.eot` `.otf` `.pfb` `.pfm` `.ttc` `.ttf` `.woff` `.woff2`

</details>

Files with other extensions are also accepted if your phone reports them as image, audio, video or font. All other files are skipped.

## Lock and unlock

| To lock | To unlock |
|---|---|
| 1. Tap **Add** and pick files | 1. Open the **Unlock** tab |
| 2. Set a password, or tap **Suggest** | 2. Choose your ZIP |
| 3. Tap **Create locked ZIP** | 3. Enter the password and tap **Unlock** |
| 4. Tap **Save ZIP** | 4. Tap **Save** or **Save all** |

**Save all** creates a ZIP without a password, so store it carefully.

## Choose your protection

| Mode | Best for | Minimum password |
|---|---|---|
| Standard | Opening in 7-Zip, WinZip and similar tools | 12 characters |
| High Security | Stronger protection (600,000 rounds), opens only in Digiwall | 8 characters |

Turn on **Hide File Name** to keep your file names out of sight.

## Good to know

- A forgotten password **cannot be recovered**.
- One ZIP holds about 1 GB of files.
- Your original files are never deleted.
- Standard mode uses lighter key derivation, so pick a long password.

## Get the app

Open the [Actions](../../actions) tab, select the latest successful **Build Digiwall APK** run and download `digiwall-debug-apk` (GitHub sign-in required). This is a debug build.

<details>
<summary><b>Build it yourself</b></summary>

<br>

You need Node.js 22, JDK 21 and the Android SDK.

```bash
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
cd android && ./gradlew assembleDebug
```

</details>

---

<div align="center">

## Developer

<img src="www/developer.jpg" alt="Pushpam Kumar" width="100">

**Pushpam Kumar**<br>
[Email](mailto:pushpam010203@gmail.com) · [Instagram](https://instagram.com/realpushpam) · [X](https://x.com/realpushpam)

Released under the [MIT License](LICENSE).

</div>
