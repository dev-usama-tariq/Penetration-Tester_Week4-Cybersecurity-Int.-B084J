# Week 4 — Mediroza General Hospital Pentest (Batch B082)

> **Educational use only.** This writeup documents an authorized training exercise against a lab target (`medirozahospital.com`) provided by Networkwalks. These techniques must never be used against any system without explicit written permission from its owner.

**Author:** Muhammad Usama Tariq
**Batch:** B082
**Target:** `https://medirozahospital.com`
**Status:** Complete ✅

---

## Table of Contents

- [Overview](#overview)
- [Milestone 1 — Initial Access](#milestone-1--initial-access)
- [Milestone 2 — Cracking the Encryption](#milestone-2--cracking-the-encryption)
- [Milestone 3 — Deep Reconnaissance](#milestone-3--deep-reconnaissance)
- [Findings Summary](#findings-summary)
- [Evidence — Exposed Staff Data](#evidence--exposed-staff-data)
- [Evidence — Exposed Shareholder Data](#evidence--exposed-shareholder-data)
- [Recommendations](#recommendations)
- [Tools Used](#tools-used)

---

## Overview

This repo documents the Week 4 penetration test chain, from initial recon through to a full data exposure, performed against the Mediroza General Hospital training lab. The attack path moved through five stages:

1. Recon via `robots.txt`
2. Authentication bypass via SQL injection
3. Password cracking of downloaded PDF reports
4. A metadata leak pointing to a forgotten backup folder
5. Exposure of a full database backup (staff salaries + shareholder equity)

---

## Milestone 1 — Initial Access

| Step | Action | Command / URL | Result |
|---|---|---|---|
| 1 | Recon `robots.txt` | `curl https://medirozahospital.com/robots.txt` | Disclosed `/patient/`, `/staff/`, `/old/` |
| 2 | Find login page | `https://medirozahospital.com/patient/login.php` | Login form found |
| 3 | Username enumeration | `bob` / `test123` → *"Username not found"*; `admin` / `test123` → *"Incorrect password"* | Confirmed `admin` is a valid account |
| 4 | Test SQLi | `admin'` / `test123` | MySQL syntax error returned — field is injectable |
| 5 | Bypass login | `admin' -- ` / any password | Authenticated as `admin`; portal loaded |
| 6 | Download reports | Portal page | `patient_report_1.pdf`, `patient_report_2.pdf`, `patient_report_3.pdf` |

---

## Milestone 2 — Cracking the Encryption

| File | Wordlist Used | Cracked Password |
|---|---|---|
| `patient_report_1.pdf` | Built-in (top 100) | `123456` |
| `patient_report_2.pdf` | Built-in (top 100) | `password` |
| `patient_report_3.pdf` | Built-in → failed; JTR list → success | `!@#$%^&` |

Decrypt command used to produce a clean copy for metadata analysis:

```bash
qpdf --password='!@#$%^&' --decrypt patient_report_3.pdf report3_open.pdf
```

---

## Milestone 3 — Deep Reconnaissance

| Step | Action | Command / Finding |
|---|---|---|
| 1 | Read metadata | `exiftool report3_open.pdf` → `Author: j.malik`; `Comments: DB backup moved to /old before site migration, do not delete` |
| 2 | Cross-check recon | `/old/` already flagged in `robots.txt` — two independent clues pointing to the same folder |
| 3 | Open the folder | `https://medirozahospital.com/old/` → directory listing enabled, exposing `mediroza_db_backup_2019.sql` |
| 4 | Download backup | `wget https://medirozahospital.com/old/mediroza_db_backup_2019.sql` |
| 5 | Parse SQL data | Extracted `INSERT INTO staff` and `INSERT INTO shareholders` rows, reformatted into readable tables (below) |
| 6 | Connect the clue | `j.malik` (PDF author) = **Jameel Malik**, IT Systems Administrator, found in the staff table — closing the evidence chain |

---

## Findings Summary

| # | Vulnerability | Location | Risk |
|---|---|---|---|
| 1 | Username enumeration on login page | `/patient/login.php` | Medium |
| 2 | SQL injection login bypass | `/patient/login.php` | **Critical** |
| 3 | Encrypted PDFs accessible after login bypass | `/patient/reports/` | High |
| 4 | Weak PDF passwords crackable with a wordlist | `patient_report_*.pdf` | High |
| 5 | Sensitive metadata left in patient PDF files | `patient_report_3.pdf` | Medium |
| 6 | Forgotten backup folder with directory listing enabled | `/old/` | **Critical** |
| 7 | Confidential staff salaries and shareholder data in plain text | `/old/mediroza_db_backup_2019.sql` | **Critical** |

---

## Evidence — Exposed Staff Data

> Reconstructed from the leaked `.sql` backup. Row highlighted (bold) is the staff member linked to the PDF metadata clue.

| Name | Job Title | Department | Monthly Salary (ZAR) |
|---|---|---|---:|
| Dr. Rajesh Naidoo | Chief Pathologist | Diagnostics Lab | 138,000 |
| Sarah Botha | Chief Financial Officer | Finance | 152,000 |
| Dr. Johan van der Merwe | Medical Director | Management | 160,000 |
| Dr. Anita Naicker | Consultant Cardiologist | Cardiology | 132,000 |
| Dr. Ahmed Kara | Consultant Physician | Internal Medicine | 128,000 |
| Dr. Yusuf Cassim | Senior Registrar | Emergency & Trauma | 74,000 |
| Michael Roberts | HR Director | Human Resources | 96,000 |
| Susan Pretorius | HR Officer | Human Resources | 32,000 |
| **Jameel Malik** | **IT Systems Administrator** | **IT** | **58,000** |
| Thabo Molefe | Network Engineer | IT | 46,000 |
| Nomvula Khumalo | Registered Nurse | Emergency & Trauma | 34,000 |
| Lerato Mokoena | Registered Nurse | Pediatrics | 33,000 |
| Bongani Ndlovu | Registered Nurse | Cardiology | 35,000 |
| Zanele Mahlangu | Nursing Sister | Theatre | 42,000 |
| Kagiso Sithole | Pharmacist | Pharmacy | 61,000 |
| Naledi Zulu | Pharmacy Assistant | Pharmacy | 26,000 |
| Themba Nkosi | Radiographer | Radiology | 44,000 |
| Palesa Radebe | Radiographer | Radiology | 43,000 |
| Deepak Pillay | Lab Technologist | Diagnostics Lab | 41,000 |
| Kavitha Govender | Lab Technician | Diagnostics Lab | 35,000 |
| Dr. Suresh Moodley | Consultant Radiologist | Radiology | 130,000 |
| Dr. Fatima Patel | Pediatrician | Pediatrics | 118,000 |
| Nisha Singh | Physiotherapist | Rehabilitation | 48,000 |
| Dr. Vikram Chetty | Anaesthetist | Theatre | 135,000 |
| David Smith | Facilities Manager | Operations | 52,000 |
| Karen O'Connor | Billing Administrator | Finance | 29,000 |
| James Wilson | Security Supervisor | Operations | 27,000 |
| Linda Fourie | Receptionist | Front Office | 19,000 |
| Peter van Wyk | Procurement Officer | Supply Chain | 38,000 |
| Andile Mbeki | Ward Clerk | Administration | 21,000 |

---

## Evidence — Exposed Shareholder Data

| Shareholder Name | Share % | Shares Held | Share Class |
|---|---:|---:|---|
| Dr. Rajesh Naidoo | 18.00% | 180,000 | Ordinary |
| Cedar Health Holdings (Pty) Ltd | 15.00% | 150,000 | Ordinary |
| Dr. Johan van der Merwe | 12.00% | 120,000 | Ordinary |
| Reddy Family Trust | 11.00% | 110,000 | Ordinary |
| Thabo Molefe | 10.00% | 100,000 | Ordinary |
| Sarah Botha | 9.00% | 90,000 | Ordinary |
| Dr. Ahmed Kara | 8.00% | 80,000 | Preferential |
| Naledi Zulu | 7.00% | 70,000 | Ordinary |
| Michael Roberts | 6.00% | 60,000 | Ordinary |
| Dr. Vikram Chetty | 4.00% | 40,000 | Preferential |

---

## Recommendations

| Area | Fix |
|---|---|
| Username enumeration | Return the same generic error message regardless of whether the username or password was wrong |
| SQL injection | Use parameterised queries / prepared statements — never build SQL from raw user input |
| PDF access control | Store PDFs outside the web root, enforce access control, use strong unique passwords per file |
| PDF metadata | Strip metadata before distribution, e.g. `exiftool -all= filename.pdf` |
| Directory listing / backups | Disable directory listing on all folders; remove or relocate old backups; never store DB backups in a public web folder |

---

## Tools Used

| Tool | Purpose |
|---|---|
| `curl` | Fetch `robots.txt` |
| Browser / manual testing | Login page, enumeration, SQLi testing |
| Networkwalks Hash Calculator | Extract PDF encryption hashes |
| Networkwalks Password Cracker | Crack PDF passwords against wordlists |
| `qpdf` | Decrypt password-protected PDFs |
| `exiftool` | Extract file metadata |
| `wget` | Download exposed backup file |
| ChatGPT / Claude | Parse raw SQL `INSERT` statements into readable tables |

---

*This document is for education purposes only. The target is owned by / licensed to Networkwalks for training. Never apply these techniques to any system without explicit written permission from the owner.*
