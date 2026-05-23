# frontend/

Next.js 14 (App Router, TypeScript) frontend for SiftDental Community Edition.

**Status:** scaffold only. Implementation lands in Phase 0.1.

## Planned layout

```
frontend/
├── src/
│   ├── app/                 # App Router pages
│   │   ├── (auth)/login/
│   │   ├── (auth)/register/
│   │   ├── dashboard/
│   │   ├── patients/[id]/
│   │   ├── schedule/
│   │   ├── chart/
│   │   ├── treatment-plans/
│   │   ├── billing/
│   │   └── settings/
│   ├── components/          # Shared UI primitives
│   ├── lib/                 # API client, auth context, utilities
│   └── styles/
├── public/
├── package.json
├── tsconfig.json
└── Dockerfile
```

See [../docs/DESIGN.md](../docs/DESIGN.md) for the scope and decisions.
