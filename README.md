# Bright Onwe

Founder at **[Gaussian Labs](https://www.gaussianlabs.dev)** ([about & verified record](https://www.gaussianlabs.dev/about)). Electrical & Electronic Engineering student at the University of Ibadan, Nigeria, and 2026 PTDF Scholar.

I build fast, offline-first open-source security tools for AI coding agents and Postgres—backed by real scans of public GitHub repos.

## Active Tools (`github.com/gaussian-labs`)

- **[Piton](https://github.com/gaussian-labs/piton)** ([gaussianlabs.dev/piton](https://www.gaussianlabs.dev/piton) · [PyPI `piton-cli`](https://pypi.org/project/piton-cli/)) — Catches dangerous AI coding-agent configs (`.claude/settings.json`, `.vscode/tasks.json`, `.mcp.json`), risky `.github/workflows` write paths, and tampered MCP servers before they run—100% offline. (`v0.5.6`, Python, `2` runtime deps, split-hash lockfiles)
- **[rls-check](https://github.com/gaussian-labs/rls-check)** ([gaussianlabs.dev/rls-check](https://www.gaussianlabs.dev/rls-check)) — Tests Postgres and Supabase security rules in memory (~1s, no Docker) to catch data leaks before they merge—and verifies its own SQL fix. (`v0.4.2`, PGlite WASM, Claude Code `PostToolUse` hook, SARIF output, `npx rls-check-cli`)
- **[piton-gateway](https://github.com/gaussian-labs/piton-gateway)** — Lightweight ~8 MB proxy that sits in front of LLM APIs to cap spend, stop runaway tool loops, scrub sensitive data from logs, and keep API keys out of agent environments. (`v0.2.0`, single-binary Go)

## Research (Real-World Scans)

- [We Checked 750 Public Coding-Agent Workflows on GitHub](https://www.gaussianlabs.dev/research/750-coding-agent-workflows) — `32.2%` had untrusted write paths; `68.7%` exposed personal `CLAUDE_CODE_OAUTH_TOKEN` tokens.
- [A 1-Second Spellchecker for Supabase Security Rules](https://www.gaussianlabs.dev/research/supabase-rls-leaks) — Found `69` real data-leak rules across `10/16` cleanly replayed public repos.
- [State of MCP & Coding-Agent Integrity](https://www.gaussianlabs.dev/research/state-of-mcp-2026) — Audited `492` Official MCP Registry servers and `250` top-starred public repos.

## Earlier Projects

- **[Linus](https://github.com/Tony-Stark2025/linus)** — Automated pull-request verifier that pairs static Python AST checks with LLM reasoning to catch defects before merge. (`268` automated tests, AWS Bedrock AgentCore)
- **[Prometheus](https://github.com/Tony-Stark2025/prometheus)** — Engineering telemetry monitor that connects GitHub, Jira, and Slack over MCP with access controls and inline PII redaction. (`157` tests, deployed on Cloud Run)
- **[Showrunner](https://github.com/Tony-Stark2025/showrunner)** — Ops copilot built for the Agentic Cinema Hackathon that queries Grafana logs, traces, and metrics (Loki, Tempo, Mimir) via MCP.
- **[Agent DevKit](https://github.com/Tony-Stark2025/Agent_DevKit)** — CLI tool that generates, scores, and iteratively improves prompts using Google ADK and Gemini.

## Contact

[gaussianlabs.dev](https://www.gaussianlabs.dev) · [gaussianlabs.dev/about](https://www.gaussianlabs.dev/about) · [X (@bladeofshanghai)](https://x.com/bladeofshanghai) · [bright@gaussianlabs.dev](mailto:bright@gaussianlabs.dev) · [Devpost](https://devpost.com/brightonwe30)
