# Contributing to SiftDental Community Edition

Thanks for your interest. This project is in pre-alpha — the design is set
but code is still landing. The most useful contributions right now are:

1. **Design feedback** — read [docs/DESIGN.md](docs/DESIGN.md) and open a
   GitHub Discussion if you disagree with a decision.
2. **Schema review** — open issues against [docs/schema.md](docs/schema.md)
   if you spot modeling problems for real-world dental workflows.
3. **Future contributions** — once Phase 0.1 ships, code PRs are welcome.

## Code of Conduct

This project follows the [Contributor Covenant 2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).
Be excellent to each other.

## How to propose a change

1. Open a GitHub Issue describing the change and why. For substantial
   changes, open a Discussion first.
2. For code changes: fork, branch, commit with a clear message, open a PR.
3. PRs must include tests for new behavior and pass CI.
4. By contributing, you agree your contribution is licensed under
   [Apache-2.0](LICENSE).

## Development setup

(Will be documented when Phase 0.1 ships.)

```bash
git clone https://github.com/fortunatus-collab/siftdental-community.git
cd siftdental-community
docker compose -f docker-compose.dev.yml up
```

## Commit message style

- Subject line: imperative, ≤ 72 chars
- Body: explain *why*, not *what*. The diff shows what.
- Reference issues: `Fixes #123`

## Things we will probably reject

- **Adding a hard dependency on a paid SaaS** (Stripe, Twilio, SendGrid, etc.)
  — these belong in optional adapters, never required.
- **Adding AI/LLM features that require a third-party API key.** Phase 2.0 is
  built around local Ollama specifically to avoid cloud-AI lock-in.
- **Multi-tenancy code paths.** Community is single-practice by design.
- **Real-time insurance eligibility / e-claim submission.** Those are paid
  clearinghouse integrations that belong in the commercial product.
- **Premature optimization.** Correctness first, performance when measured.

## Things we will probably accept

- Bug fixes with reproductions
- Documentation improvements
- New reports and dashboards
- Additional CDT-code import scripts for various regions
- i18n / accessibility improvements
- Better dental-domain modeling (we welcome dentist contributors)

## Reporting security issues

See [SECURITY.md](SECURITY.md). Never file security vulnerabilities as public
issues.
