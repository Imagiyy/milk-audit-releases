# 🥛 Milk Society Audit Report Generator

> **Releases-only repository** — source code is private.  
> Download the latest **Android (`3.7 MB` Signed Release APK)**, **Windows (`.exe`)**, or **Linux (`.deb` / `.tar.gz`)** builds below.

---

## ✨ Latest Release — v1.4.2 (Consolidated R&C / Balance Sheet, Opening & Union Edit/Delete, Current-Year Opening Sub-Headings)

- **Consolidated Receipts & Charges (`R&C`)**:
  - Sums **Trade Expenses** (Schedule 1), **Establishment & Contingent Expenses** (Schedule 2), **Miscellaneous Income** (Schedule 3), **Adjustment Entries – Sundry Creditors** (Schedule 4), and **Adjustment Entries – Sundry Debtors** (Schedule 5) into single consolidated lines in **Receipts & Charges** across Screen, Android PDF, Desktop FOP PDF, and Excel (`.xlsx`) exports — itemized breakdowns stay cleanly inside **Schedules 1–5**.
- **Consolidated Balance Sheet**:
  - Shows **Sundry Creditors** (`Sch 4`) and **Sundry Debtors** (`Sch 5`) closing due items as single consolidated heads on the Balance Sheet, while preserving Check #7 prior-year agreement and Year-End Carry-Forward.
- **Opening Balance Edit & Delete Everywhere**:
  - Added explicit **Edit** and **Delete** actions next to every entry across **Android**, **Desktop Full**, and **Desktop Lite**, covering Scalar O/Bs, Union & Milk Quick Cards, Schedule Dues, Opening Stock, Schedule 8 Opening Fixed Deposits, and Prior-Year Comparatives.
- **Current-Year Category Sub-Headings in Opening Balance**:
  - Across **all schedules (Schedules 1–8 + Share Capital & Fixed Assets)** on Android, Desktop Full, and Desktop Lite, Opening Balance sub-heading dropdowns now unify all schedule heads plus any current-year category heads & Day Book/Bank Notes targeting that schedule (badged **`Current Year`**) plus **`Other`** with inline Notes.
- **Union Edit & Delete**:
  - Added explicit **Edit** and **Delete** buttons next to every Union entry across **Android**, **Desktop Full**, and **Desktop Lite** (with full **Union** tab, pending due update, reconciliation KPIs, and Edit/Delete actions now live in **Desktop Lite** too).

---

## 📱 Android App

| Version | File | Notes |
|---------|------|-------|
| **v1.4.2 (Recommended)** | [milk-audit-v1.4.2-release.apk](../../releases/tag/v1.4.2) | **3.7 MB · Signed & R8-optimized release APK** — installs directly on Android 8.0+ |
| **v1.4.2 (Debug)** | [milk-audit-v1.4.2-debug.apk](../../releases/tag/v1.4.2) | 22 MB debug build |

### Install on Android
1. Enable **Settings → Security → Install unknown apps** for your file manager or browser.
2. Download **`milk-audit-v1.4.2-release.apk`** (`3.7 MB`) and tap **Install**, or install via USB:
   ```
   adb install -r milk-audit-v1.4.2-release.apk
   ```
   *(Existing `v1.3.0` / `v1.4.0` / `v1.4.1` signed release installs update in place without losing data. If migrating from a pre-`v1.3.0` debug build, export a `.msar` backup first, uninstall the old debug app, then install `v1.4.2` and import your backup.)*
3. Requires Android **8.0 (API 26)** or higher. No internet permission — all data stays on your device.

---

## 🪟 Windows Desktop App (`.exe` Setup Wizards — No Java Needed)

| Edition | File | Notes |
|---------|------|-------|
| **Full Desktop Setup (`.exe`)** | [MilkSocietyAuditGenerator-1.4.2-Setup.exe](../../releases/tag/v1.4.2) | **103 MB** · Interactive Compose Desktop Setup Wizard with bundled Java runtime (Windows 10/11 + Win7 software render fallback) |
| **Lite WebView2 Setup (`.exe`)** | [MilkAuditLite-1.4.2-Setup.exe](../../releases/tag/v1.4.2) | **46 MB** · Interactive lightweight WebView2/Browser Setup Wizard (**recommended for Windows 7 / 8 / low-RAM PCs**) |

### Install on Windows (7 / 8 / 10 / 11)
1. Download **`MilkSocietyAuditGenerator-1.4.2-Setup.exe`** (Full) or **`MilkAuditLite-1.4.2-Setup.exe`** (Lite).
2. Double-click the `.exe` Setup Wizard (if Windows SmartScreen prompts for an unsigned Windows installer, click **More info → Run anyway**).
3. Follow **Next → Install → Finish** — it installs into your user profile (`%LOCALAPPDATA%\Programs\...`), requires **no Administrator privileges** and **no Java installation**, and launches automatically.
4. Both editions run the **exact same Kotlin accounting engine** and read/write the same SQLite database (`%LOCALAPPDATA%\MpcsAudit\mpcs_audit.db`) and `.msar` backups.

---

## 🐧 Linux Desktop App

| Format | File | Notes |
|--------|------|-------|
| **Debian / Ubuntu (`.deb`)** | [milksocietyauditgenerator_1.4.2-1_amd64.deb](../../releases/tag/v1.4.2) | **109 MB** · Native `.deb` package with bundled Java runtime |
| **Portable (`.tar.gz`)** | [milk-audit-desktop-v1.4.2-linux.tar.gz](../../releases/tag/v1.4.2) | **94 MB** · Runnable JAR + `run-linux.sh` (requires Java 17+) |

### Install on Linux
```bash
# Debian / Ubuntu:
sudo dpkg -i milksocietyauditgenerator_1.4.2-1_amd64.deb

# Portable (any distro with Java 17+):
tar -xzf milk-audit-desktop-v1.4.2-linux.tar.gz
./run-linux.sh
```
Data is stored locally in `~/.local/share/mpcs-audit/mpcs_audit.db`.

---

## ✨ Features (Android, Windows & Linux Parity)

- **Societies & Years**: Multiple societies; open/close/reopen/carry-forward financial years
- **Full Audit Workflow**: Opening Wizard (Scalars, Sch 1–8 sub-headings, Stock & FD edit/delete), Milk Data (Create / Edit / Delete), Day Book (`P2_OTHER` / `R1_OTHER` Schedule headings + Notes), Bank, Union (Create / Edit / Delete + 3-section reconciliation), Schedules 1–8, Stock & Manual
- **Statements & Checks**: Consolidated R&C & Balance Sheet, Trading, P&L with comparatives + 10 automated audit checks
- **PDF & Excel Export**: Clean, non-overlapping bilingual Tamil (`Noto Sans Tamil`) + English (`Noto Sans`) vector PDF + formula-live `.xlsx`
- **Portable `.msar` Backup**: AES-256-GCM (`MSARENC1`) encrypted backups work across Android, Windows, and Linux
- **Bilingual UI**: Switch between English / தமிழ் / Bilingual live

---

*Tamil Nadu Milk Producers Co-operative Societies Audit Tool*  
*தமிழ்நாடு பால் உற்பத்தியாளர் கூட்டுறவு சங்கங்கள் தணிக்கை கருவி*
