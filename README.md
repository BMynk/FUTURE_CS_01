# FUTURE_CS_01

**Vulnerability Assessment Report**  
*Future Interns Cyber Security Internship*

A comprehensive vulnerability assessment and penetration testing project performed on the intentionally vulnerable web application **http://testphp.vulnweb.com** as part of the Future Interns Cyber Security Internship program.

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Scope](#scope)
- [Tools Used](#tools-used)
- [Key Findings](#key-findings)
- [Project Structure](#project-structure)
- [Report](#report)
- [Screenshots](#screenshots)
- [License](#license)

## Project Overview

This repository documents the full process of conducting a vulnerability assessment on `testphp.vulnweb.com` — a well-known training target used for practicing web application security testing. The assessment combined automated scanning, manual verification, and detailed reporting.

**Author**: Mishael Kwaku Yeboah  
**Date**: June 2026

## Scope

- Network reconnaissance and port scanning
- Web application vulnerability scanning (OWASP ZAP)
- Identification of common web vulnerabilities (XSS, missing security headers, information disclosure, etc.)
- Documentation with evidence and remediation recommendations

## Tools Used

- **Nmap** — Network discovery, service enumeration, and OS detection
- **OWASP ZAP** (by Checkmarx) — Automated web vulnerability scanner
- **Browser DevTools** — Manual inspection of headers, cookies, and console
- **Manual analysis** — Verification of findings

## Key Findings

The scan revealed multiple security issues typical of intentionally vulnerable applications, including:

- **Cross-Site Scripting (XSS)**
- Missing security headers (Content Security Policy, X-Content-Type-Options, etc.)
- Information disclosure (server version leaks, suspicious comments)
- Cookie attribute issues (missing SameSite)
- Subresource Integrity (SRI) missing
- Potential session management weaknesses

Full details, risk ratings, evidence, and remediation steps are available in the detailed PDF report.

## Project Structure

```bash
FUTURE_CS_01/
├── Report/
│   └── Vulnerability_Assessment_Report_Mishael_Kwaku_Yeboah_2.pdf   # Complete formal report
├── Screenshots/
│   ├── 01_nmap_version.png
│   ├── 02_nmap_scan_results.png
│   ├── 04_zap_xss.png
│   └── ... (full set of evidence screenshots)
├── nmap_scan.txt                          # Raw Nmap output
├── 2026-06-09-ZAP-Report-.html            # ZAP HTML report
├── ZAP by Checkmarx Scanning Report.html  # Additional ZAP export
├── LICENSE.md
└── README.md
