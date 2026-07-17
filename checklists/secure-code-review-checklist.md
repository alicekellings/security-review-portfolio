# Secure Code Review Checklist

## General

- [ ] Review scope confirmed
- [ ] Technology stack identified
- [ ] Security-sensitive files identified
- [ ] Authentication and authorization entry points mapped

## Secrets

- [ ] No hardcoded API keys
- [ ] No committed private keys
- [ ] No production credentials
- [ ] Secret rotation recommended if exposure is found

## Input Handling

- [ ] User-controlled input identified
- [ ] Server-side validation present
- [ ] Output encoding considered
- [ ] File upload handling reviewed if present

## Authentication

- [ ] Password handling reviewed
- [ ] Token handling reviewed
- [ ] Session expiration considered
- [ ] Password reset and account recovery reviewed

## Authorization

- [ ] Sensitive routes require authorization
- [ ] Object ownership checks exist
- [ ] Admin-only functions are protected
- [ ] Authorization checks are tested

## Data Protection

- [ ] Sensitive data minimized
- [ ] Sensitive logs avoided
- [ ] Error messages do not leak internals
- [ ] Transport security assumptions documented

## Dependencies

- [ ] Dependency files reviewed
- [ ] Known vulnerabilities checked
- [ ] Unused dependencies considered
- [ ] Update workflow exists

## CI/CD

- [ ] Workflow permissions are minimal
- [ ] Third-party actions are reviewed
- [ ] Secrets are not exposed in logs
- [ ] Security checks run on pull requests where appropriate

## Documentation

- [ ] SECURITY.md exists
- [ ] Secure deployment notes exist
- [ ] Environment variables documented
- [ ] Responsible disclosure process documented
