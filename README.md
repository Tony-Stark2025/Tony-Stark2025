# Bright Onwe

Founder at **[Gaussian Labs](https://www.gaussianlabs.dev)** ([about & verified record](https://www.gaussianlabs.dev/about)). Electrical & Electronic Engineering student at the University of Ibadan, Nigeria, and 2026 PTDF Scholar.

I build fast, zero-egress MIT security tools grounded in empirical scans of real public repositories.

## Active Tools (`github.com/gaussian-labs`)

- **[Piton](https://github.com/gaussian-labs/piton)** ([gaussianlabs.dev/piton](https://www.gaussianlabs.dev/piton) · [PyPI `piton-cli`](https://pypi.org/project/piton-cli/)) — Offline static scanner (`v0.5.6`) for agentic `.github/workflows` write paths, repo-open RCE hooks (`.claude/settings.json`, `.vscode/tasks.json`, `.mcp.json`), and split-hash MCP lockfiles (`2` runtime deps, zero cloud egress).
- **[rls-check](https://github.com/gaussian-labs/rls-check)** ([gaussianlabs.dev/rls-check](https://www.gaussianlabs.dev/rls-check)) — Sub-second PGlite WASM borrow checker (`v0.2.0`) for Postgres and Supabase Row-Level Security with a Claude Code `PostToolUse` hook and SARIF output (`npx github:gaussian-labs/rls-check`).
- **[piton-gateway](https://github.com/gaussian-labs/piton-gateway)** — 7.6 MB single-binary Go reverse proxy (`v0.2.0`) for LLM spend caps, doom-loop circuit breaking, zero-data-retention log scrubbing, and secretless egress.

## Empirical Studies

- [We Checked 750 Public Coding-Agent Workflows on GitHub](https://www.gaussianlabs.dev/research/750-coding-agent-workflows) (`32.2%` untrusted write paths, `68.7%` personal `CLAUDE_CODE_OAUTH_TOKEN` exposure)
- [A 1-Second Spellchecker for Supabase Security Rules](https://www.gaussianlabs.dev/research/supabase-rls-leaks) (`69` real RLS leaks surfaced across `10/16` cleanly replayed public repos)
- [State of MCP & Coding-Agent Integrity](https://www.gaussianlabs.dev/research/state-of-mcp-2026) (`492` Official MCP Registry servers + `250` top-starred public repos)

## Earlier Projects

- **[Linus](https://github.com/Tony-Stark2025/linus)** — PR verifier combining deterministic Python AST checks with Bedrock AgentCore reasoning (268 automated tests).
- **[Prometheus](https://github.com/Tony-Stark2025/prometheus)** — Engineering telemetry monitor pulling GitHub, Jira, and Slack over MCP with ABAC boundaries and inline PII redaction (157 tests, deployed on Cloud Run).
- **[Showrunner](https://github.com/Tony-Stark2025/showrunner)** — Ops copilot built for the Agentic Cinema Hackathon, querying Grafana Loki, Tempo, and Mimir via MCP.
- **[Agent DevKit](https://github.com/Tony-Stark2025/Agent_Dev_Kit)** — CLI for prompt iteration and synthetic evaluation on Google ADK and Gemini.

## Contact

[gaussianlabs.dev](https://www.gaussianlabs.dev) · [gaussianlabs.dev/about](https://www.gaussianlabs.dev/about) · [X (@bladeofshanghai)](https://x.com/bladeofshanghai) · [bright@gaussianlabs.dev](mailto:bright@gaussianlabs.dev) · [Devpost](https://devpost.com/brightonwe30)
