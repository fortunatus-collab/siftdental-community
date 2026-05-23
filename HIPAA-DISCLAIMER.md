# HIPAA Disclaimer

**SiftDental Community Edition is software, not a compliance program.**

Installing this software does not make your practice HIPAA-compliant. HIPAA
compliance is about people, processes, and your operating environment —
software alone cannot achieve it.

## What this software gives you

- Per-user accounts with role-based access control
- Optional TOTP two-factor authentication (Phase 0.4)
- Append-only audit log of PHI-touching actions
- Configurable session timeouts and password policies
- Data-export tooling so you control your data

## What you are responsible for

If your practice is a HIPAA Covered Entity or Business Associate, you must:

1. **Encryption at rest** — encrypt the underlying disk, backups, and any
   object-storage bucket holding patient files. The application does not do
   this for you.
2. **Encryption in transit** — terminate TLS at your reverse proxy (Caddy,
   Traefik, nginx, or a load balancer). Never expose the app over plain HTTP.
3. **Access controls** — restrict server access to authorized personnel,
   review user roles regularly, deprovision access on employee departure.
4. **Business Associate Agreements (BAAs)** — execute BAAs with your hosting
   provider, backup provider, email provider, and any vendor that may touch
   PHI. AWS, GCP, Azure, and DigitalOcean all offer BAA options on certain
   plans. **The maintainers of this open-source project do NOT sign BAAs.**
5. **Backups and disaster recovery** — schedule encrypted backups, test
   restoration, document your DR plan.
6. **Audit-log review** — periodically review the `audit_log` table for
   suspicious access.
7. **Workforce training** — train your staff on HIPAA, on this software, and
   on incident response.
8. **Breach notification** — have a written incident-response plan and meet
   the 60-day breach notification requirement.
9. **Risk assessments** — conduct regular HIPAA Security Rule risk
   assessments.
10. **Physical security** — control physical access to the server.

This list is not exhaustive. Consult a HIPAA compliance professional.

## If you don't want to operate all of the above

Use the commercial SiftDental SaaS at https://siftdental.com — it ships with
a BAA, managed backups, attested infrastructure, encryption at rest,
24/7 monitoring, and a dedicated security team.

## No warranty

SiftDental Community Edition is provided under the Apache License 2.0 with no
warranty of any kind, including no warranty of HIPAA compliance, fitness for
medical use, or freedom from defects. See [LICENSE](LICENSE) for the full
terms.

## Reporting security issues

Please do NOT file public GitHub issues for security vulnerabilities. Email
security@siftdental.com with details. See [SECURITY.md](SECURITY.md).
