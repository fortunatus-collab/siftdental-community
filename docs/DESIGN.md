# SiftDental Community Edition — Design

This document captures the design decisions that shape the project. If you
disagree with one, open a GitHub Discussion before sending a PR that
contradicts it.

## 1. Positioning

**Target user**: solo dentists and very small practices (1–5 chairs) who
self-host on a single server and want full data ownership. Indie dentists,
dental schools, low-resource clinics, and developers contributing to dental
tooling.

**Promise**: a clean, well-modeled core practice-management system that any
competent ops person can stand up with one `docker compose up`. Patient
records, charting, scheduling, billing, claims drafting — all the day-to-day
workflow, no AI in v1, no multi-tenancy, no clearinghouse fees.

**Not the promise**: not a turnkey HIPAA-compliant deployment, not an EDI
claims clearinghouse. Those stay commercial.

## 2. Scope — what's IN

| Module | What it does |
|---|---|
| **Patients** | Demographics, medical history, allergies, medications, contacts, insurance info, photos, documents |
| **Scheduling** | Multi-provider calendar, operatories, appointment statuses, conflict detection, recurring blocks |
| **Tooth chart** | FDI + Universal numbering, per-surface conditions (decay, restoration, missing, implant, etc.), history view, pathology → treatment-plan staging |
| **Perio exam** | Pocket depths, recession, bleeding, mobility, furcation; per-tooth grid; exam comparison |
| **Treatment plans** | Multi-phase plans linked to chart findings; proposed → accepted → in-progress → completed; per-item provider notes |
| **Procedure logging** | Log CDT codes against appointments and teeth; auto-update chart and patient balance |
| **CDT code library** | User imports their own CDT codes — see [Decision 1](#decision-1-cdt-codes) |
| **Billing** | Patient ledger (charges, payments, adjustments, write-offs), AR aging, simple statement PDF |
| **Insurance** | Carrier/plan/employer records, coverage tables, claim **drafting** (ADA 2024 form PDF) — submission is out of scope |
| **Recall** | Recall types (6-month cleaning, annual exam), due-date computation, due-list view |
| **Clinical images** | Attach images to teeth, surfaces, or appointments. Local disk by default; S3-compatible via config |
| **Reports** | Daily production by provider, schedule utilization, recall due, AR aging, procedure mix |
| **Users & roles** | Admin / dentist / hygienist / assistant / front-desk; module-level RBAC |
| **Audit log** | Append-only `audit_log` for PHI-touching actions; CSV export |
| **Auth** | Email + password + JWT (HS256, 24-hour expiry); TOTP 2FA optional in 0.4 |
| **Data export** | Per-patient JSON + file zip; full `pg_dump` documented |

## 3. Scope — what's OUT

These belong to the commercial SaaS:

- AI voice assistant for charting
- AI clinical chat (cloud-LLM-based; community gets Ollama instead in 2.0)
- MCP server / agent integration
- Multi-tenant hosting — community is single-practice, one database
- Real-time eligibility & e-claim submission via clearinghouses
- Patient online-booking portal
- SMS reminders (Twilio integration)
- Custom domains, multi-location, inter-location referrals
- Managed hosting, automated backups, SOC2/HIPAA-attested infrastructure
- Vendor migration tools (Dentrix / Eaglesoft / Open Dental importers)

## 4. Tech stack

| Layer | Choice | Rationale |
|---|---|---|
| Backend | **FastAPI** (Python 3.12) | Reuses code from the commercial portal-api |
| Frontend | **Next.js 14** (App Router, TypeScript) | Reuses components from the commercial portal |
| DB | **PostgreSQL 16** | One instance, Alembic migrations |
| Object storage | **Local filesystem** default, **S3-compatible** optional | No forced cloud |
| Auth | Email/password + JWT (HS256), bcrypt | No Supabase dep |
| Email | SMTP (any provider) | No SendGrid hard-dep |
| Deploy | **docker-compose.yml** primary; k8s example provided | One-command happy path |
| Migrations | Alembic | Built-in `siftdental init-db` CLI |

**Explicitly NOT in stack**: Cloud Run, Cloud SQL, Cloud Build, Secret
Manager, Terraform, Supabase auth, Anthropic/OpenAI SDKs, Stripe, SendGrid,
Twilio.

## 5. Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│  docker-compose stack (single host)                              │
│                                                                  │
│  ┌──────────────┐   ┌──────────────┐   ┌────────────────────┐    │
│  │  frontend    │──▶│   backend    │──▶│  postgres          │    │
│  │  Next.js     │   │  FastAPI     │   │  patients, appts,  │    │
│  │  :3000       │   │  :8000       │   │  chart, billing... │    │
│  └──────────────┘   └──────┬───────┘   └────────────────────┘    │
│         ▲                  │                                     │
│         │                  ▼                                     │
│         │           ┌──────────────┐                             │
│         │           │  storage     │  local fs or MinIO          │
│         │           │  /data/files │  (clinical images, docs)    │
│         │           └──────────────┘                             │
│         │                                                        │
│  ┌──────┴───────┐                                                │
│  │  reverse     │  optional Caddy/Traefik for TLS + single port  │
│  │  proxy       │                                                │
│  └──────────────┘                                                │
│                                                                  │
│  ┌──────────────┐                                                │
│  │  ollama      │  optional, Phase 2.0 (compose profile: ai)     │
│  │  :11434      │  open-weight model, never leaves host          │
│  └──────────────┘                                                │
└──────────────────────────────────────────────────────────────────┘
```

One process per container. Postgres holds all application state including
the audit log. Files on disk so a single `pg_dump` + `tar /data/files` is a
complete backup.

## 6. Data model (high level)

```
practice              singleton: name, address, tax_id, npi, timezone
user                  email, password_hash, role, totp_secret
patient               demographics, status, primary/secondary insurance refs
patient_contact       phone/email/address rows
patient_insurance     carrier_id, plan_id, member_id, group_id, effective_date
carrier / plan        insurance reference data
provider              subset of user with license, npi, specialty
operatory             chair/room
appointment           patient, provider, operatory, start, end, status, notes
appointment_procedure CDT code, tooth, surface, fee, provider, status
tooth_chart_event     patient, tooth, surface, condition, date, source_appt
perio_exam            per-visit exam header
perio_measurement     per-tooth, per-site measurements
treatment_plan        header + status
treatment_plan_item   linked to chart events, CDT code, fee, phase
ledger_entry          patient, charge|payment|adjustment, amount, claim_id
claim                 patient, carrier, status, items, pdf_path
recall                patient, type, last_done, next_due
clinical_image        patient, appointment, tooth, file_path, mime, taken_at
document              patient, title, file_path, kind
audit_log             actor, action, entity_type, entity_id, before, after, ts
```

The boundary between `tooth_chart_event` and `appointment_procedure` is the
trickiest part — that's where chart-vs-ledger reconciliation lives.
See [docs/schema.md](schema.md) for the full data dictionary (TBD).

## Decisions

### Decision 1: CDT codes

The ADA owns the CDT code descriptors (the human-readable text) as a
licensed work. We **do not ship CDT descriptors** with this project. Users
must import their own CDT data — either by purchasing a license from the ADA
or using community-maintained mappings.

The schema treats CDT codes as user-imported reference data:

```sql
cdt_code(
  code text primary key,    -- e.g. "D2391"
  category text,            -- user-supplied
  short_description text,   -- user-supplied
  long_description text,    -- user-supplied
  default_fee numeric,
  active boolean
)
```

We ship `seed/cdt_codes_template.csv` with the column structure pre-filled
and `D0000` placeholder rows. We also ship `scripts/import_cdt.py` that
reads a CSV the user supplies.

This sidesteps the ADA licensing question and lets the project be Apache-2.0
without entanglements.

### Decision 2: Single-tenant by design

No "tenant_id" columns, no schema-per-practice, no shared infrastructure.
One practice per deployment. If someone wants to host multiple practices,
they run multiple containers. This keeps the code dramatically simpler and
matches the target user.

### Decision 3: Apache-2.0

See [LICENSE](../LICENSE). Apache-2.0 because:
- Lets dentists run it in their clinics without copyleft concerns
- Lets vendors integrate snippets — broader adoption
- Patent grant clause matters in healthcare
- Doesn't restrict our commercial SaaS (we're the original author)

We considered AGPLv3 for stronger anti-cloud-fork protection but the moat is
the AI features and managed infrastructure, not the PMS code.

### Decision 4: Claim drafting only

The community edition generates **claim PDFs** (ADA 2024 form) but does
**not** submit them to clearinghouses. EDI submission requires paid
clearinghouse relationships (Change Healthcare / Optum, Trizetto, DentalXChange),
ongoing X12 837D conformance work, and tight integration with eligibility
APIs. That's commercial territory.

### Decision 5: No SaaS dependencies in core

Optional adapters for SMTP, S3-compatible storage are fine. No hard
dependency on a specific cloud, a specific email service, or a specific
payment processor. Users with no internet connectivity should be able to run
the core PMS.

### Decision 6: Local-only AI in Phase 2.0

When AI lands (Phase 2.0), it runs via **Ollama** in a sibling container.
All inference happens on the operator's hardware. No third-party API keys,
no PHI leaves the host. See [docs/ROADMAP.md#phase-20--optional-ollama-integration](ROADMAP.md#phase-20--optional-ollama-integration)
for the detailed plan.

## Open questions

- **Multi-language UI**: English-only at 1.0. Should the 2.0+ plan include
  i18n scaffolding earlier?
- **Patient portal**: a separate sister project (`siftdental-patient-portal-community`)
  or a flag inside this one?
- **Plugin system**: deferred indefinitely. Discuss in Discussions if you
  have a strong use case.
- **GraphQL vs REST**: REST + OpenAPI. Will revisit only if a real integration
  partner needs GraphQL.
