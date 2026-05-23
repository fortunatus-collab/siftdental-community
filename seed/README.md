# seed/

Seed data and import helpers.

**Status:** scaffold only. Real seeds land alongside Phase 0.2.

## Planned contents

- `cdt_codes_template.csv` — column structure for users to fill in. We do NOT
  ship ADA-licensed CDT descriptors. See
  [../docs/DESIGN.md#decision-1-cdt-codes](../docs/DESIGN.md#decision-1-cdt-codes).
- `carriers_sample.sql` — a handful of US insurance carriers for testing.
- `demo_practice.sql` — one fake practice, ~5 patients, two weeks of
  appointments. For local development and screenshots only — never run
  this against a production database.
- `import_cdt.py` — CSV → `cdt_code` table importer.
