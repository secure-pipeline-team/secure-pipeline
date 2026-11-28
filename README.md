# :shield: Building and Securing a DevSecOps Pipeline for JuiceShop #

## :pushpin: Overview ##

This repository demonstrates the design, implementation, and security improvement of a DevSecOps CI/CD pipeline built around OWASP Juice Shop (an intentionally vulnerable web application). The project simulates a full exploit-and-fix lifecycle, integrating automated security gates, secure coding practices, and secret management into a GitHub Actions workflow.
 
## :technologist: Team

1. IT24102109 Dissanayake D.M.K.H
2. IT24100860 Fernando S.K
3. IT24100368 Thaveesha L.H.K
4. IT24101240 Santhilani W.M.K

## :toolbox: Architecture & Technology Stack

The application is containerized using Docker and Docker Compose. A custom Node.js/Express middleware reverse proxy sits in front of Juice Shop to enforce security controls (SQLi filtering, XSS filtering, IDOR ownership checks, and directory restrictions).

#### Security Tooling Used:

- SAST: Semgrep (Static Application Security Testing)

- SCA: npm audit (Software Composition Analysis)

- Secret Scanning: Gitleaks

- Container Scanning: Trivy

- DAST: OWASP ZAP

- CI/CD: GitHub Actions

## :closed_lock_with_key: Secret Mangement

No credentials are hardcoded in the repository. The pipeline utilizes GitHub Actions Encrypted Secrets (JWT_SECRET and DB_PASSWORD). These are dynamically injected into the pipeline environment and passed securely to the Docker container at runtime, ensuring secrets are never written to image layers or logs.

## :mag: Exploit & Fix

A custom middleware was built to mitigate four critical vulnerabilities identified during STRIDE threat modeling:

- SQL Injection (Authentication Bypass): Intercepts POST requests to /rest/user/login and rejects SQL metacharacters (e.g., ' OR 1=1--).

- Stored/Reflected XSS: Validates review submissions and search queries against XSS payload patterns (<script>, onerror=, etc.).

- User Record IDOR: Decodes the JWT and enforces an ownership check (requested_id === token.data.id) unless the user has an admin role.

- Basket IDOR: Rejects requests where the URL basket ID does not match the bid claim in the user's JWT.

## :traffic_light: CI/CD Security Gates
The pipeline (.github/workflows/devsecops.yml) consists of five jobs that trigger on every push. It is configured to genuinely block the build (using exit 1) if vulnerabilities are detected.

| Security Gate | Tool | Purpose | Result (Initial Run) |
| :--- | :--- | :--- | :--- |
| **Build & Test** | Node.js | Dependency install, testing, Docker build | ✅ Success |
| **SAST** | Semgrep | Scans source code for insecure patterns | ❌ **Blocked** (18 High findings) |
| **SCA** | npm audit | Scans dependencies for known CVEs | ❌ **Blocked** (10 Critical findings) |
| **Secret Scan** | Gitleaks | Scans Git history for hardcoded credentials | ✅ Success (No leaks) |
| **Container Scan** | Trivy | Scans the Docker image for CVEs | ❌ **Blocked** (6 Critical CVEs) |

## :rocket: How to Run Locally

git clone https://github.com/secure-pipeline-team/secure-pipeline
cd secure-pipeline
docker-compose up -d

- Juice Shop: http://localhost:3000
- Middleware Proxy: http://localhost:8080
  
## :globe_with_meridians: References ##

1.	OWASP Foundation, "OWASP Juice Shop," GitHub repository. https://github.com/juice-shop/juice-shop/ 

2.	OWASP Foundation, "OWASP Top 10:2021," OWASP Foundation. https://owasp.org/Top10/ 

3.	Microsoft Corporation, "The STRIDE Threat Model," Microsoft Learn. https://learn.microsoft.com/en-us/previous-versions/commerce-server/ee823878(v=cs.20) 

4.	Docker, Inc., "Docker Documentation." https://docs.docker.com/ 

5.	Semgrep, Inc., "Semgrep Documentation.”. https://semgrep.dev/docs/ 

6.	npm, Inc., "npm audit," npm Docs. https://docs.npmjs.com/cli/v10/commands/npm-audit 

7.	Gitleaks, "Gitleaks: Protect and discover secrets," GitHub repository. https://github.com/gitleaks/gitleaks 

8.	Aqua Security, "Trivy Documentation." https://trivy.dev/docs/

9.	GitHub, "GitHub Actions Documentation." https://docs.github.com/en/actions

10.	GitHub, "About protected branches." https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches

