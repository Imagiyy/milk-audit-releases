# 🥛 Milk Society Audit Report Generator

> **Releases-only repository** — source code is private.  
> Download the latest **Android**, **Windows (`.exe`)**, or **Linux (`.deb` / `.tar.gz`)** builds below.

---

## 🎨 What’s New in v1.2.0

- **Sanzo Wada 3-Color Japanese Palette (60-30-10)**: Warm *Shironeri* cream paper surfaces (`#FAF7F0`), deep *Ai-iro* indigo navigation/headers (`#1B365D`), and *Shu-iro* persimmon-vermilion active pointers (`#B03F24`) with WCAG AA contrast.
- **Interactive Walkthroughs & Contextual Pointers**: Built-in **How It Works** walkthrough on every edition plus step-by-step next-action pointer bars guiding data entry from Setup → Registers → Closing → Audit Checks → Export.
- **Responsive UI Scaling**: Scales cleanly across small phones, tablets, 1024×700 laptops, HiDPI displays, and 200% system font scale.
- **Interactive Windows Setup `.exe`s**: Per-user Inno Setup wizards (`MilkSocietyAuditGenerator-1.2.0-Setup.exe` & `MilkAuditLite-1.2.0-Setup.exe`) with visible progress, optional Desktop shortcut, no Administrator password required, and automatic launch on Finish.

---

## 📱 Android App

| Version | File | Notes |
|---------|------|-------|
| **v1.2.0** | [milk-audit-v1.2.0-debug.apk](../../releases/tag/v1.2.0) | Ready to sideload on Android 8.0+ |
| **v1.2.0** | [milk-audit-v1.2.0-release-unsigned.apk](../../releases/tag/v1.2.0) | Unsigned release APK for custom keystore signing |

### Install on Android
1. Enable **Settings → Security → Install unknown apps** for your file manager or browser.
2. Download `milk-audit-v1.2.0-debug.apk` and tap to install, or via USB:
   ```
   adb install -r milk-audit-v1.2.0-debug.apk
   ```
3. Requires Android **8.0 (API 26)** or higher. No internet permission — all data stays on your device.

---

## 🪟 Windows Desktop App (`.exe` Setup Wizards — No Java Needed)

| Edition | File | Notes |
|---------|------|-------|
| **Full Desktop Setup (`.exe`)** | [MilkSocietyAuditGenerator-1.2.0-Setup.exe](../../releases/tag/v1.2.0) | Interactive 12-screen Compose Desktop Setup Wizard with bundled Java runtime (Windows 10/11 + Win7 software render fallback) |
| **Lite WebView2 Setup (`.exe`)** | [MilkAuditLite-1.2.0-Setup.exe](../../releases/tag/v1.2.0) | Interactive lightweight WebView2/Browser Setup Wizard with Opening Balance, Day Book & Bank Entry (**recommended for Windows 7 / 8 / low-RAM PCs**) |

### Install on Windows (7 / 8 / 10 / 11)
1. Download **`MilkSocietyAuditGenerator-1.2.0-Setup.exe`** (Full) or **`MilkAuditLite-1.2.0-Setup.exe`** (Lite).
2. Double-click the `.exe` Setup Wizard (if Windows SmartScreen prompts for an unsigned installer, click **More info → Run anyway**).
3. Follow **Next → Install → Finish** — it installs into your user profile (`%LOCALAPPDATA%\Programs\...`), requires **no Administrator privileges** and **no Java installation**, and automatically launches when complete.
4. Both editions run the **exact same Kotlin accounting engine** and read/write the same SQLite database (`%LOCALAPPDATA%\MpcsAudit\mpcs_audit.db`) and `.msar` backups.

---

## 🐧 Linux Desktop App

| Format | File | Notes |
|--------|------|-------|
| **Debian / Ubuntu (`.deb`)** | [milksocietyauditgenerator_1.2.0-1_amd64.deb](../../releases/tag/v1.2.0) | Native `.deb` package with bundled Java runtime |
| **Portable (`.tar.gz`)** | [milk-audit-desktop-v1.2.0-linux.tar.gz](../../releases/tag/v1.2.0) | Runnable JAR + `run-linux.sh` (requires Java 17+) |

### Install on Linux
```bash
# Debian / Ubuntu:
sudo dpkg -i milksocietyauditgenerator_1.2.0-1_amd64.deb

# Portable (any distro with Java 17+):
tar -xzf milk-audit-desktop-v1.2.0-linux.tar.gz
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
