# Security Validation and Compliance Engineering

This repository contains the implementation and documentation for **software verification and validation*. The project demonstrates validation criteria development, continuous validation automation using GitHub Actions, security validation using OWASP ZAP, and compliance evidence management for audit readiness.

## Project Objectives

The purpose of this repository is to:

* Develop measurable validation criteria for a university management system.
* Create a structured validation checklist.
* Implement Continuous Integration (CI) validation using GitHub Actions.
* Perform security vulnerability assessment using OWASP ZAP.
* Maintain validation risk and compliance documentation.
* Provide audit-ready validation evidence.

```

## Technologies and Tools Used

* **OWASP ZAP** – Security validation and vulnerability assessment
* **GitHub Actions** – Continuous Integration (CI) validation automation
* **GitHub Repository** – Version control and compliance evidence management
* **Excel / Word Docs** – Validation checklist and compliance records

## Section A – Validation Criteria Engineering

The project includes measurable validation criteria for the following university management system modules:

* Student Login
* Online Assignment Submission
* Attendance Tracking
* Faculty Dashboard
* Activity Logging

A structured validation checklist was designed for implementation tracking and documentation.

## Section B – Continuous Validation using GitHub Actions

A CI workflow is implemented to automate validation whenever code is committed to the repository.

### Features of CI Pipeline

* Dependency installation
* Automated test execution
* Validation log generation
* Uploading validation artifacts

### Workflow Location

```text
.github/workflows/validation.yml
```

## Section C – Security Validation using OWASP ZAP

OWASP ZAP is used to validate the web application against structural vulnerabilities.

### Security Validation Process

1. Configure target web application.
2. Perform passive scanning.
3. Execute active vulnerability scanning.
4. Classify vulnerabilities by severity.
5. Generate validation evidence and reports.

### Common Vulnerabilities Assessed

* SQL Injection (SQLi)
* Cross-Site Scripting (XSS)
* Broken Authentication
* Security Misconfiguration
* Sensitive Data Exposure

### Deliverables

* ZAP Scan Report
* Vulnerability Severity Table
* Security Logs
* Evidence Screenshots
* Mitigation Recommendations

## Section D – Validation Risk and Compliance

A validation risk register is included to identify security and compliance risks.

### Example Risks

| Risk ID | Description             | Severity |
| ------- | ----------------------- | -------- |
| VR-01   | Unauthorized Access     | High     |
| VR-02   | Sensitive Data Exposure | High     |
| VR-03   | Missing Audit Evidence  | Medium   |

The repository structure is designed to support **audit readiness** and **compliance evidence management**.

#

## Evidence Required for Submission

Upload the following implementation evidence:

* Validation checklist document
* GitHub Actions YAML workflow
* OWASP ZAP scan report
* Validation screenshots/logs
* Validation risk register
* Compliance evidence documents

## Learning Outcomes

By completing this project, the following concepts are demonstrated:

* Validation Engineering
* Continuous Validation Automation
* Security Testing and Vulnerability Assessment
* Risk Management
* Compliance Documentation
* Audit Readiness

## Author

**Student Name:**Muhammad Monam Majeed
**Course:** software Validation and verification
**Semester:** 6 
**University:** Lahore Garison university 

---

This repository demonstrates a practical implementation of **Security Validation and verification
