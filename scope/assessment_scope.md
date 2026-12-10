# Vulnerability Assessment - Scope Document

## 1. Project Information
Project: Web Application Vulnerability Assessment
Target: OWASP Juice Shop
Assessment Type: Authorized Local Security Assessment
Environment: Windows 11 with Docker Desktop and WSL 2

## 2. Target Information
Application: OWASP Juice Shop
Target URL: http://localhost:3000
Target IP: 127.0.0.1
Hosting: Local Docker Container

## 3. Assessment Objectives
- Identify common web application security weaknesses.
- Inspect network services and exposed ports.
- Review HTTP security headers and cookie attributes.
- Observe potential security alerts using OWASP ZAP Passive Scan.
- Inspect browser-side security information.
- Classify findings by risk.
- Recommend practical remediation measures.

## 4. Authorized Testing Activities
- Localhost-only Nmap service discovery.
- OWASP ZAP passive scanning.
- Browser Developer Tools inspection.
- Manual review of security configurations.
- Evidence collection and documentation.

## 5. Exclusions
- Exploitation of vulnerabilities.
- Brute-force attacks.
- Denial-of-Service testing.
- Destructive testing.
- Testing external systems.
- OWASP ZAP active scanning.

## 6. Authorization
The assessment is performed against a locally hosted,
intentionally vulnerable OWASP Juice Shop instance.
The environment is controlled by the project author.

## 7. Assessment Limitations
Findings apply to this local training application and
must not be represented as vulnerabilities in a real
production business website.

## 8. Reporting
All observations will be validated, documented with
supporting evidence, assigned a risk level and provided
with remediation recommendations.
