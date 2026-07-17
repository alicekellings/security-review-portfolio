# PR Description Templates

## Add SECURITY.md

```markdown
## Summary

This PR adds a basic security policy for the project.

## Changes

- Adds responsible vulnerability reporting guidelines
- Documents what information to include in a security report
- Encourages private reporting before public disclosure

## Why

A clear security policy helps users and researchers report vulnerabilities safely and consistently.

## Notes

This is a documentation-only change and does not modify runtime behavior.
```

## Add Dependabot

```markdown
## Summary

This PR adds Dependabot configuration to help keep dependencies and GitHub Actions up to date.

## Changes

- Enables weekly dependency update checks
- Enables weekly GitHub Actions update checks
- Limits open Dependabot PRs to keep maintenance manageable

## Why

Keeping dependencies updated helps maintainers notice security fixes and routine updates earlier.

## Notes

This change does not modify application runtime behavior.
```

## Add CodeQL

```markdown
## Summary

This PR adds a GitHub CodeQL workflow for automated code security analysis.

## Why

CodeQL can help detect common security issues and risky code patterns during pull requests and scheduled scans.

## Notes

- Uses GitHub's official CodeQL action
- Runs on pushes, pull requests, and a weekly schedule
- Does not change application runtime behavior
```
