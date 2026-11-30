
# 🛡️ Mediroza General Hospital – Penetration Testing Report

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-blue)
![Testing](https://img.shields.io/badge/Project-Penetration%20Testing-red)
![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-black)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview

This project documents a Black-Box Penetration Testing Assessment of Mediroza General Hospital as part of Week 4 of the Cybersecurity & Ethical Hacking Internship Program at Networkwalks.

The assessment focuses on identifying web application vulnerabilities, authentication weaknesses, PDF encryption issues, metadata exposure, and publicly accessible database backups.

**Testing was conducted in an authorized educational environment with written permission.**

## 👨‍💻 Project Information

| Detail | Information |
|---|---|
| Pentester | Abdullah Husnain |
| Organization | Networkwalks |
| Program | B084 |
| Project | Week 4 – Penetration Testing |
| Target | Mediroza General Hospital |
| Testing Type | Black-Box Penetration Testing |
| Date | 30 November 2026 |

## 🎯 Project Objectives

- Perform website reconnaissance.
- Identify hidden directories using `robots.txt`.
- Assess login authentication security.
- Identify SQL injection vulnerabilities.
- Evaluate PDF encryption strength.
- Perform PDF metadata analysis.
- Identify exposed database backups.
- Analyze security risks and recommend remediation.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| curl | Web server reconnaissance |
| wget | File retrieval |
| Web Browser | Login testing |
| Networkwalks Hash Calculator | PDF hash extraction |
| Networkwalks Password Cracker | PDF password assessment |
| John the Ripper | Dictionary-based password testing |
| qpdf | PDF decryption |
| ExifTool | Metadata analysis |
| ChatGPT | SQL data analysis |

## 🔍 Testing Phases

### Phase 1: Reconnaissance & Initial Access

- Analyzed `robots.txt`.
- Identified hidden directories.
- Discovered the patient login portal.
- Identified username enumeration.
- Tested SQL injection authentication weaknesses.

### Phase 2: PDF Encryption Assessment

- Extracted PDF password hashes.
- Performed dictionary-based password testing.
- Evaluated PDF password strength.
- Decrypted the authorized test documents.

### Phase 3: Deep Reconnaissance

- Analyzed PDF metadata using ExifTool.
- Identified legacy backup references.
- Examined publicly exposed backup directories.
- Analyzed staff and shareholder database records.

### Phase 4: Risk Analysis & Reporting

- Documented discovered vulnerabilities.
- Classified findings according to risk levels.
- Prepared security recommendations.
- Compiled technical evidence.

## ⚠️ Key Security Findings

| # | Vulnerability | Risk Level |
|---|---|---|
| 1 | SQL Injection Login Bypass | Critical |
| 2 | Exposed Backup Directory | Critical |
| 3 | Plain-Text Staff & Shareholder Data | Critical |
| 4 | Unauthorized Access to Encrypted PDFs | High |
| 5 | Weak PDF Passwords | High |
| 6 | Username Enumeration | Medium |
| 7 | Sensitive PDF Metadata | Medium |

## 🔐 Security Recommendations

1. Implement parameterized SQL queries and prepared statements.
2. Disable detailed database errors in production.
3. Remove exposed backup files from public directories.
4. Disable directory listing on web servers.
5. Store sensitive documents outside the public web root.
6. Enforce strong, unique PDF passwords.
7. Use generic authentication error messages.
8. Remove sensitive metadata before sharing documents.

## 📸 Evidence & Documentation

The complete penetration testing report includes:

- Reconnaissance evidence.
- Login security testing.
- PDF password assessment.
- Metadata extraction results.
- Database exposure analysis.
- Risk assessment tables.
- Remediation recommendations.

**Full Report:** `Week 4 Penetration Testing Report - Mediroza General Hospital.pdf`

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Web application security assessment.
- Black-box penetration testing.
- SQL injection vulnerability analysis.
- Password hash and encryption assessment.
- Digital document forensics.
- Database exposure identification.
- Vulnerability reporting and remediation.

## ⚖️ Disclaimer

This project is intended strictly for educational and authorized cybersecurity testing.

All testing activities must be performed only on systems for which explicit authorization has been granted.

Unauthorized access, data extraction, or exploitation is illegal.

---

## 👨‍💻 Author

**Abdullah Husnain**

Cybersecurity & Ethical Hacking Intern  
Networkwalks – B084

---
⭐ If you find this project useful, consider giving this repository a star!
