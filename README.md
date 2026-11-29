# 🥛 Milk Society Audit Report Generator

> **Releases-only repository** — source code is private.  
> Download the latest APK below and install it on your Android phone.

---

## 📱 Android App

| Version | Date | Download |
|---------|------|----------|
| **v1.0.0** | 2026-11-29 | [milk-audit-v1.0.0-debug.apk](../../releases/tag/v1.0.0) |

### Install (Sideload)
1. On your Android phone go to **Settings → Security → Install unknown apps** and enable it for your file manager or browser.
2. Download the APK from the [Releases page](../../releases).
3. Tap the downloaded file and follow the prompts.
4. Or install via USB with ADB:
   ```
   adb install milk-audit-v1.0.0-debug.apk
   ```

### Requirements
- Android **8.0 (API 26)** or higher
- ~40 MB free storage
- No internet permission — all data stays on your device

---

## 🖥️ Desktop App (Windows)

> **Coming soon** — Compose Desktop build in progress.  
> Will support Windows 10/11 (64-bit), Tamil/English bilingual, reads/writes the same `.msar` backup files as the Android app.

---

## ✨ Features

| Feature | Detail |
|---------|--------|
| **Societies & Years** | Manage multiple milk societies; open/close financial years |
| **Opening Wizard** | Step-by-step opening balance entry |
| **Milk Data** | Daily member-wise milk collection entry |
| **Day Book** | Cash/bank transaction register |
| **Bank Transactions** | Bank ledger with reconciliation |
| **Union Calculations** | Union levy, incentive & deduction workings |
| **Schedules 1–8** | Full schedule workings per MPCS norms |
| **Stock & Manual Heads** | Stock register and manual accounting entries |
| **Statements** | R&C, Trading, P&L, Balance Sheet with comparatives |
| **Check Centre** | 20+ automated audit checks with deep links to sources |
| **PDF Export** | Bilingual Tamil/English audit report PDF |
| **Excel Export** | Full workbook with formulas for all statements |
| **Backup / Restore** | Rolling local `.msar` backups + password-protected portable export |
| **App Lock** | PIN + biometric (fingerprint/face) |
| **Bilingual UI** | Switch between Tamil / English / Bilingual at any time |

---

## 🗂️ Backup Files (.msar)

`.msar` files are **device-bound rolling backups** by default.  
Use **Settings → Export Encrypted Backup** to create a **password-protected `.msar`** that can be moved to any device or used as an archive.

> ⚠️ Local rolling backups are tied to this device and app install.  
> Only the exported password-protected `.msar` can be restored on a different device.

---

## 📄 Release Notes

### v1.0.0 (2026-11-29)
- Full audit workflow from opening balances to signed PDF report
- Bilingual Tamil / English throughout
- Year close, carry-forward, locked-year guard, reopen
- App Lock: PIN + biometric
- Colourful UI with branded icon and splash screen
- Per-screen bilingual help guides (first-time use)
- 81 automated tests passing

---

## 🔒 Privacy & Security

- **No internet permission** — the app cannot send any data anywhere
- All audit data is stored only on your device
- Backups are AES-256 encrypted when exported
- Source code is kept in a private repository; only signed binaries are published here

---

*Tamil Nadu Milk Producers Co-operative Societies Audit Tool*  
*தமிழ்நாடு பால் உற்பத்தியாளர் கூட்டுறவு சங்கங்கள் தணிக்கை கருவி*
