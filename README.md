<p align="center"><img src="icon.png" width="120" alt="Folio icon"></p>

<h1 align="center">Folio</h1>

<p align="center"><b>A fast, private handwriting notebook for tablets.</b><br>
Notebooks, sections and pages, PDFs, typed text, pictures and audio, all kept on your device.<br>
No account, no servers, no ads, no telemetry.</p>

<p align="center">
  <a href="https://github.com/Pampaj7/folio-releases/releases/latest"><img src="https://img.shields.io/github/v/release/Pampaj7/folio-releases?label=latest&color=1a73e8" alt="Latest version"></a>
  <a href="https://github.com/Pampaj7/folio-releases/releases"><img src="https://img.shields.io/github/downloads/Pampaj7/folio-releases/total?color=34a853" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Android-6%2B-3ddc84?logo=android&logoColor=white" alt="Android 6 or later">
  <img src="https://img.shields.io/badge/iPad-experimental-999999?logo=apple&logoColor=white" alt="iPad, experimental">
  <img src="https://img.shields.io/badge/Windows%20%7C%20macOS-when%20included-5c6bc0" alt="Windows and macOS">
</p>

<p align="center"><a href="https://github.com/Pampaj7/folio-releases/releases/latest"><b>⬇&nbsp; Download the latest version</b></a></p>

<p align="center"><img src="screenshots/look-liquid-glass-light.webp" width="900" alt="Folio in the Liquid Glass look: library, a handwritten page and the pages panel"></p>

## What it does

<table>
<tr>
<td width="50%" valign="top">

✍️ **Handwriting that keeps up**<br>
Nine pen kinds with pressure and tilt, round and chisel highlighters that never darken where they overlap, and shapes that snap clean when you hold the pen still.

📄 **PDFs you can write on**<br>
Import PDFs, search and highlight their text, annotate them, and export back to a real vector PDF.

🔍 **Magnifier strip**<br>
Write large in a zoomed strip while small, crisp ink lands on the page.

</td>
<td width="50%" valign="top">

🎨 **Five looks, light and dark**<br>
Classic, Liquid Glass, Paper, Minimal and Matrix. In Liquid Glass the bars are real glass that bends the page beneath them (Android and desktop).

🔄 **Sync without a cloud**<br>
Your devices sync directly on your own network, end-to-end encrypted. Backups are a single `.folio` file, optionally password-protected.

🔒 **Private by design**<br>
No account and no tracking. Optional PIN or biometric lock, and private notebooks.

</td>
</tr>
</table>

<table>
<tr>
<td width="50%"><img src="screenshots/feature-handwriting-shapes.webp" alt="Handwriting, highlighter and snapped shapes"></td>
<td width="50%"><img src="screenshots/look-liquid-glass-dark.webp" alt="Liquid Glass, dark"></td>
</tr>
<tr>
<td width="50%"><img src="screenshots/layout-side-by-side.webp" alt="Two pages side by side"></td>
<td width="50%"><img src="screenshots/feature-settings-looks.webp" alt="Choosing a look in Settings"></td>
</tr>
</table>

## Get it

