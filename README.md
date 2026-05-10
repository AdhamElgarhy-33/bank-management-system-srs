# 📄 Online Bank Management System — Software Requirements Specification

> A complete **Software Requirements Specification (SRS)** for a proposed Online Bank Management System, written following the **IEEE 830 / Karl Wiegers** template.

![Type](https://img.shields.io/badge/type-documentation-blue)
![Format](https://img.shields.io/badge/format-IEEE%20830%20%2F%20Wiegers-orange)
![Status](https://img.shields.io/badge/status-version%201.0%20approved-success)
![Pages](https://img.shields.io/badge/pages-20-informational)

---

## 📌 Overview

This repository contains the **Software Requirements Specification (SRS)** for an Online Bank Management System (BMS). The SRS captures the full functional and non-functional requirements of the proposed system before any implementation begins — covering customer-facing features, staff/admin operations, external interfaces, and quality attributes.

The document was produced as a software engineering deliverable to demonstrate practical use of structured requirements analysis.

---

## 🏦 System Description

The Online Bank Management System is a proposed digital platform that replaces manual banking workflows with a unified, secure online system. It supports:

- **Customers** — register, log in (with 2FA), view balances, deposit online, transfer money, apply for loans, receive biannual reports
- **Staff & Admins** — manage customer accounts, review loan applications, monitor transactions, and audit activity

The system is designed to run on modern phones, tablets, and desktops, and to integrate with external payment gateways and SMS providers.

---

## 🧩 Documented System Features

| # | Feature | Priority |
|---|---|---|
| 3.1 | Customer login / sign-up (with SMS-based 2FA) | High |
| 3.2 | View balance and transaction history | High |
| 3.3 | Deposit (online VISA/debit) & Withdraw (ATM-only) | High |
| 3.4 | Money transfers (own accounts, intra-bank, external) | High |
| 3.5 | Loans — apply, view, manage repayment schedules | High |
| 3.6 | Automatic six-month account report | Medium |

---

## 📑 Document Contents

The SRS follows the standard IEEE 830 structure:

1. **Introduction** — purpose, conventions, audience, scope, references
2. **Overall Description** — product perspective, features, user classes, operating environment, constraints, assumptions & dependencies
3. **System Features** — detailed functional requirements for each major feature, including stimulus/response sequences
4. **External Interface Requirements** — UI screens, hardware, software, and communications interfaces
5. **Non-Functional Requirements** — performance, safety, security, software quality attributes
6. **Other Requirements** — supporting diagrams (use case, activity, sequence)

---

## 🛡️ Non-Functional Requirements (Highlights)

- **Performance:** main screens load in under 3 seconds
- **Reliability:** 99.8% correct operation
- **Availability:** 24/7 uptime target
- **Scalability:** 1,000 concurrent users supported
- **Security:** firewall protection, intrusion detection, SSL/TLS encryption, SMS-based two-factor authentication

---

## 🗂️ Repository Structure

```
bank-management-system-srs/
├── README.md                  # This file
└── srs_template.doc           # Full SRS document
```

---

## 🎓 Skills Demonstrated

- **Requirements engineering** using the IEEE 830 / Wiegers SRS template
- Structured decomposition of a system into **functional** and **non-functional** requirements
- Writing **stimulus / response sequences** to define user interactions
- Defining **external interfaces** (UI screens, payment gateway, SMS service)
- Translating high-level business goals (online banking) into testable requirements
- Awareness of **security, scalability, and reliability** considerations in financial software

---

## 📚 References

- Karl E. Wiegers — *Software Requirements*, the source of the SRS template used here
- [IEEE 830-1998 — Recommended Practice for Software Requirements Specifications](https://standards.ieee.org/standard/830-1998.html)

---

## 📜 License

The SRS template is © 2002 Karl E. Wiegers, used under his permission to "use, modify, and distribute" the template. The contents specific to this project (the Bank Management System requirements) are released for educational reference.

---

## 👤 Author

**Adham**
Cybersecurity Student
Produced as a software engineering / requirements analysis deliverable.
