<div align="center">

<img src="fastlane/metadata/android/en-US/images/icon.png" width="160" height="160" alt="Digiwall icon" />

# Digiwall

### Private File Locker for Android

Lock photos, videos, music and fonts in AES-256 password-protected ZIP files, fully offline.

[![GitHub release](https://img.shields.io/github/v/release/USERNAME/Digiwall?color=black&label=Stable&logo=github)](https://github.com/USERNAME/Digiwall/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/USERNAME/Digiwall/total?label=Downloads&logo=github)](https://github.com/USERNAME/Digiwall/releases)
[![Stars](https://img.shields.io/github/stars/USERNAME/Digiwall?style=flat&color=f8e444&logo=github)](https://github.com/USERNAME/Digiwall/stargazers)
[![Build](https://img.shields.io/github/actions/workflow/status/USERNAME/Digiwall/build-apk.yml?branch=main&label=Build&logo=githubactions&logoColor=white)](https://github.com/USERNAME/Digiwall/actions)
[![Android](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](#%EF%B8%8F-download)
[![License](https://img.shields.io/badge/License-MIT-blue)](LICENSE)

<!-- Enable after Digiwall is accepted on F-Droid:
[![F-Droid](https://img.shields.io/f-droid/v/com.pushpam.digiwall?label=F-Droid&logo=fdroid)](https://f-droid.org/packages/com.pushpam.digiwall/)
-->

</div>

## 📱 Screenshots

<div align="center">
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/1.png" width="30%" alt="Screenshot 1" />
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/2.png" width="30%" alt="Screenshot 2" />
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/3.png" width="30%" alt="Screenshot 3" />
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/4.png" width="30%" alt="Screenshot 4" />
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/5.png" width="30%" alt="Screenshot 5" />
<img src="fastlane/metadata/android/en-US/images/phoneScreenshots/6.png" width="30%" alt="Screenshot 6" />
</div>

<br>

## 📖 Features

- Create AES-256 password-protected ZIP files
- Open Digiwall ZIPs, standard AES-256 ZIPs and unprotected ZIPs
- High Security mode with stronger key derivation
- Optional hiding of file names
- 20-character password generator and strength meter
- Photo previews
- Clears passwords and unlocked files after more than 60 seconds in the background
- Light and dark mode with a randomly chosen colour theme
- Encryption self-test at startup; locking and unlocking are disabled if it fails

## ⬇️ Download

Download the latest APK from [GitHub Releases](https://github.com/USERNAME/Digiwall/releases/latest).

## 🚀 How to Use

### Lock files

1. Tap **Add** and choose your files.
2. Enter a password twice, or tap **Suggest**.
3. Choose any [lock options](#lock-options).
4. Tap **Create locked ZIP**.
5. Tap **Save ZIP**.

Digiwall first tries to save to `Documents/Digiwall`. If that is not possible, it opens the Android share sheet.

### Unlock files

1. Open the **Unlock** tab and choose a ZIP.
2. Enter the password and tap **Unlock**.
3. Tap **Save** next to a file, or **Save all**.

> **Warning:** **Save all** creates a ZIP **without a password**. Keep it somewhere safe and delete it after use.

## ⚙️ Lock Options

| Option | What it does | Trade-off |
|---|---|---|
| Standard (default) | AES-256 ZIP that tools such as 7-Zip and WinZip can open. Requires 12 or more characters. | Weaker key derivation |
| High Security | 600,000 rounds of PBKDF2-SHA-256. Requires 8 or more characters. | Only Digiwall can open it, and locking is slower |
| Hide File Name | Puts your files in an inner ZIP named `vault-payload.zip` before encrypting | Other tools need a second extraction step |

All passwords must contain at least 4 different characters.

## 🔐 Security

| Item | Standard | High Security |
|---|---|---|
| Encryption | AES-256 in CTR mode | AES-256 in CTR mode |
| Key derivation | PBKDF2-SHA-1, 1,000 rounds | PBKDF2-SHA-256, 600,000 rounds |
| Integrity check | HMAC-SHA-1, 80-bit tag | HMAC-SHA-256, 80-bit tag |

Key derivation and HMAC use the Web Crypto API. AES is implemented in JavaScript inside the app and checked at startup against a known test vector.

Please note:

- **There is no password recovery.** Nobody, including the developer, can open a ZIP if the password is lost.
- Without **Hide File Name**, file names are visible without the password. The approximate total size is always visible.
- Standard mode is much easier to brute-force than High Security mode. Use a long, unique password.
- Digiwall has not had an independent security audit.
- Original files are never deleted by the app.

## 🗂️ Supported Files

| Type | Extensions |
|---|---|
| Images | ai, arw, avif, bmp, cr2, cr3, dng, eps, gif, heic, heif, ico, jpeg, jpg, nef, orf, pef, png, psd, raw, rw2, sr2, svg, tif, tiff, webp, xcf |
| Audio | aac, ac3, aif, aiff, alac, amr, ape, dsd, flac, m4a, m4b, mp3, oga, ogg, opus, pcm, wav, wma, wv |
| Video | 3g2, 3gp, avi, braw, flv, m2ts, m4v, mkv, mov, mp4, mpeg, mpg, mts, mxf, ogv, r3d, ts, vob, webm, wmv |
| Fonts | afm, dfont, eot, otf, pfb, pfm, ttc, ttf, woff, woff2 |

Files with other extensions are accepted if Android reports them as image, audio, video or font. Everything else is skipped when adding. When unlocking, files of any type inside the ZIP can be saved.

## 🚧 Limitations

- About 1 GB of files per ZIP, because processing happens in memory. Devices with little memory may manage less.
- AES-128, AES-192, ZipCrypto and ZIP64 archives are not supported.
- A damaged ZIP cannot be repaired, so keep a backup.

## 🛠️ Build from Source

### Requirements

- Node.js 22
- JDK 21
- Android SDK (Android Studio is the easiest way to install it)

### Steps

```bash
git clone https://github.com/USERNAME/Digiwall.git
cd Digiwall
npm install
```

If the repository has no `android/` folder yet, generate it once:

```bash
npx cap add android
npx capacitor-assets generate --android
```

Then sync and build:

```bash
npx cap sync android
cd android
./gradlew assembleDebug
```

The APK is written to `android/app/build/outputs/apk/debug/app-debug.apk`.

GitHub Actions also builds a debug APK on every push to `main`; download it from the workflow run's artifacts.

## 🧩 Project Structure

```text
Digiwall/
├── .github/workflows/     # CI build
├── assets/                # App icon sources
├── www/
│   ├── index.html         # UI, ZIP engine and encryption
│   └── developer.jpg
├── capacitor.config.json  # App ID: com.pushpam.digiwall
├── package.json
└── LICENSE
```

Built with HTML, CSS, JavaScript and [Capacitor 7](https://capacitorjs.com/).

## 💬 Contact

- Email: [pushpam010203@gmail.com](mailto:pushpam010203@gmail.com)
- Instagram: [@realpushpam](https://instagram.com/realpushpam)
- X: [@realpushpam](https://x.com/realpushpam)

## 🤝 Contributing

Bug reports and pull requests are welcome.

1. Fork the repository and create a branch.
2. Make your change and test both locking and unlocking.
3. Open a pull request that describes what changed and why.

Please do not attach private files or real passwords to issues.

## ⭐️ Star History

[![Star History Chart](https://api.star-history.com/svg?repos=USERNAME/Digiwall&type=Timeline)](https://star-history.com/#USERNAME/Digiwall&Timeline)

## 🧱 Credits

- [Capacitor](https://github.com/ionic-team/capacitor) for the Android shell
- [Capacitor Filesystem and Share plugins](https://github.com/ionic-team/capacitor-plugins) for saving and sharing files

Developed by **Pushpam Kumar**.

## 📃 License

Digiwall is released under the [MIT License](LICENSE). Copyright © 2026 Pushpam Kumar.

> [!WARNING]
> A forgotten password cannot be recovered. Test that your ZIP unlocks before deleting any original files.

<div align="right">
<a href="#top">👆 Scroll to top</a>
</div>
