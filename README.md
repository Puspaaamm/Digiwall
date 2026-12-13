<img src="assets/icon-only.png" alt="Digiwall icon" width="110" align="middle">

# Digiwall

**Your private files, sealed in a password-protected ZIP.**

An offline Android app that locks photos, videos, music and fonts with AES-256. No account, no ads, no trackers.

`Version 2.7.0` · `Android` · `MIT License`

---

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

## Developer

<img src="www/developer.jpg" alt="Pushpam Kumar" width="90" align="middle">

**Pushpam Kumar**<br>
[Email](mailto:pushpam010203@gmail.com) · [Instagram](https://instagram.com/realpushpam) · [X](https://x.com/realpushpam)

<br clear="left">

Released under the [MIT License](LICENSE).
