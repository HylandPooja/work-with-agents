# Security Scanner Agent

A custom GitHub Copilot Chat agent that performs comprehensive security vulnerability scanning on any codebase directly within VS Code.

## What It Does

- Scans source code for vulnerabilities (injection, XSS, SSRF, broken auth, etc.)
- Detects **hardcoded secrets** (API keys, passwords, AWS credentials, private keys)
- Audits **dependencies** for known CVEs and outdated packages
- Identifies **insecure configurations** (debug mode, weak CORS, missing security headers)
- Generates a **structured Excel report** (`security-scan-report.xlsx`) with findings, severity ratings, and remediation steps
- Supports **any language/framework** — Node.js, .NET, Angular, Python, Java, and more

## Setup

Copy the `.github/` folder into the root of any project:

```
your-project/
  .github/
    agents/
      security-scanner.agent.md
    prompts/
      scan-my-changes.prompt.md
      scan-all-changes.prompt.md
```

### Requirements

- VS Code with GitHub Copilot Chat extension
- Active Copilot subscription (Individual, Business, or Enterprise)

No other installation or configuration needed.

## Usage

| Command | Description |
|---------|-------------|
| `@security-scanner Scan this codebase` | Invoke the agent directly with any instruction |
| `/scan-all-changes` | Full scan of the entire codebase |
| `/scan-my-changes` | Scan only staged/modified files (pre-commit check) |

## Output

### 1. Chat Summary

A structured report displayed in Copilot Chat:

```
## Security Scan Report

### Summary
- Critical: X
- High: X
- Medium: X
- Low: X
- Informational: X

### Findings
#### [SEVERITY] Title
- Category, File, Description, Impact, Recommendation, Reference
```

### 2. Excel Report

An auto-generated `security-scan-report.xlsx` in the workspace root with three sheets:

| Sheet | Contents |
|-------|----------|
| **Summary** | Severity counts with color-coded cells |
| **Findings** | Full detail for every vulnerability (filterable) |
| **Recommendations** | Prioritized remediation actions with status tracking |

The agent automatically installs `exceljs` if needed (using `--no-save`), generates the report, and cleans up after itself.

## Vulnerability Categories

### OWASP Top 10
- Injection (SQL, NoSQL, OS command, XSS)
- Broken Authentication
- Sensitive Data Exposure
- XML External Entities (XXE)
- Broken Access Control
- Security Misconfiguration
- Cross-Site Scripting (XSS)
- Insecure Deserialization
- Vulnerable Components
- Insufficient Logging & Monitoring
- Server-Side Request Forgery (SSRF)

### Secrets & Credentials
- Hardcoded API keys, tokens, passwords
- Private keys or certificates in repo
- Connection strings with embedded credentials
- `.env` files with secrets that shouldn't be committed
- Cloud provider credentials (AWS, Azure, GCP)

### Dependency Vulnerabilities
- Outdated packages with known CVEs
- Unpinned dependency versions
- Untrusted dependency sources

### Insecure Configurations
- Debug mode in production
- CORS wildcard usage
- Missing security headers
- Disabled SSL/TLS verification
- Insecure cookie settings

## Severity Classification

| Severity | Criteria |
|----------|----------|
| Critical | Exploitable RCE, auth bypass, leaked production secrets |
| High | SQL injection, XSS, SSRF, hardcoded credentials |
| Medium | Missing security headers, weak crypto, overly permissive CORS |
| Low | Information disclosure, verbose errors, minor misconfigurations |
| Informational | Best practice recommendations, defense-in-depth suggestions |

## Constraints

- **Read-only** — the agent never modifies your source code
- **Redacts secrets** — only shows first 4 characters of found credentials
- **Evidence-based** — only reports confirmed or high-confidence findings
- **Non-destructive** — cleans up any temporary files it creates

## File Structure

```
.github/
  agents/
    security-scanner.agent.md    # Agent definition (persona + rules)
  prompts/
    scan-my-changes.prompt.md    # Scans only git-changed files
    scan-all-changes.prompt.md   # Scans entire codebase
README.md                        # This file
```
