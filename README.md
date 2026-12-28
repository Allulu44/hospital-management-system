# Wasl (وصل) – Hospital Management System

![Wasl home page](screenshots/home-desktop.png)

Wasl is a bilingual (Arabic/English) hospital management system prototype for multi-branch healthcare groups in Saudi Arabia.
It covers the daily work of reception, doctors, nurses, medical records and the privacy office, with security built for sensitive health data.

> **Note:** the source code is private. This repository shows the system's features, architecture and screens.
> All screenshots use synthetic (made-up) data only. A live demo is available on request.

**How it was built:** I directed AI coding tools to write the code and automated tests, planned the phases, and tested the system manually.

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

### Clinical record
- Walk-in visits, vital signs with trend charts, and diagnoses coded in ICD-10-AM
- Clinical notes with autosaved drafts, signing with a second identity check, and addenda
- Allergies and problem list, visible to treating clinicians across branches
- Recording an allergy at any branch ends "no known allergies" everywhere
- Patient documents such as consent forms, checked before they are stored

### Insurance, billing and NPHIES claims
- Patient coverage, payers and NPHIES eligibility checks
- Price lists and payer contracts, with co-pay caps
- Visit charges, patient and payer invoices, payments and credit notes, with gap-free invoice numbers
- Pre-authorizations and claims sent as FHIR R4 messages, with SBS service codes required
- Claim tracking by stage, rejection reasons, information requests and resubmission
- Every claim message is checked with the official FHIR validator in CI

### ZATCA e-invoicing (FATOORA phase 2)
- Every invoice and credit note becomes a ZATCA e-invoice: UBL 2.1 XML, hash-chained per branch, signed with ECDSA (secp256k1) and carrying the QR code
- Payer (B2B) invoices are cleared before they are shared; patient (B2C) invoices are reported within seconds, well inside ZATCA's 24 hours
- VAT decided line by line from a rule table: 15% standard, zero rate for citizens and for qualifying medicines, with ZATCA exemption codes
- One e-invoicing unit per branch, onboarded with the FATOORA OTP; signing keys never leave AWS KMS
- ZATCA status and e-invoicing units screens, with XML and PDF/A-3 downloads
- Every sample e-invoice is checked against the UBL 2.1 schemas in CI

### Data
- CSV and Excel imports (patients, coverage, appointments, staff) with column mapping, row validation and rollback
- Exports in CSV, Excel, PDF and FHIR, with approval for any file that holds personal data
- The patient record as PDF or FHIR

### Security and privacy
- Sign-in with OIDC and multi-factor authentication
- Role-based access by branch and department (reception, doctor, nurse, department head, medical records, privacy office, billing, claims and finance)
- PostgreSQL row-level security as a second line of defense
- Field-level encryption for ID numbers, contacts and insurance numbers
- Emergency "break-the-glass" access: immediate, time-limited, with a reason, and reviewed afterwards
- An immutable audit trail of every read and change, and a patient access report
- Designed for the Saudi Personal Data Protection Law (PDPL) and NCA cybersecurity controls

### Interface
- A public home page and a short animated intro, with sign-in from the top bar
- Arabic (right to left) and English (left to right)
- Light and dark themes, responsive on desktop and phone
- Accessibility checked against WCAG
- A home screen for each role

---

## Architecture

- A layered design that keeps the interface, business rules and data separate, so each part can change without breaking the others
- A documented API contract that the web app follows exactly
- Built to serve many branches from one system, with each branch's data kept apart

---

## Deployment on AWS

The whole infrastructure is written as code in Terraform, ready to deploy:

- Separate dev, staging and production environments, plus security, logging, shared and backup accounts
- A private network across three availability zones, with a network firewall and a web application firewall
- API and background workers on ECS Fargate, with autoscaling and blue/green releases that roll back on their own
- Aurora PostgreSQL across availability zones, encrypted, with point-in-time recovery and backups copied to a separate account
- A separate encryption key for each purpose, and secrets kept in AWS Secrets Manager
- Data kept inside the approved region, enforced by organization policies
- A deploy pipeline in GitHub Actions with no stored keys: build, security scan, database migrations, then dev → staging → production
- A runbook for deploys, rollbacks, database restores, key rotation, scaling and incidents, with a monthly cost estimate

Every infrastructure change is checked automatically (format, validation, plan tests, tflint and 1,000+ checkov security checks).

---

## Tech stack

| Area | Technology |
|---|---|
| Language | TypeScript |
| Backend | Node.js, Fastify |
| Frontend | React 19, Vite, TanStack Query, i18next, React Aria |
| Database | PostgreSQL 16 |
| Testing | Playwright, axe, k6, OWASP ZAP |
| CI/CD | GitHub Actions, Docker |
| Cloud | AWS: ECS Fargate, Aurora PostgreSQL, ElastiCache, S3, CloudFront, KMS, WAF, CodeDeploy |
| Infrastructure | Terraform |

---

## Quality

- 500+ automated tests: unit, integration, end-to-end, accessibility, load and security scans, plus manual testing
- Every API response documented in the contract is covered by a test
- Load tests keep the main screens under 300 ms (p95)
- Eight automated checks run on every change in GitHub Actions
- No known vulnerabilities in production dependencies (`pnpm audit`)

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
- **Phase 2 in progress:** the clinical record, billing with NPHIES claims and ZATCA e-invoicing are complete. Next: laboratory and pharmacy.
- **Handoff ready:** due diligence summary and handoff runbook prepared for buyers.

---

## Author

**Allulu Almutairi** · [LinkedIn](https://www.linkedin.com/in/allulu-almutairi-739309239)
