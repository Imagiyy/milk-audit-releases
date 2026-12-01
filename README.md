# 🥛 Milk Society Audit Report Generator

> **Releases-only repository** — source code is private.  
> Download the latest **Android (`3.7 MB` Signed Release APK)**, **Windows (`.exe`)**, or **Linux (`.deb` / `.tar.gz`)** builds below.

---

## ✨ What’s New in v1.4.0 (Milk Edit/Delete, Day Book & Opening Balance Sub-Headings, PDF Overlap Fix)

- **Milk Data Edit & Delete**: Added explicit **Edit** and **Delete** controls for already entered **Milk Purchases** and **Milk Sales** across Android, Desktop Full, and Desktop Lite.
- **Day Book `P2_OTHER` & `R1_OTHER` Headings + Inline Notes**:
  - Under **PAYMENT → `P2_OTHER`**: added **`Sch_1_Other Expenses`** (mapped to Schedule 1) and **`Sch_2_Other Expenses`** (mapped to Schedule 2) with a **Notes** field right next to the heading selector.
  - Under **RECEIPT → `R1_OTHER`**: added **`Sch_3_Other Incomes`** (mapped to Schedule 3) with a **Notes** field right next to the heading selector.
- **Opening Balance Sub-Headings, `"Other"` + Notes & Union/Milk Purchase Options**:
  - Added schedule-relevant **sub-heading dropdowns** to schedule headings plus an **`"Other"`** sub-heading option with an inline **Notes** field next to it.
  - Added explicit **`Net receivable A – Union Account`** under **Sundry Debtors** (Schedule 5) and **`Net payable A – Milk Purchase`** under **Sundry Creditors** (Schedule 4).
- **Downloaded PDF Overlap Fix**: Eliminated overlapping text in exported PDFs on Desktop, Lite (proper header/body/footer margins, landscape Comparative & Schedules 1–8 pages, widened amount/ID columns, and text wrapping), and Android (dynamic header/footer/banner/section-heading measurement and unified font sizing).
- *(Includes v1.3.0’s signed 3.7 MB R8 APK, Room/SQLite WAL tuning, security hardening, Sanzo Wada 3-Color Japanese Palette, contextual pointers & walkthroughs, and interactive Inno Setup Windows wizards.)*

---

## 📱 Android App

| Version | File | Notes |
|---------|------|-------|
| **v1.4.0 (Recommended)** | [milk-audit-v1.4.0-release.apk](../../releases/tag/v1.4.0) | **3.7 MB · Signed & R8-optimized release APK** — installs directly on Android 8.0+ |
| **v1.4.0 (Debug)** | [milk-audit-v1.4.0-debug.apk](../../releases/tag/v1.4.0) | 22 MB debug build |

### Install on Android
1. Enable **Settings → Security → Install unknown apps** for your file manager or browser.
2. Download **`milk-audit-v1.4.0-release.apk`** (`3.7 MB`) and tap **Install**, or install via USB:
   ```
   adb install -r milk-audit-v1.4.0-release.apk
   ```
   *(If upgrading from a pre-`v1.3.0` debug build to the signed `release` APK, export an `.msar` backup first, uninstall the old debug build once, then install `milk-audit-v1.4.0-release.apk` and import your backup. Existing `v1.3.0` release installs update in place.)*
3. Requires Android **8.0 (API 26)** or higher. No internet permission — all data stays on your device.

---

## 🪟 Windows Desktop App (`.exe` Setup Wizards — No Java Needed)

| Edition | File | Notes |
|---------|------|-------|
| **Full Desktop Setup (`.exe`)** | [MilkSocietyAuditGenerator-1.4.0-Setup.exe](../../releases/tag/v1.4.0) | **102 MB** · Interactive Compose Desktop Setup Wizard with bundled Java runtime (Windows 10/11 + Win7 software render fallback) |
| **Lite WebView2 Setup (`.exe`)** | [MilkAuditLite-1.4.0-Setup.exe](../../releases/tag/v1.4.0) | **46 MB** · Interactive lightweight WebView2/Browser Setup Wizard (**recommended for Windows 7 / 8 / low-RAM PCs**) |

### Install on Windows (7 / 8 / 10 / 11)
1. Download **`MilkSocietyAuditGenerator-1.4.0-Setup.exe`** (Full) or **`MilkAuditLite-1.4.0-Setup.exe`** (Lite).
2. Double-click the `.exe` Setup Wizard (if Windows SmartScreen prompts for an unsigned Windows installer, click **More info → Run anyway**).
3. Follow **Next → Install → Finish** — it installs into your user profile (`%LOCALAPPDATA%\Programs\...`), requires **no Administrator privileges** and **no Java installation**, and launches automatically.
4. Both editions run the **exact same Kotlin accounting engine** and read/write the same SQLite database (`%LOCALAPPDATA%\MpcsAudit\mpcs_audit.db`) and `.msar` backups.

---

## 🐧 Linux Desktop App

| Format | File | Notes |
|--------|------|-------|
| **Debian / Ubuntu (`.deb`)** | [milksocietyauditgenerator_1.4.0-1_amd64.deb](../../releases/tag/v1.4.0) | **109 MB** · Native `.deb` package with bundled Java runtime |
| **Portable (`.tar.gz`)** | [milk-audit-desktop-v1.4.0-linux.tar.gz](../../releases/tag/v1.4.0) | **93 MB** · Runnable JAR + `run-linux.sh` (requires Java 17+) |

### Install on Linux
```bash
# Debian / Ubuntu:
sudo dpkg -i milksocietyauditgenerator_1.4.0-1_amd64.deb

# Portable (any distro with Java 17+):
tar -xzf milk-audit-desktop-v1.4.0-linux.tar.gz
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
