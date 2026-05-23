# Security Policy

## Reporting a vulnerability

**Do not open a public GitHub issue.** Email `security@siftdental.com` with:

- A clear description of the vulnerability
- Steps to reproduce
- Affected version (commit SHA or release tag)
- Any proof-of-concept code or screenshots

We'll acknowledge within 3 business days, work on a fix, and credit you in
the release notes if you'd like.

## Supported versions

Until we tag 1.0, only `main` is supported. After 1.0, we'll support the
current minor release and the previous one.

## Operator security responsibilities

If you self-host this software, you are responsible for:

- Keeping the host OS, Docker, and dependencies patched
- TLS termination (do not run plain HTTP in production)
- Disk encryption for the database volume and file storage
- Strong, unique admin passwords and rotated secrets
- Reviewing the `audit_log` table for suspicious activity
- Backups, restore drills, and disaster recovery
- Restricting network access to the database (do not expose Postgres publicly)

See [HIPAA-DISCLAIMER.md](HIPAA-DISCLAIMER.md) for healthcare-specific
operational responsibilities.

## Cryptography

- Passwords: bcrypt with cost factor 12
- Session tokens: HS256 JWT, 24-hour expiry
- 2FA (Phase 0.4): TOTP, RFC 6238, 30-second window
- At-rest encryption: NOT performed by the application — operator must encrypt
  the underlying volume

## Dependency policy

We pin direct dependencies and run automated vulnerability scans on every
PR. Transitive vulnerabilities are tracked but only patched when an exploit
path through our usage is confirmed.