This repository only hosts the **installers** of each version. Read the [privacy policy](PRIVACY.md). Every [release](https://github.com/Pampaj7/folio-releases/releases) lists what is new, its files and their SHA-256 checksums (`SHA256SUMS`).

| Device | What to install |
| :--- | :--- |
| 🤖 Android 6 or later, most phones and tablets | `folio-<version>-arm64-v8a.apk`, best through Obtainium |
| 🤖 Android 6 or later, older 32-bit phones and tablets | `folio-<version>-armeabi-v7a.apk` |
| 🤖 Android 6 or later, Intel or AMD devices (Chromebooks, emulators) | `folio-<version>-x86_64.apk` |
|  iPad, iPadOS 15 or later (experimental) | through SideStore, or `folio-<version>.ipa` |
| 💻 Windows 10 or later, macOS | `folio-<version>-windows.zip`, `folio-<version>-macos.zip`, when a release includes them |

Each Android file holds only what one kind of processor needs (about 13 MB). Obtainium picks the right one by itself.

## Android

**With automatic updates (recommended):**
1. Install [Obtainium](https://obtainium.imranr.dev) (from its page or from F-Droid).
2. In Obtainium tap **Add app**, paste `https://github.com/Pampaj7/folio-releases` and tap **Add**.
3. Tap **Install**. Obtainium tells you about every new version and installs it. If it ever asks which file to install, open Folio's settings in Obtainium and turn on **Attempt to filter APKs by CPU architecture** (or put `arm64-v8a` in **Filter APKs by regular expression**).

**Once, by hand:** download `folio-<version>-arm64-v8a.apk` (`armeabi-v7a` on an older 32-bit device) from the [latest release](https://github.com/Pampaj7/folio-releases/releases/latest) on the device and open it. Android asks you to allow installs from your browser or file manager the first time: allow it, then go back and tap **Install**. To update, install the new APK over the old one: your notes stay.

## iPad (experimental)

Folio is not on the App Store yet. Install it with [SideStore](https://sidestore.io), which signs apps with your own free Apple ID and keeps them refreshed on the iPad:
1. Set up SideStore following [its guide](https://docs.sidestore.io) (once, with a computer).
2. In SideStore open **Sources**, tap **+** and paste `https://github.com/Pampaj7/folio-releases/releases/latest/download/folio-sidestore.json`.
3. Open Folio in that source and tap **Install**. New versions show up in SideStore's **Updates**.

With a free Apple ID an app stays signed for 7 days: open SideStore now and then, with Wi-Fi, so it refreshes Folio. You can also install `folio-<version>.ipa` with [AltStore](https://altstore.io) or [Sideloadly](https://sideloadly.io).

## Windows and macOS

When a release includes them:
- **Windows:** unzip `folio-<version>-windows.zip` and run `folio.exe`. It is not signed: if Windows warns, choose **More info → Run anyway**.
- **macOS:** unzip `folio-<version>-macos.zip` and move Folio to Applications. It is not signed by Apple: the first time, open **System Settings → Privacy & Security** and choose **Open Anyway**.

<details><summary><b>Come si installa (italiano)</b></summary>

**Android:** installa [Obtainium](https://obtainium.imranr.dev), tocca **Add app**, incolla `https://github.com/Pampaj7/folio-releases`, poi **Add** e **Install**: ti avvisa e installa ogni nuova versione. Obtainium sceglie da solo il file giusto per il processore; se chiede quale installare, nelle impostazioni di Folio in Obtainium attiva **Attempt to filter APKs by CPU architecture**. Oppure scarica `folio-<versione>-arm64-v8a.apk` (`armeabi-v7a` su un dispositivo a 32 bit più vecchio) dall'[ultima release](https://github.com/Pampaj7/folio-releases/releases/latest) sul dispositivo e aprilo; la prima volta Android chiede di consentire l'installazione dal browser o dal gestore file. Installando un APK nuovo sopra il vecchio, le note restano.

**iPad (sperimentale):** Folio non è ancora sull'App Store. Configura [SideStore](https://sidestore.io) seguendo [la sua guida](https://docs.sidestore.io) (una volta, con un computer), poi in **Sources** tocca **+**, incolla `https://github.com/Pampaj7/folio-releases/releases/latest/download/folio-sidestore.json` e installa Folio da lì. Con un Apple ID gratuito l'app resta firmata 7 giorni: apri SideStore ogni tanto, con il Wi-Fi, per rinnovarla. In alternativa installa `folio-<versione>.ipa` con [AltStore](https://altstore.io) o [Sideloadly](https://sideloadly.io).

**Windows e macOS** (quando la release li contiene): estrai lo zip e avvia Folio. Non è firmato: su Windows scegli **Ulteriori informazioni → Esegui comunque**; su macOS, la prima volta, **Impostazioni di Sistema → Privacy e sicurezza → Apri comunque**.

</details>
