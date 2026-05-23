# SiftDental Community Edition — Roadmap

Phases are sequential. Each phase has a fixed scope and ships when it works
end-to-end with tests and docs — not before. Timelines are rough estimates,
not commitments.

## Phase 0.1 — Internal alpha (4–6 weeks)

**Goal**: a single dentist can sign in, add patients, and schedule appointments.

- Repository scaffold (backend + frontend skeletons)
- Auth: email/password, JWT, password reset via SMTP
- Users + roles (admin / dentist / hygienist / assistant / front-desk)
- Patients module (demographics, contacts, medical history flags, allergies)
- Operatories
- Scheduling: calendar view, conflict detection, appointment statuses
- Tooth chart UI shell with read/write for "missing" and "decay" only
- `siftdental init-db` CLI (Alembic + seed admin user)
- `docker compose up` works on a fresh clone
- README, getting-started, basic CI (lint + tests)

**Definition of done**: a developer can clone the repo, run `docker compose up`,
log in, and book an appointment within 5 minutes.

## Phase 0.2 — Public beta (4 weeks)

**Goal**: clinical workflow is usable for a real dentist.

- Perio exam (full per-tooth measurement grid)
- Treatment plans (phases, items, status)
- Procedure logging with CDT code library
- CDT code import script (CSV → `cdt_code` table)
- Linkage: chart finding → treatment-plan item → appointment procedure
- Patient ledger basics (charges/payments/adjustments)
- Audit log: all PHI-touching mutations
- Clinical-image upload (local filesystem)
- 70% backend test coverage

**Definition of done**: a hygienist can perform and record a full prophy
visit (perio exam, charting, procedures, billing) end to end.

## Phase 0.3 — Billing complete (3 weeks)

**Goal**: a front desk can close a day, send claims, send statements.

- Payments: cash / check / card-on-file (manual entry, no integration)
- Adjustments and write-offs
- AR aging report (0-30 / 31-60 / 61-90 / 90+)
- Patient statement PDF
- Claim drafting: ADA 2024 form PDF generation
- Insurance carrier/plan/coverage tables
- Per-procedure insurance estimation (coverage tables only — no real-time
  eligibility)

**Definition of done**: a real practice could plausibly use this for billing
if they were willing to mail/fax claims.

## Phase 0.4 — Operational polish (3 weeks)

**Goal**: ready for non-dev operators.

- Reports: production by provider, schedule utilization, recall due, AR
  aging, procedure mix
- Recall management (set intervals, generate due lists)
- S3-compatible object storage (MinIO / R2 / AWS S3)
- TOTP 2FA (RFC 6238)
- Theming and per-practice branding
- Backup and restore CLI (`siftdental backup` / `siftdental restore`)
- Backup-and-restore documentation
- Caddy + Traefik example reverse-proxy configs

**Definition of done**: an ops person who has never seen this project can
deploy it to production, restore from backup, and rotate credentials using
only the docs.

## Phase 1.0 — Stable release (2 weeks)

**Goal**: tagged release with semver guarantees.

- Schema freeze (subsequent changes go through migrations only)
- Kubernetes example manifests
- API stability annotations (OpenAPI tags marking stable vs experimental)
- Upgrade documentation (0.x → 1.0 migration path)
- Performance baseline (10k patients, 1k appointments/month, response-time
  targets)
- Security pass: dependency audit, OWASP Top 10 checklist
- License audit of all bundled fonts, icons, libraries
- Announce on r/Dentistry, Hacker News, dental Twitter

**Definition of done**: a community-maintained practice has used this in
production for 30 days without data loss.

---

## Phase 2.0 — Optional Ollama integration (6–8 weeks)

**Goal**: local, open-weight AI for clinical-note generation, treatment-plan
rationale, and patient summaries — running entirely on the operator's
hardware with no third-party API calls.

### Why Ollama

- Self-hostable, single binary, well-maintained
- Model library covers Llama, Qwen, Phi, Mistral, Gemma, DeepSeek, and
  medical-tuned models (Meditron, BioMistral) without proprietary APIs
- HTTP API is dead simple — fits naturally into our docker-compose stack
- GPU and CPU inference both supported
- No outgoing network calls during inference once the model is pulled

### Hard requirements

1. **AI is OPT-IN.** Defaults to disabled. Operator must add `--profile ai`
   to `docker compose up` and set `AI_ENABLED=true` in `.env`.
2. **No PHI leaves the host.** Ollama runs in a sibling container, talks
   only to the backend over the Docker bridge network, never the public
   internet (after model download).
3. **Model downloads are explicit.** The operator runs
   `docker compose exec ollama ollama pull <model>` deliberately. We do not
   auto-pull models on startup.
4. **All AI outputs are clearly labeled "AI-generated"** in the UI and
   require human review before being saved as part of the medical record.
5. **AI features degrade gracefully.** If `AI_ENABLED=false` or the Ollama
   container is unreachable, the rest of the app works unchanged.
6. **Audit log captures every AI call** — prompt summary (no PHI in the log
   message), model name, latency, and which user invoked it.

### docker-compose addition

```yaml
# Profiles let users opt in: `docker compose --profile ai up`
services:
  ollama:
    image: ollama/ollama:latest
    profiles: ["ai"]
    volumes:
      - ollama_models:/root/.ollama
    ports:
      - "127.0.0.1:11434:11434"   # bound to loopback only
    # GPU users uncomment:
    # deploy:
    #   resources:
    #     reservations:
    #       devices:
    #         - capabilities: [gpu]
    networks:
      - internal
```

