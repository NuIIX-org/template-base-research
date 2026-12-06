# AI Assistant Engineering Invariants (`AGENTS.md`)

## 1. Universal Rules

- Never commit directly to `main`; use `<type>/issue-<N>-<slug>` or `<type>/<slug>` branches.
- Follow Conventional Commits (`<type>(<scope>): <imperative lowercase description>`).
- Never commit secrets, `.env` files, private keys, or raw datasets.
- Document significant architectural decisions in `docs/adr/NNNN-title.md`.

## 2. Project-Specific Context

- **Project:** `<PROJECT_NAME>`
- **Scope:** Rapid R&D, parsers, scripts, or prototypes
