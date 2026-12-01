# 🥛 Milk Society Audit Report Generator

> **Releases-only repository** — source code is private.  
> Download the latest **Android (`3.7 MB` Signed Release APK)**, **Windows (`.exe`)**, or **Linux (`.deb` / `.tar.gz`)** builds below.

---

## ⚡ What’s New in v1.3.0 (Performance, Size & Security Overhaul)

- **Signed 3.7 MB Android Release APK (`milk-audit-v1.3.0-release.apk`)**: R8-shrunk, signed (APK v2 + v3 schemes) so it **installs directly on any Android 8.0+ phone**, and packed with `androidx.profileinstaller` Baseline Profiles for fast AOT startup and smooth scrolling.
- **Instant Workspace Navigation & WAL Database Tuning**: Shared hot `LiveAuditState` cache eliminates redundant 17-table reloads when switching between tabs; Room/SQLite run WAL mode with memory temp store, page cache, and single-snapshot reads.
- **Desktop & Lite Speed**: 15 SQLite indexes, single-transaction `.msar` imports, keyed Compose lazy lists, cached Apache FOP PDF fonts, and a multi-threaded HTTP pool + cached state JSON on Lite.
- **Security Hardening**: Exponential PIN brute-force rate limiting across Android & Desktop, owner-only DB/backup/export permissions, `.msar` Zip-Slip/Zip-Bomb guards, and strict XSS/CSRF/`Host`/`Origin`/path-traversal hardening in WebView2 Lite.
- *(Includes v1.2.0’s Sanzo Wada 3-Color Japanese Palette, contextual pointers & walkthroughs, and interactive Inno Setup Windows wizards.)*

---

## 📱 Android App

| Version | File | Notes |
|---------|------|-------|
| **v1.3.0 (Recommended)** | [milk-audit-v1.3.0-release.apk](../../releases/tag/v1.3.0) | **3.7 MB · Signed & R8-optimized release APK** — installs directly on Android 8.0+ |
| **v1.3.0 (Debug)** | [milk-audit-v1.3.0-debug.apk](../../releases/tag/v1.3.0) | 22 MB debug build |

### Install on Android
1. Enable **Settings → Security → Install unknown apps** for your file manager or browser.
2. Download **`milk-audit-v1.3.0-release.apk`** (`3.7 MB`) and tap **Install**, or install via USB:
   ```
   adb install -r milk-audit-v1.3.0-release.apk
   ```
   *(If upgrading from `v1.2.0-debug.apk` to the signed `release` APK, export an `.msar` backup first, uninstall the old debug build once, then install `milk-audit-v1.3.0-release.apk` and import your backup.)*
3. Requires Android **8.0 (API 26)** or higher. No internet permission — all data stays on your device.

---

## 🪟 Windows Desktop App (`.exe` Setup Wizards — No Java Needed)

| Edition | File | Notes |
|---------|------|-------|
| **Full Desktop Setup (`.exe`)** | [MilkSocietyAuditGenerator-1.3.0-Setup.exe](../../releases/tag/v1.3.0) | Interactive 12-screen Compose Desktop Setup Wizard with bundled Java runtime (Windows 10/11 + Win7 software render fallback) |
| **Lite WebView2 Setup (`.exe`)** | [MilkAuditLite-1.3.0-Setup.exe](../../releases/tag/v1.3.0) | Interactive lightweight WebView2/Browser Setup Wizard (**recommended for Windows 7 / 8 / low-RAM PCs**) |

### Install on Windows (7 / 8 / 10 / 11)
1. Download **`MilkSocietyAuditGenerator-1.3.0-Setup.exe`** (Full) or **`MilkAuditLite-1.3.0-Setup.exe`** (Lite).
2. Double-click the `.exe` Setup Wizard (if Windows SmartScreen prompts for an unsigned Windows installer, click **More info → Run anyway**).
3. Follow **Next → Install → Finish** — it installs into your user profile (`%LOCALAPPDATA%\Programs\...`), requires **no Administrator privileges** and **no Java installation**, and launches automatically.
4. Both editions run the **exact same Kotlin accounting engine** and read/write the same SQLite database (`%LOCALAPPDATA%\MpcsAudit\mpcs_audit.db`) and `.msar` backups.

---

## 🐧 Linux Desktop App

| Format | File | Notes |
|--------|------|-------|
| **Debian / Ubuntu (`.deb`)** | [milksocietyauditgenerator_1.3.0-1_amd64.deb](../../releases/tag/v1.3.0) | Native `.deb` package with bundled Java runtime |
| **Portable (`.tar.gz`)** | [milk-audit-desktop-v1.3.0-linux.tar.gz](../../releases/tag/v1.3.0) | Runnable JAR + `run-linux.sh` (requires Java 17+) |

### Install on Linux
```bash
# Debian / Ubuntu:
sudo dpkg -i milksocietyauditgenerator_1.3.0-1_amd64.deb

# Portable (any distro with Java 17+):
tar -xzf milk-audit-desktop-v1.3.0-linux.tar.gz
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
