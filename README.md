# 🥛 Milk Society Audit Report Generator

> **Releases-only repository** — source code is private.  
> Download the latest **Android**, **Windows**, or **Linux** builds below.

---

## 📱 Android App

| Version | File | Notes |
|---------|------|-------|
| **v1.1.0** | [milk-audit-v1.1.0-debug.apk](../../releases/tag/v1.1.0) | Ready to sideload on Android 8.0+ |
| **v1.1.0** | [milk-audit-v1.1.0-release-unsigned.apk](../../releases/tag/v1.1.0) | Unsigned release APK for custom keystore signing |

### Install on Android
1. Enable **Settings → Security → Install unknown apps** for your file manager or browser.
2. Download `milk-audit-v1.1.0-debug.apk` and tap to install, or via USB:
   ```
   adb install milk-audit-v1.1.0-debug.apk
   ```
3. Requires Android **8.0 (API 26)** or higher. No internet permission — all data stays on your device.

---

## 🪟 Windows Desktop App (Full + WebView2 Lite)

| Edition | File | Notes |
|---------|------|-------|
| **Full Desktop** | [milk-audit-desktop-v1.1.0-windows.zip](../../releases/tag/v1.1.0) | Full 12-screen Compose Desktop app + `run-windows.bat` (requires Java 17+) |
| **Lite (WebView2)** | [milk-audit-lite-v1.1.0-windows-webview2.zip](../../releases/tag/v1.1.0) | Lightweight Microsoft Edge WebView2 UI + `run-lite-windows.bat` (29 MB, requires Java 17+ & Edge) |

### Run on Windows 10 / 11
1. Install **Java 17+** if needed: [Adoptium Temurin 17+](https://adoptium.net/).
2. Extract either zip and double-click **`run-windows.bat`** (Full) or **`run-lite-windows.bat`** (WebView2 Lite).
3. Both editions run the **exact same Kotlin accounting engine** and read/write the same SQLite database (`%LOCALAPPDATA%\MpcsAudit\mpcs_audit.db`) and `.msar` backups.
4. Native `.exe` / `.msi` installers (bundled JRE) can also be downloaded from the private repo's **Actions → Desktop Installers** workflow or built on Windows via `.\gradlew.bat :desktopApp:packageExe`.

---

## 🐧 Linux Desktop App

| Version | File | Notes |
|---------|------|-------|
| **v1.1.0** | [milk-audit-desktop-v1.1.0-linux.tar.gz](../../releases/tag/v1.1.0) | Full Compose Desktop app + `run-linux.sh` (requires Java 17+) |

### Run on Linux (Ubuntu / Fedora / Debian)
```bash
tar -xzf milk-audit-desktop-v1.1.0-linux.tar.gz
./run-linux.sh
```
Data is stored locally in `~/.local/share/mpcs-audit/mpcs_audit.db`.

---

## ✨ Features (Android, Windows & Linux Parity)

- **Societies & Years**: Multiple societies; open/close/reopen/carry-forward financial years
- **Full Audit Workflow**: Opening Wizard, Milk Data, Day Book, Bank, Union, Schedules 1–8, Stock & Manual
- **Statements & Checks**: R&C, Trading, P&L, Balance Sheet with comparatives + 10 automated audit checks
- **PDF & Excel Export**: Bilingual Tamil (`Noto Sans Tamil`) + English (`Noto Sans`) vector PDF + formula-live `.xlsx`
- **Portable `.msar` Backup**: AES-256-GCM (`MSARENC1`) encrypted backups work across Android, Windows, and Linux
- **Bilingual UI**: Switch between English / தமிழ் / Bilingual live

---

*Tamil Nadu Milk Producers Co-operative Societies Audit Tool*  
*தமிழ்நாடு பால் உற்பத்தியாளர் கூட்டுறவு சங்கங்கள் தணிக்கை கருவி*
