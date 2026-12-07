# GitHub Copilot Code Review Instructions

Follow [`AGENTS.md`](../AGENTS.md) and [`GIT_WORKFLOW.md`](../GIT_WORKFLOW.md) when reviewing Pull Requests.

## PR Review Checklist

1. **Clarity & Modularity:** Flag duplicated logic, dead code, and unimplemented stubs/placeholders.
2. **Error Handling & Security:** Reject swallowed exceptions, unvalidated external inputs, and hardcoded secrets, tokens, or raw datasets.
3. **Documentation & Tests:** Ensure `README.md` / `docs/DESIGN.md` / `docs/adr/` reflect architectural changes and edge cases have reproducible verification.
