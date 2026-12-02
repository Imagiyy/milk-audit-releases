# 🥛 Milk Society Audit Report Generator

> **Releases-only repository** — source code is private.  
> Download the latest **Android (`3.7 MB` Signed Release APK)**, **Windows (`.exe`)**, or **Linux (`.deb` / `.tar.gz`)** builds below.

---

## ✨ Latest Release — v1.4.1 (PDF Overlap, Tamil Watermark & Parity Fixes)

- **Downloaded PDF Overlap & Watermark Fixes**:
  - **Desktop & Lite PDFs**: Fixed Tamil **`DRAFT`** watermark rendering (`Noto Sans Tamil` font mapping inside SVG, split onto two clean diagonal lines), prevented tall bilingual society headers from colliding with body tables (`region-before extent="25mm"` / `region-body margin-top="28mm"` + inline flow status banner), and improved Unicode grapheme-safe wrapping for ultra-long tokens.
  - **Android PDFs**: Fixed **Schedule 6** header column spacing (`O/B (A)` no longer splits or crowds bottom border), clipped diagonal **`DRAFT`** watermarks strictly inside page body bounds, enforced strict per-cell canvas clipping, and prevented orphaned table headers across page breaks.
- **All 4 Feature Updates & Parity Fixes**:
  - **Milk Data**: **Edit** and **Delete** already entered **Milk Purchases** and **Milk Sales** across Android, Desktop Full, and Desktop Lite.
  - **Day Book (`P2_OTHER` & `R1_OTHER`)**: Added **`Sch_1_Other Expenses`** (Schedule 1) & **`Sch_2_Other Expenses`** (Schedule 2) under `PAYMENT → P2_OTHER`, and **`Sch_3_Other Incomes`** (Schedule 3) under `RECEIPT → R1_OTHER`, each with inline **Notes** across all platforms.
  - **Opening Balances**: Schedule-relevant **Sub-Heading dropdowns**, **`"Other"`** sub-heading with inline **Notes**, plus explicit **`Net receivable A – Union Account`** (Sundry Debtors / Schedule 5) and **`Net payable A – Milk Purchase`** (Sundry Creditors / Schedule 4); deduplicated repeated opening saves in Lite and guaranteed system head seeding during `.msar` restores.

---

## 📱 Android App

| Version | File | Notes |
|---------|------|-------|
| **v1.4.1 (Recommended)** | [milk-audit-v1.4.1-release.apk](../../releases/tag/v1.4.1) | **3.7 MB · Signed & R8-optimized release APK** — installs directly on Android 8.0+ |
| **v1.4.1 (Debug)** | [milk-audit-v1.4.1-debug.apk](../../releases/tag/v1.4.1) | 22 MB debug build |

### Install on Android
1. Enable **Settings → Security → Install unknown apps** for your file manager or browser.
2. Download **`milk-audit-v1.4.1-release.apk`** (`3.7 MB`) and tap **Install**, or install via USB:
   ```
   adb install -r milk-audit-v1.4.1-release.apk
   ```
   *(Existing `v1.3.0` / `v1.4.0` signed release installs update in place without losing data. If migrating from a pre-`v1.3.0` debug build, export a `.msar` backup first, uninstall the old debug app, then install `v1.4.1` and import your backup.)*
3. Requires Android **8.0 (API 26)** or higher. No internet permission — all data stays on your device.

---

## 🪟 Windows Desktop App (`.exe` Setup Wizards — No Java Needed)

| Edition | File | Notes |
|---------|------|-------|
| **Full Desktop Setup (`.exe`)** | [MilkSocietyAuditGenerator-1.4.1-Setup.exe](../../releases/tag/v1.4.1) | **102 MB** · Interactive Compose Desktop Setup Wizard with bundled Java runtime (Windows 10/11 + Win7 software render fallback) |
| **Lite WebView2 Setup (`.exe`)** | [MilkAuditLite-1.4.1-Setup.exe](../../releases/tag/v1.4.1) | **46 MB** · Interactive lightweight WebView2/Browser Setup Wizard (**recommended for Windows 7 / 8 / low-RAM PCs**) |

### Install on Windows (7 / 8 / 10 / 11)
1. Download **`MilkSocietyAuditGenerator-1.4.1-Setup.exe`** (Full) or **`MilkAuditLite-1.4.1-Setup.exe`** (Lite).
2. Double-click the `.exe` Setup Wizard (if Windows SmartScreen prompts for an unsigned Windows installer, click **More info → Run anyway**).
3. Follow **Next → Install → Finish** — it installs into your user profile (`%LOCALAPPDATA%\Programs\...`), requires **no Administrator privileges** and **no Java installation**, and launches automatically.
4. Both editions run the **exact same Kotlin accounting engine** and read/write the same SQLite database (`%LOCALAPPDATA%\MpcsAudit\mpcs_audit.db`) and `.msar` backups.

---

## 🐧 Linux Desktop App

| Format | File | Notes |
|--------|------|-------|
| **Debian / Ubuntu (`.deb`)** | [milksocietyauditgenerator_1.4.1-1_amd64.deb](../../releases/tag/v1.4.1) | **109 MB** · Native `.deb` package with bundled Java runtime |
| **Portable (`.tar.gz`)** | [milk-audit-desktop-v1.4.1-linux.tar.gz](../../releases/tag/v1.4.1) | **93 MB** · Runnable JAR + `run-linux.sh` (requires Java 17+) |

### Install on Linux
```bash
# Debian / Ubuntu:
sudo dpkg -i milksocietyauditgenerator_1.4.1-1_amd64.deb

# Portable (any distro with Java 17+):
tar -xzf milk-audit-desktop-v1.4.1-linux.tar.gz
./run-linux.sh
```
Data is stored locally in `~/.local/share/mpcs-audit/mpcs_audit.db`.

---

## ✨ Features (Android, Windows & Linux Parity)

- **Societies & Years**: Multiple societies; open/close/reopen/carry-forward financial years
- **Full Audit Workflow**: Opening Wizard, Milk Data (Create / Edit / Delete), Day Book (including `P2_OTHER` / `R1_OTHER` Schedule headings + Notes), Bank, Union, Schedules 1–8, Stock & Manual
- **Statements & Checks**: R&C, Trading, P&L, Balance Sheet with comparatives + 10 automated audit checks
- **PDF & Excel Export**: Clean, non-overlapping bilingual Tamil (`Noto Sans Tamil`) + English (`Noto Sans`) vector PDF + formula-live `.xlsx`
- **Portable `.msar` Backup**: AES-256-GCM (`MSARENC1`) encrypted backups work across Android, Windows, and Linux
- **Bilingual UI**: Switch between English / தமிழ் / Bilingual live

---

*Tamil Nadu Milk Producers Co-operative Societies Audit Tool*  
*தமிழ்நாடு பால் உற்பத்தியாளர் கூட்டுறவு சங்கங்கள் தணிக்கை கருவி*
