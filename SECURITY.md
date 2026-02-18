# Security Policy

## Supported Versions

Security updates are provided for the latest version of this project on the `main` branch.

| Version        | Supported |
| -------------- | --------- |
| Latest         | Yes       |
| Older versions | No        |

---

## Reporting a Vulnerability

The security of this real-time collaboration platform is taken seriously.

If you discover a potential vulnerability, **please do not open a public issue**.

Instead, report the issue using **GitHub Private Security Advisories**:

Repository → Security → Advisories → “Report a vulnerability”

Please include the following details in your report:

* A clear description of the vulnerability
* Steps to reproduce or proof-of-concept
* Expected vs. actual behavior
* Impact and potential risk
* Any suggested mitigation (optional)

Reports will be acknowledged as soon as possible and investigated in a timely manner.

---

## Scope

Security testing is welcome in the following areas:

### Authentication and Authorization

* Account takeover
* Broken access control
* Privilege escalation
* Session management flaws
* Token or JWT misuse

### Real-Time Communication Layer

* WebSocket or Socket communication vulnerabilities
* Unauthorized room or session access
* Message spoofing or tampering
* Cross-session data exposure

### Input Validation and Data Handling

* Cross-site scripting (XSS)
* Injection vulnerabilities (SQL, NoSQL, command)
* Unsafe file uploads
* Unsafe deserialization

### Secrets and Configuration

* Hardcoded credentials or API keys
* Misconfigured environment variables
* Sensitive information exposure
* Vulnerable dependencies

### Abuse Prevention

* Rate limiting bypass
* Account enumeration
* Automated abuse vectors

---

## Out of Scope

The following are generally not considered security vulnerabilities:

* Missing security headers without a demonstrated exploit
* Self-XSS requiring user console interaction
* Clickjacking on non-sensitive pages
* Issues in third-party dependencies without a proof-of-concept
* Reports without a reproducible impact

---

## Responsible Disclosure

Researchers are expected to:

* Avoid accessing or modifying other users’ data
* Avoid destructive testing or denial-of-service attacks
* Keep findings confidential until a fix is released

---
