# SiftDental Community Edition

A self-hostable, open-source dental practice management system for solo dentists
and small practices. Patient records, scheduling, clinical charting, billing,
and claim drafting — running on your own server with `docker compose up`.

> **Status: pre-alpha (design phase).** The repository currently contains the
> design and roadmap. Code lands during Phase 0.1 — see [docs/ROADMAP.md](docs/ROADMAP.md).

## What's included

- Patient records (demographics, medical history, allergies, insurance, photos)
- Scheduling (multi-provider, multi-operatory, status workflow)
- Tooth chart + perio exam (FDI / Universal, per-surface conditions, history)
- Treatment plans and procedure logging (CDT codes)
- Patient ledger and AR aging
- Insurance claim **drafting** (PDF generation — submission is out of scope)
- Recall management
- Clinical image attachments (local filesystem or S3-compatible)
- Reports, users + roles, audit log, 2FA, data export

## What's intentionally NOT included

These belong to the commercial SaaS at [siftdental.com](https://siftdental.com):

- AI voice assistant and clinical chat
- Real-time insurance eligibility / e-claim submission via clearinghouses
- Multi-tenant hosting, custom domains, multi-location
- Patient online-booking portal
- Managed backups and HIPAA-attested hosting
- SMS reminders (Twilio integration)

See [docs/DESIGN.md](docs/DESIGN.md) for the full scope rationale.

## Quick start (target experience — not yet functional)

```bash
git clone https://github.com/fortunatus-collab/siftdental-community.git
cd siftdental-community
cp .env.example .env             # edit secrets
docker compose up -d
docker compose exec backend python -m app.cli init-db
open http://localhost:3000
```

Default admin login is printed by `init-db` and must be rotated on first use.

## Roadmap

| Phase | Scope | Status |
|---|---|---|
| 0.1 | Patients, scheduling, basic chart, users, compose-up | planned |
| 0.2 | Perio, treatment plans, procedure logging, ledger, audit log | planned |
| 0.3 | Claim PDF, payments, AR aging, statements | planned |
| 0.4 | Reports, recall, S3 storage, 2FA, theming, backup docs | planned |
| 1.0 | Backup/restore CLI, k8s example, semver freeze | planned |
| 2.0 | **Optional Ollama integration** — local open-weight AI for clinical notes, treatment-plan rationale, patient summaries | planned |

Full breakdown in [docs/ROADMAP.md](docs/ROADMAP.md).

## Important: this software does not make you HIPAA-compliant

Running this code on a server does NOT make your practice HIPAA-compliant.
Compliance is about people, processes, and infrastructure — encryption, access
controls, BAAs with hosting providers, breach notification, audit-log review,
training. The software gives you the tools; you must operate them correctly.

If you want a HIPAA-attested deployment that's covered by a BAA, use the
commercial offering at [siftdental.com](https://siftdental.com).

Read [HIPAA-DISCLAIMER.md](HIPAA-DISCLAIMER.md) before deploying to production.

## License

[Apache-2.0](LICENSE) — use it commercially, modify it, fork it. You must
preserve the license and notices in distributions of the code.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Issues and PRs welcome once Phase 0.1
ships. Until then, design discussion in GitHub Discussions is the best place.

## Relationship to the commercial product

SiftDental Community Edition shares the data model and many components with
the commercial SiftDental SaaS, by design — so practices that outgrow the
community edition can migrate cleanly. The community edition is single-tenant
and ships without the proprietary AI, clearinghouse integrations, and managed
infrastructure that make up the commercial product.
