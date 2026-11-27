<div align="center">

# Mediroza Hospital
### Patient Portal Security Assessment

**Authorized lab assessment · Public, privacy-sanitized edition**

[![Assessment](https://img.shields.io/badge/assessment-security%20review-167D8D?style=for-the-badge)](#assessment-focus)
[![Evidence](https://img.shields.io/badge/evidence-redacted-4A6FA5?style=for-the-badge)](#evidence)
[![Report](https://img.shields.io/badge/report-PDF-AD5D3A?style=for-the-badge)](Assessment-Report-Public.pdf)

[Open the animated project showcase (GitHub Pages)](https://trapgeek571.github.io/mediroza-hospital-security-assessment/) · [Read the public report](Assessment-Report-Public.pdf)

</div>

---

## About

A lab assessment reviewing patient-portal risks around input handling, protected documents, and information exposure. This repository is prepared for public sharing: screenshots are redacted, and the included PDF is a concise sanitized summary.

> **Privacy note:** The original source report and unredacted screenshots are excluded from Git. No patient identifiers, credentials, passwords, or hashes are published here.

## Assessment focus

| Area | Risk reviewed |
| --- | --- |
| Input handling | SQL injection |
| Document security | Weak PDF protection |
| Information exposure | Unnecessary disclosure of sensitive data |

## Evidence

The images below are redacted for privacy. Select an image to view it at full size.

<details>
<summary><strong>Portal access screenshot</strong></summary>
<br>
<a href="evidence/public/portal-access-redacted.png"><img src="evidence/public/portal-access-redacted.png" alt="Portal screenshot with target address, contact details, and report details redacted" width="760"></a>
</details>

<details>
<summary><strong>PDF security command output</strong></summary>
<br>
<a href="evidence/public/pdf-decryption-output-redacted.png"><img src="evidence/public/pdf-decryption-output-redacted.png" alt="PDF command screenshot with sensitive output redacted" width="760"></a>
</details>

<details>
<summary><strong>Password audit output</strong></summary>
<br>
<a href="evidence/public/password-audit-output-redacted.png"><img src="evidence/public/password-audit-output-redacted.png" alt="Password audit screenshot with passwords, hashes, and report text redacted" width="760"></a>
</details>

## Report

[View or download the sanitized assessment report (PDF)](Assessment-Report-Public.pdf)

GitHub can preview the PDF in-browser; the [project showcase](index.html) also includes an embedded report viewer when published with GitHub Pages.

To publish the showcase, set the repository's **Settings → Pages → Build and deployment → Source** to **GitHub Actions**, then run **Deploy project showcase** from the Actions tab. Future changes to the site files deploy automatically.

## Recommendations

- Use parameterized database queries and server-side validation.
- Protect documents with strong encryption and appropriately managed access controls.
- Minimize sensitive data in portal views, exports, and logs.

---

<div align="center">
Prepared for responsible public sharing · Evidence redacted
</div>
