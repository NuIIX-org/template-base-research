# AI Assistant Engineering Invariants (`AGENTS.md`)

## 1. Universal Rules

- Never commit directly to `main`; use `<type>/issue-<N>-<slug>` or `<type>/<slug>` branches.
- Follow Conventional Commits (`<type>(<scope>): <imperative lowercase description>`).
- Never commit secrets, `.env` files, private keys, or raw datasets.
- Document significant architectural decisions in `docs/adr/NNNN-title.md`.
- **BYOK & External Providers (Mandatory):** Whenever external AI/LLM/API providers or BYOK (Bring Your Own Key) are used, implement automatic model synchronization during application startup/pre-load (before entering interactive state, and whenever keys/providers change): query all integrated providers' live model-listing endpoints, actualize available models dynamically (never relying solely on hardcoded static lists), and expose the full, unfiltered list of models from each provider for user selection.

## 2. Project-Specific Context

- **Project:** `<PROJECT_NAME>`
- **Scope:** Rapid R&D, parsers, scripts, or prototypes
