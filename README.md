# FUTURE_CS_01 – Web Application Vulnerability Assessment

**Future Interns – Cyber Security Internship | Task 1**

An evidence-based security assessment of a locally hosted OWASP Juice Shop application, using network reconnaissance, passive security scanning, and manual HTTP response inspection.

## Project Overview

This project demonstrates a structured web application vulnerability assessment performed against OWASP Juice Shop, an intentionally vulnerable application hosted locally using Docker.

The assessment focused on identifying security configuration weaknesses, reviewing HTTP response headers, examining application configuration responses, and validating automated scanner alerts.

## Assessment Environment

| Item | Details |
|---|---|
| Target | OWASP Juice Shop |
| Target URL | http://localhost:3000 |
| Target IP | 127.0.0.1 |
| Environment | Windows 11, Docker Desktop, WSL 2 |
| Assessment Type | Authorized Local Security Assessment |

## Tools Used

| Tool | Version | Purpose |
|---|---|---|
| Nmap | 7.993 | Localhost service discovery |
| OWASP ZAP | 2.17.0 | Passive web security scanning |
| Chrome Developer Tools | Browser tools | HTTP response inspection |
| Docker Desktop | Local environment | Hosting the target application |
| PowerShell | Windows | Commands and evidence management |

## Assessment Methodology

1. Deployed OWASP Juice Shop locally using Docker.
2. Performed Nmap service discovery against localhost port 3000.
3. Browsed the application while OWASP ZAP performed passive scanning.
4. Inspected HTTP response headers and application configuration using Chrome Developer Tools.
5. Manually reviewed scanner alerts and collected supporting evidence.
6. Classified observations and documented remediation recommendations.

## Key Findings

Two security observations were validated during the assessment.

| ID | Finding | Severity | Validation |
|---|---|---|---|
| F-01 | Content Security Policy Header Not Set | Medium | Confirmed missing on homepage |
| F-02 | Private IP Address Disclosure | Low | Confirmed in application configuration response |

Additional scanner observations were documented separately:

- CORS wildcard configuration.
- Socket.IO transport identifier in URL.
- Anti-clickjacking header alert.
- X-Content-Type-Options alert.
- Unix timestamp disclosure alert.

These additional observations were not classified as confirmed vulnerabilities because their security impact was not established.

## Repository Structure

```text
Web-Vulnerability-Assessment/
├── evidence/
│   ├── browser_inspection/
│   ├── screenshots/
│   └── zap/
│       ├── zap-passive-report-public.html
│       └── zap-passive-report-public.json
├── findings/
│   └── findings-register.csv
├── reconnaissance/
│   └── nmap-juice-shop.txt
├── report/
│   └── Web-Application-Vulnerability-Assessment.pdf
├── scope/
│   └── assessment_scope.md
├── .gitignore
└── README.md
```

Original ZAP reports containing unredacted Socket.IO transport identifiers are excluded from public commits. Sanitized copies are provided for review.

## Evidence and Deliverables

- PDF vulnerability assessment report.
- Nmap service discovery output.
- OWASP ZAP passive scan reports (sanitized public copies).
- Browser inspection screenshots.
- Findings register in CSV format.
- Assessment scope document.

## Scope and Safety

Testing was restricted to the locally hosted OWASP Juice Shop environment under the project author's control.

The assessment did not include:

- Exploitation of vulnerabilities.
- Brute-force testing.
- Denial-of-Service testing.
- Destructive testing.
- Testing external systems.
- OWASP ZAP active scanning.

## Limitations

This was a limited local training assessment, not a comprehensive penetration test. Findings describe the behavior observed in the local environment and must not be interpreted as vulnerabilities in a production business application.

## References

- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [OWASP Secure Headers Project](https://owasp.org/www-project-secure-headers/)
- [MDN Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)

---

**Project:** Web Application Vulnerability Assessment  
**Program:** Future Interns – Cyber Security Internship  
**Assessment Date:** December 2026