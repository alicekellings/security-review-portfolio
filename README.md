# Security Review Portfolio

This repository contains sample security review reports, checklists, and templates for web applications, APIs, and open-source projects.

The materials here demonstrate my approach to practical, developer-friendly security reviews, including dependency risks, exposed secrets, authentication and authorization issues, API security, OWASP Top 10 risks, GitHub repository security hygiene, and remediation guidance.

No real client data, private customer information, or undisclosed vulnerabilities are included.

## What This Repository Includes

```text
sample-reports/
  sample-web-api-security-review.md
  sample-secure-code-review.md

templates/
  security-review-report-template.md
  responsible-disclosure-template.md
  pr-description-template.md

checklists/
  web-api-security-checklist.md
  secure-code-review-checklist.md

github-security/
  SECURITY.md-template.md
  dependabot.yml
  codeql.yml
```

## Review Focus Areas

- Dependency vulnerability review
- Exposed secrets and API keys
- Authentication and authorization weaknesses
- Insecure API endpoints
- Input validation issues
- OWASP Top 10 and OWASP API Security Top 10 risks
- Security headers and configuration issues
- GitHub Actions and repository security hygiene
- Practical remediation guidance

## Service Style

My reviews are designed for startups, developers, agencies, and open-source maintainers who need a fast and practical security baseline review.

Each review aims to provide:

- Verified findings where applicable
- Clear severity ratings
- Evidence or reproduction notes
- Developer-friendly remediation suggestions
- Optional follow-up retest or small fix PRs

## Responsible Use

All materials in this repository are intended for authorized security reviews, defensive security work, open-source maintenance, and educational use.

Do not use these materials for unauthorized testing, destructive actions, denial-of-service testing, credential attacks, or public disclosure of unresolved vulnerabilities.
