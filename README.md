# 🥛 Milk Society Audit Report Generator

> **Releases-only repository** — source code is private.  
> Download the latest **Android APK** or **Windows Desktop App** below.

---

## 📱 Android App

| Version | Date | Download |
|---------|------|----------|
| **v1.1.0** | 2026-11-30 | [milk-audit-v1.1.0-debug.apk](../../releases/tag/v1.1.0) |

### Install on Android
1. On your phone go to **Settings → Security → Install unknown apps** and enable it for your file manager or browser.
2. Download `milk-audit-v1.1.0-debug.apk` from the [Releases page](../../releases/tag/v1.1.0).
3. Tap the downloaded file and install. Or via USB:
   ```
   adb install milk-audit-v1.1.0-debug.apk
   ```
4. Requires Android **8.0 (API 26)** or higher. No internet permission — all data stays on your device.

---

## 🖥️ Windows Desktop App

| Version | Date | Download |
|---------|------|----------|
| **v1.1.0** | 2026-11-30 | [milk-audit-desktop-v1.1.0-windows.zip](../../releases/tag/v1.1.0) |

### Run on Windows 10 / 11
1. Install **Java 17 or newer** (if not already installed): [Adoptium Temurin 17+](https://adoptium.net/).
2. Extract `milk-audit-desktop-v1.1.0-windows.zip`.
3. Double-click **`run-windows.bat`** (or run `javaw -jar milk-audit-desktop-1.0.0.jar`).
4. Data is stored locally in `%LOCALAPPDATA%\MpcsAudit\mpcs_audit.db`.
5. Local Windows DPAPI backups & PIN records are tied to your Windows user account; use **Settings → Export .msar** with a password to transfer files between your Android phone and Windows PC.

> Native `.msi` / `.exe` installers can also be built on Windows using `.\gradlew.bat :desktopApp:packageMsi` from the private source repo.

---

## ✨ Features (Android & Desktop Parity)

- **Societies & Years**: Manage multiple milk societies; open/close/reopen/carry-forward financial years
- **Opening Wizard, Milk Data, Day Book, Bank, Union, Schedules 1–8, Stock & Manual**
- **Statements**: R&C, Trading, P&L, Balance Sheet with Prior vs Current comparatives
- **Check Centre**: Automated validation checks with deep links to source screens
- **PDF Export**: Bilingual Tamil (`Noto Sans Tamil`) + English (`Noto Sans`) vector PDF
- **Excel Export**: Multi-sheet `.xlsx` with live Excel formulas
- **Portable `.msar` Backup**: AES-256-GCM (`MSARENC1`) password-protected interchange between Android and Windows Desktop
- **App Lock**: PBKDF2 PIN (+ Biometric on Android, Windows DPAPI on Windows)
- **Bilingual UI**: Switch between English / தமிழ் / Bilingual live

---

*Tamil Nadu Milk Producers Co-operative Societies Audit Tool*  
*தமிழ்நாடு பால் உற்பத்தியாளர் கூட்டுறவு சங்கங்கள் தணிக்கை கருவி*
