# Vulnerability Assessment Report for a Live Website

## Overview
This project focuses on performing a basic **Vulnerability Assessment** on a live website using security tools. The objective is to identify common web vulnerabilities and provide remediation steps.

## Objective
- Identify common web vulnerabilities
- Analyze security risks in a website
- Classify vulnerabilities based on severity
- Provide remediation recommendations

## Tools Used
- Nmap
- OWASP ZAP (Passive Scan)
- Browser Developer Tools
- Canva (Report Design)

## Methodology

### 1. Reconnaissance
Basic information about the target website was collected using **Nmap scanning**.

### 2. Vulnerability Scanning
Performed passive scanning using **OWASP ZAP** to detect potential security issues.

### 3. Analysis
The discovered vulnerabilities were analyzed and classified based on their severity level.

### 4. Reporting
A professional vulnerability assessment report was created including findings and remediation steps.

## Key Findings
- Website not using HTTPS
- Outdated PHP Version
- Insecure Cookie Configuration

## Risk Classification
| Vulnerability | Risk Level |
|---------------|------------|
| No HTTPS | High |
| Outdated PHP Version | Medium |
| Insecure Cookies | Medium |

## Remediation
- Enable **HTTPS** to secure communication.
- Update the **PHP version** to the latest supported release.
- Configure **secure cookie settings** such as HttpOnly and Secure flags.

## Project Files
- Vulnerability Assessment Report
- Screenshots of scanning results
- Security analysis documentation

## Conclusion
This project demonstrates how vulnerability assessment helps identify security weaknesses in web applications and provides recommendations to improve system security.
