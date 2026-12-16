# Wasl (وصل) – Hospital Management System

![Wasl home page](screenshots/home-desktop.png)

Wasl is a complete, bilingual (Arabic/English) hospital management system for multi-branch healthcare groups in Saudi Arabia.
It covers the daily work of reception, doctors, nurses, medical records and the privacy office, with security built for sensitive health data.

> **Note:** the source code is private. This repository shows the system's features and screens.
> All screenshots use synthetic (made-up) data only. A live demo is available on request.

---

## Features

### Patients
- Registration with exact and near-duplicate detection
- Search by Arabic or English name, file number or date of birth
- Patient summary with masked ID numbers, visit history and change history
- Merging duplicate records across branches
- Consents per purpose, with withdrawal

### Appointments
- Booking calendar with Gregorian and Hijri dates
- Protection against double booking, with the nearest free times offered
- Daily clinic list: arrival, check-in, start, completion and no-show
- Follow-up booking by doctors for their own patients
- Clinic schedules and daily overbooking limits

### Insurance
- Patient coverage and payers
- NPHIES-ready eligibility checks

### Data
- Bring in data from older systems using CSV and Excel files, with every row checked before saving
- Export reports and patient records in Excel, PDF and FHIR, with approval for any file that holds personal data

### Security and privacy
- Secure sign-in with multi-factor authentication
- Each staff member sees only what their role and branch allow
- Sensitive data is encrypted, and every access is recorded
- Emergency access for urgent cases, reviewed afterwards
- Built for the Saudi Personal Data Protection Law (PDPL)

### Interface
- A public home page and a short animated intro, with sign-in from the top bar
- Arabic (right to left) and English (left to right)
- Light and dark themes, responsive on desktop and phone
- Accessibility checked against WCAG
- A home screen for each role

---

## Deployment

Ready to deploy on AWS, with separate test and production environments, automatic backups and an automated release pipeline.

---

## Tech stack

TypeScript · React · Node.js · PostgreSQL · Docker · Terraform · AWS · GitHub Actions

---

## Quality

- 350+ automated tests, run on every change
- Checked for accessibility, speed and security

---

## Screenshots

All screenshots use synthetic (made-up) data, shown in Arabic.

| Intro | Home page on a phone |
|---|---|
| ![Intro](screenshots/intro.png) | ![Home page on a phone](screenshots/home-phone.png) |

| NPHIES eligibility check | Adding insurance coverage |
|---|---|
| ![NPHIES eligibility check](screenshots/nphies-eligibility.png) | ![Adding insurance coverage](screenshots/add-coverage.png) |

| Import wizard: column mapping | Export request with approval |
|---|---|
| ![Import wizard](screenshots/import-mapping.png) | ![Export request](screenshots/export.png) |

| Patient access report | Audit log search |
|---|---|
| ![Patient access report](screenshots/access-report.png) | ![Audit log search](screenshots/audit-search.png) |

---

## Status

- **Phase 1 complete:** patients, appointments, insurance, imports and exports, audit, the public home page, tests and AWS deployment.
- **Next, phase 2:** billing and NPHIES claims, ZATCA e-invoicing, the clinical record, laboratory and pharmacy.

---

## Author

**Allulu Almutairi** · [LinkedIn](https://www.linkedin.com/in/allulu-almutairi-739309239)
