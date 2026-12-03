# week4-networkwalk

# Mediroza General Hospital: Black-Box Penetration Test Report

**Prepared by:** Jallah Lawuobah, Security Analyst / Penetration Tester
**Engagement:** NetworkWalks, Batch B084, Week 4 Capstone
**Target:** https://medirozahospital.com
**Classification:** Confidential, authorised personnel only

## Contents

`Mediroza_Pentest_Report_Jallah_Lawuobah.pdf`: the full report, covering:

1. Executive summary and key findings
2. Scope, rules of engagement, and methodology (PTES / OWASP WSTG)
3. Detailed findings, with CVSS v3.1 scores and evidence
4. Risk rating matrix
5. Prioritised remediation roadmap

## Summary of Findings

| ID | Finding | Severity | CVSS |
|---|---|---|---|
| FINDING-02 | SQL injection authentication bypass (`/patient/login.php`) | Critical | 9.8 |
| FINDING-03 | Insecure direct object reference in report downloads (`/patient/download.php`) | Critical | 9.1 |
| FINDING-04 | Weak PDF encryption and trivial password | High | 7.5 |
| FINDING-05 | Unsecured staff and legacy endpoints (`/staff/`, `/old/`) | High | 7.2 |
| FINDING-01 | Sensitive path and verbose SQL error disclosure | Medium | 5.3 |

Overall risk posture: **Critical**

## Authorisation and Use

This assessment was carried out in a controlled, authorised training environment with written permission. The methods and proof-of-concept steps described here must not be applied to any system without explicit authorisation.

## Handling Notes

- Section 3.5 contains patient names, dates of birth, patient IDs, and lab results. Redact or pseudonymise these before sharing outside the engagement team.
- The disclaimer references Batch B083 while the cover references Batch B084. Confirm the correct batch number before submission.

## Regenerating the PDF

The PDF was produced from the original `.docx` by converting it to HTML, applying a custom stylesheet, and rendering with wkhtmltopdf. The source HTML is not included in this folder.