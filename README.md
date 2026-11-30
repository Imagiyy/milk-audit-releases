# 🥛 Milk Society Audit Report Generator

> **Releases-only repository** — source code is private.  
> Download the latest **Android**, **Windows (`.exe`)**, or **Linux (`.deb` / `.tar.gz`)** builds below.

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

## 🪟 Windows Desktop App (`.exe` Installers — No Java Needed)

| Edition | File | Notes |
|---------|------|-------|
| **Full Desktop (`.exe`)** | [MilkSocietyAuditGenerator-1.0.0.exe](../../releases/tag/v1.1.0) | Full 12-screen Compose Desktop installer with bundled Java runtime (Windows 10/11 + Win7 software render fallback) |
| **Lite WebView2 (`.exe`)** | [MilkAuditLite-1.0.0.exe](../../releases/tag/v1.1.0) | Lightweight WebView2/Browser installer with bundled Java runtime (**recommended for Windows 7 / 8 / low-RAM PCs**) |

### Install on Windows (7 / 8 / 10 / 11)
1. Download **`MilkSocietyAuditGenerator-1.0.0.exe`** (Full) or **`MilkAuditLite-1.0.0.exe`** (Lite).
2. Double-click the `.exe` to install (if Windows SmartScreen prompts for an unsigned installer, click **More info → Run anyway**).
3. Launch from the Start Menu or Desktop shortcut — **no separate Java installation required**.
4. Both editions run the **exact same Kotlin accounting engine** and read/write the same SQLite database (`%LOCALAPPDATA%\MpcsAudit\mpcs_audit.db`) and `.msar` backups.

---

## 🐧 Linux Desktop App

| Format | File | Notes |
|--------|------|-------|
| **Debian / Ubuntu (`.deb`)** | [milksocietyauditgenerator_1.0.0-1_amd64.deb](../../releases/tag/v1.1.0) | Native `.deb` package with bundled Java runtime |
| **Portable (`.tar.gz`)** | [milk-audit-desktop-v1.1.0-linux.tar.gz](../../releases/tag/v1.1.0) | Runnable JAR + `run-linux.sh` (requires Java 17+) |

### Install on Linux
```bash
# Debian / Ubuntu:
sudo dpkg -i milksocietyauditgenerator_1.0.0-1_amd64.deb

# Portable (any distro with Java 17+):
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
