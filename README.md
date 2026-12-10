# Bright Onwe

Founder at [Gaussian Labs](https://www.gaussianlabs.dev). Electrical & Electronic Engineering student at the University of Ibadan, Nigeria.

I build runtime infrastructure for AI agents: cost controls, loop circuit breakers, and secretless proxies so agents don't burn through API budgets or hold raw production credentials.

## Current Work

**[Piton](https://github.com/gaussian-labs/piton)** ([pitonsec.tech](https://pitonsec.tech) · [PyPI `piton-cli`](https://pypi.org/project/piton-cli/) · [GHCR sidecar](https://github.com/gaussian-labs/piton/pkgs/container/piton-sidecar))

Piton started as an offline scanner and split-hash lockfile for MCP servers and coding-agent configs (Claude Code, Cursor, Antigravity, OpenCode), shipped as a 2-dependency Python CLI (`pydantic` + `pyyaml`, currently `v0.5.5`) alongside a distroless Go Envoy v3 `ext_proc` sidecar. I'm now evolving the sidecar into a single-binary runtime gateway for production agents: per-run dollar caps, doom-loop circuit breakers, secretless egress key injection, and MCP manifest pinning.

## Earlier Projects

- **[Linus](https://github.com/Tony-Stark2025/linus)** - PR verifier combining deterministic Python AST checks with Bedrock AgentCore reasoning (268 automated tests).
- **[Prometheus](https://github.com/Tony-Stark2025/prometheus)** - Engineering telemetry monitor pulling GitHub, Jira, and Slack over MCP with ABAC boundaries and inline PII redaction (157 tests, deployed on Cloud Run).
- **[Showrunner](https://github.com/Tony-Stark2025/showrunner)** - Ops copilot built for the Agentic Cinema Hackathon, querying Grafana Loki, Tempo, and Mimir via MCP.
- **[Agent DevKit](https://github.com/Tony-Stark2025/Agent_Dev_Kit)** - CLI for prompt iteration and synthetic evaluation on Google ADK and Gemini.

## Stack

Python, Go, TypeScript, Envoy `ext_proc`, MCP, OpenTelemetry, Docker, Kubernetes, GCP, AWS Bedrock.

## Contact

[pitonsec.tech](https://pitonsec.tech) · [gaussianlabs.dev](https://www.gaussianlabs.dev) · [X (@bladeofshanghai)](https://x.com/bladeofshanghai) · [bright@gaussianlabs.dev](mailto:bright@gaussianlabs.dev) · [Devpost](https://devpost.com/brightonwe30)
