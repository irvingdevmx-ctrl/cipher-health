# Cipher Health

**Open-source, offline-first symptom tracker. Your data never leaves your device.**  
*Rastreador de síntomas de código abierto que funciona completamente sin conexión. Tus datos nunca salen de tu dispositivo.*

🌐 **Web App (PWA):** https://irvingdevmx-ctrl.github.io/cipher-health/  
📦 **Latest Android Release (APK):** https://github.com/irvingdevmx-ctrl/cipher-health/releases/latest  
📄 **License:** [MIT](LICENSE)

## Features / Características

- **100% Local & Private:** All symptom logs stay on your device; no accounts, no cloud sync, no ads, and no trackers. / *Todos los registros permanecen en tu dispositivo; sin cuentas, sin nube, sin publicidad ni rastreadores.*
- **Works Completely Offline:** Built as a Progressive Web App (`index.html`, `app.js`, `db.js`, `styles.css`, `sw.js`, `manifest.json`) with local storage and service worker support. / *Funciona sin conexión a internet gracias a almacenamiento local y service worker.*
- **Open Source:** Released under the [MIT License](LICENSE). / *Publicado bajo licencia MIT.*

## Installation / Instalación

### 1. Obtainium (Recommended for Android / Recomendado en Android)

Receive automatic updates directly from GitHub Releases:  
*Recibe actualizaciones automáticas directamente desde GitHub Releases:*

[![Get it on Obtainium](https://img.shields.io/badge/Get%20it%20on-Obtainium-blueviolet?style=for-the-badge)](https://apps.obtainium.imranr.dev/redirect?r=obtainium://app/%7B%22id%22%3A%22mx.aistudiomx.cipherhealth%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2Firvingdevmx-ctrl%2Fcipher-health%22%2C%22author%22%3A%22irvingdevmx-ctrl%22%2C%22name%22%3A%22Cipher%20Health%22%7D)

### 2. Direct APK Download / Descarga directa (APK)

1. Go to [Releases](https://github.com/irvingdevmx-ctrl/cipher-health/releases).
2. Download `cipherhealth-android-wrapper.apk` from the latest release (currently `v0.6.2`).
3. Install it on your Android device.

*1. Ve a [Releases](https://github.com/irvingdevmx-ctrl/cipher-health/releases).*  
*2. Descarga `cipherhealth-android-wrapper.apk` de la versión más reciente (actualmente `v0.6.2`).*  
*3. Instálalo en tu dispositivo Android.*

### 3. Web App (PWA) / Aplicación Web (PWA)

Open [https://irvingdevmx-ctrl.github.io/cipher-health/](https://irvingdevmx-ctrl.github.io/cipher-health/) in your mobile or desktop browser and select **"Add to Home Screen"** or **"Install app"** (*"Añadir a pantalla de inicio"* / *"Instalar aplicación"*).

## Architecture & Source Transparency / Arquitectura y transparencia

- **Web / PWA Core:** The full web application source code (`index.html`, `app.js`, `db.js`, `styles.css`, `sw.js`, `manifest.json`) is hosted in this repository and served via GitHub Pages.
- **Android Package (`mx.aistudiomx.cipherhealth`):** Distributed in [GitHub Releases](https://github.com/irvingdevmx-ctrl/cipher-health/releases) as `cipherhealth-android-wrapper.apk`, wrapping the offline PWA experience for native Android installation.
