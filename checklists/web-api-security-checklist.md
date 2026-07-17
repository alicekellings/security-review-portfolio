# Web/API Security Checklist

## Authorization and Scope

- [ ] Client or maintainer authorization confirmed
- [ ] In-scope assets documented
- [ ] Out-of-scope assets documented
- [ ] Destructive testing avoided

## Authentication

- [ ] Login flow reviewed
- [ ] Session handling reviewed
- [ ] Password reset flow reviewed
- [ ] MFA behavior reviewed where applicable
- [ ] Test accounts used instead of real user accounts

## Authorization

- [ ] Object-level authorization checks reviewed
- [ ] Role-based access controls reviewed
- [ ] Admin routes reviewed
- [ ] Horizontal privilege escalation considered
- [ ] Vertical privilege escalation considered

## API Security

- [ ] Input validation reviewed
- [ ] Error handling reviewed
- [ ] Rate limiting reviewed where applicable
- [ ] Sensitive data exposure checked
- [ ] CORS configuration reviewed
- [ ] Authentication required for sensitive endpoints

## Dependencies

- [ ] Dependency manifests reviewed
- [ ] Lockfiles reviewed where applicable
- [ ] Known vulnerable packages checked
- [ ] Dependency update process reviewed

## Secrets and Configuration

- [ ] No real secrets committed
- [ ] `.env.example` uses placeholder values
- [ ] Sensitive config loaded from environment variables
- [ ] Debug mode disabled in production guidance

## Browser and Web Headers

- [ ] Content-Security-Policy considered
- [ ] X-Content-Type-Options configured
- [ ] Referrer-Policy configured
- [ ] Permissions-Policy considered
- [ ] Secure cookie attributes reviewed

## Repository Hygiene

- [ ] SECURITY.md exists
- [ ] Dependabot or equivalent exists
- [ ] CodeQL or equivalent exists
- [ ] GitHub Actions permissions reviewed
- [ ] Contribution and disclosure process documented
