# TataShops — Application Security & DAST Testing Lab

TataShops is an educational e-commerce web application designed as a controlled environment for **Dynamic Application Security Testing (DAST)**, penetration testing, and vulnerability assessment.

The application intentionally incorporates selected OWASP Top 10 security weaknesses to demonstrate how common web vulnerabilities can be identified, analyzed, and documented using **OWASP ZAP** and manual security testing techniques.

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React 19, Vite, React Router DOM, Custom CSS |
| Backend | Node.js, Express.js, REST APIs |
| Database | SQLite, better-sqlite3 |
| Authentication | JWT, bcrypt |
| Security Testing | OWASP ZAP, Manual Security Auditing |

## Security Vulnerabilities Implemented

The application includes intentionally configured vulnerabilities mapped to four categories of the OWASP Top 10: 2021.

### 1. A01:2021 — Broken Access Control

- **Affected endpoint:** `GET /api/orders/:id`
- Missing resource-ownership validation allows authenticated users to access order receipts belonging to other users.
- Demonstrates an Insecure Direct Object Reference (IDOR) vulnerability.

### 2. A03:2021 — Injection

- **Affected endpoint:** `GET /api/products/search?q=`
- Unsanitized SQL query construction using template literal interpolation.
- Demonstrates SQL injection risk in database search operations.

### 3. A05:2021 — Security Misconfiguration

- Wildcard Cross-Origin Resource Sharing (CORS) configuration.
- Verbose internal error stack traces exposed through API responses.
- Express technology fingerprinting through the `X-Powered-By` response header.

### 4. A06:2021 — Vulnerable and Outdated Components

- Uses an outdated `jsonwebtoken@8.5.1` dependency.
- Includes a dependency with documented security advisories, including CVE-2022-23529 and CVE-2022-23540.
- Demonstrates the risks associated with vulnerable third-party dependencies.

## Getting Started

### Prerequisites

- Node.js and npm
- Git

### 1. Backend Setup

```bash
cd backend
npm install
npm run seed
npm start
```

Backend runs at `http://localhost:5000`.

### 2. Frontend Setup

Open a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend runs at `http://localhost:5173`.

## Development Testing Accounts

The following credentials are intended exclusively for local testing.

| Account | Email | Password |
|---|---|---|
| Customer | user@tatashops.local | UserLab2026! |
| Administrator | admin@tatashops.local | AdminLab2026! |

## Security Assessment

OWASP ZAP scans and manual testing are used to investigate the intentionally introduced vulnerabilities.

Detailed findings, affected endpoints, and assessment evidence are documented in:

**[OWASP ZAP Security Assessment Report](./OWASP_ZAP_Security_Report.md)**

## Project Purpose

TataShops provides a practical environment for understanding web application security, identifying common vulnerabilities, evaluating security configurations, and documenting remediation opportunities.

**Security Notice:** This application intentionally contains vulnerable configurations. It is intended for isolated local security testing and educational use only. Do not expose it to public networks or deploy it as a production application.
