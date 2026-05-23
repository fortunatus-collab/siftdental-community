# backend/

FastAPI backend for SiftDental Community Edition.

**Status:** scaffold only. Implementation lands in Phase 0.1.

## Planned layout

```
backend/
├── app/
│   ├── main.py            # FastAPI app + router includes
│   ├── config.py          # Settings via pydantic-settings
│   ├── db.py              # SQLAlchemy async engine + session
│   ├── auth/              # JWT, password hashing, current-user dep
│   ├── patients/          # routes, models, service
│   ├── appointments/
│   ├── chart/
│   ├── perio/
│   ├── treatment_plans/
│   ├── procedures/
│   ├── billing/
│   ├── claims/
│   ├── recall/
│   ├── images/
│   ├── reports/
│   ├── audit/
│   ├── cli.py             # `siftdental` CLI (init-db, backup, restore)
│   └── ai/                # Phase 2.0
├── alembic/
├── tests/
├── pyproject.toml
└── Dockerfile
```

See [../docs/DESIGN.md](../docs/DESIGN.md) for the data model and
architecture decisions.