### Hardware floor

- **Minimum viable**: 16 GB RAM, no GPU, CPU-only inference with a 3–4B
  parameter model (`phi3:mini`, `qwen2.5:3b`). Latency: 10–30s per request.
- **Recommended**: 32 GB RAM and an 8 GB+ VRAM GPU (RTX 3060 12GB,
  RTX 4060 Ti 16GB, M-series Mac), running a 7–8B parameter model
  (`llama3.1:8b`, `qwen2.5:7b`). Latency: 1–3s per request.
- **Comfortable**: 64 GB RAM, 16 GB+ VRAM, 13–14B model. Latency: sub-second.

We document the floor clearly so operators don't deploy AI on hardware that
can't handle it.

### Feature wedges (build in this order)

#### 2.0.1 — Clinical-note drafting (smallest useful wedge)

Given the day's logged procedures, chart events, and perio measurements for
one patient, generate a draft clinical note (SOAP format) for the dentist
to review and edit.

- Backend: `POST /api/ai/clinical-note` accepts `appointment_id`, returns
  draft note
- Frontend: "Draft note" button on the appointment detail page
- Prompt template lives in `backend/app/ai/prompts/clinical_note.md` —
  hackable, version-controlled
- Output is **never** saved automatically. Dentist must click "Save as note"
  after review.
- Streaming via Server-Sent Events so the dentist sees tokens as they
  generate

#### 2.0.2 — Treatment-plan rationale

Given a set of charted findings, suggest plan items with reasoning.

- Backend: `POST /api/ai/treatment-plan-suggest` accepts list of chart
  events, returns suggested CDT codes + brief rationale per item
- Frontend: "Suggest plan items" button in the treatment-plan editor
- Each suggestion has an "Accept / Reject / Edit" action — never
  auto-applied
- We ship a prompt that prefers conservative, evidence-based suggestions
  and explicitly disclaims that the model is not a clinician

#### 2.0.3 — Patient summary card

At appointment check-in, surface a TL;DR of the patient's medical history,
allergies, recent visits, and outstanding treatment plan.

- Backend: `POST /api/ai/patient-summary` accepts `patient_id`
- Frontend: small card on the appointment detail and check-in views
- Cached for 24 hours (`patient_id` + record-version key) so the dentist
  doesn't pay inference latency on every page load

#### 2.0.4 — Document Q&A (optional, may slip to 2.1)

Uploaded medical records (PDF, image OCR) → ask questions like "Has this
patient ever taken bisphosphonates?" with a citation back to the source.

- Requires embedding model + vector store (`pgvector` extension on the
  existing Postgres — no new infra)
- Heavier lift. Decide at end of 2.0.3 whether to ship in 2.0 or push to 2.1.

### Backend AI module shape

```
backend/app/ai/
├── __init__.py
├── client.py          # thin httpx wrapper around Ollama's /api/generate
├── config.py          # AI_ENABLED, OLLAMA_HOST, AI_MODEL_DEFAULT
├── prompts/           # markdown prompt templates, version-controlled
│   ├── clinical_note.md
│   ├── treatment_plan.md
│   └── patient_summary.md
├── routes/
│   ├── clinical_note.py
│   ├── treatment_plan.py
│   └── patient_summary.py
├── safety.py          # output guardrails (length caps, PII redaction in logs)
└── tests/
```

The client is one file. If `AI_ENABLED=false`, the routes return 503 with a
clear message — they don't crash the rest of the app.

### Out of scope for Phase 2.0

- Diagnostic AI ("does this x-ray show decay?") — requires regulated
  medical-device pathway. **Strictly out of scope.**
- Voice-driven charting — separate research project, may become 3.0.
- Multi-agent / MCP integration — that's commercial territory.
- Auto-coding of procedures — too risky for safety; we suggest, dentist
  decides.
- Model fine-tuning. We use stock models and prompt engineering only.

### Risks and mitigations

| Risk | Mitigation |
|---|---|
| Hallucinated medical content saved as the record of truth | Outputs labeled, no auto-save, dentist signs off |
| Slow inference frustrates users | Hardware floor documented; streaming UX; cache patient summaries |
| Model bias affects vulnerable patient groups | Document this prominently; recommend regular blind review of AI suggestions |
| Operators run AI on tiny hardware and blame the project | Compose profile only enables AI when explicitly requested; startup check warns if model is too large for available RAM |
| Regulatory drift (FDA software-as-medical-device) | We design as a *drafting assistant*, never a *diagnostic tool*; legal review before 2.0 release |

### Definition of done for 2.0

- A dentist with a 16 GB RAM machine can opt in, pull `phi3:mini`, generate
  a clinical note draft, edit it, and save it — all in under 60 seconds end
  to end.
- All four hard requirements above are demonstrably enforced in CI.
- HIPAA disclaimer updated with AI-specific operator responsibilities.
- Documentation includes prompt-tuning guide for practices that want to
  customize tone/format.

---

## Beyond 2.0 (speculative)

- **2.1**: Document Q&A with `pgvector` (if not in 2.0), local TTS for
  hands-free chart narration.
- **2.2**: Optional Whisper-based voice-to-text in operatory (still local,
  still opt-in).
- **3.0**: Plugin/extension system (only if real demand exists by then).
- **3.x**: i18n.

Speculative phases are placeholders — they may be reordered, dropped, or
replaced based on what the community actually wants.
