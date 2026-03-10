# AI Agent OS Comparison

A comprehensive feature parity matrix comparing three open-source AI agent operating systems:

- **[IronClaw](https://github.com/nearai/ironclaw)** (Rust) by NEAR AI
- **[OpenClaw](https://github.com/nicepkg/openclaw)** (TypeScript) — the reference implementation
- **[OpenFang](https://github.com/RightNow-AI/openfang)** (Rust) by RightNow AI

## What's Covered

The [FEATURE_PARITY.md](FEATURE_PARITY.md) document tracks **18 feature categories** across all three projects:

| # | Category | Highlights |
|---|----------|------------|
| 1 | Architecture | Hub-and-spoke, multi-agent routing, daemon modes |
| 2 | Gateway System | API endpoints, health checks, event broadcasting |
| 3 | Messaging Channels | 40+ platforms compared (Telegram, Discord, Slack, WhatsApp, etc.) |
| 4 | CLI Commands | 30+ commands across all three CLIs |
| 5 | Agent System | Skills, subagents, loop detection, MCP/A2A protocols |
| 6 | Model & Provider Support | 27+ LLM providers, failover, cost tracking |
| 7 | Media Handling | Images, audio, video, PDF parsing |
| 8 | Plugin & Extension System | WASM modules, MCP integration, registries |
| 9 | Configuration System | Formats, hot-reload, migration |
| 10 | Memory & Knowledge | Vector search, embeddings, knowledge graphs |
| 11 | Mobile Apps | iOS, Android, Apple Watch |
| 12 | Desktop App | Tauri, SwiftUI, system tray |
| 13 | Web Interface | Dashboard, WebChat, workflow management |
| 14 | Automation | Cron, hooks, autonomous Hands, workflows |
| 15 | Security Features | 25+ security mechanisms compared in detail |
| 16 | Development & Build | Languages, tooling, test counts, binary sizes |
| 17 | Autonomous Hands | OpenFang's 7 autonomous capability packages |
| 18 | Protocols | MCP, A2A, OFP wire protocol |

## Quick Numbers

|  | OpenClaw | IronClaw | OpenFang |
|--|----------|----------|----------|
| Language | TypeScript | Rust | Rust |
| Channels | ~18 | ~8 | 40 |
| LLM Providers | ~14 | ~13 | 27 |
| Security Systems | ~3 | ~10 | 16 |
| Built-in Tools | — | — | 53 |
| Bundled Skills | — | — | 60 |

## Contributing

Corrections, updates, and additions are welcome. If a feature status has changed or a claim is inaccurate, please open a PR with evidence (link to source code, docs, or commit).

## Methodology

Feature data was gathered from:

- Official GitHub repositories and README files
- Documentation directories (`docs/`)
- Source code inspection (`Cargo.toml`, `src/` files)
- Security architecture documents

Each OpenFang security feature was individually verified against source code references in the `docs/security.md` documentation and corresponding Rust source files.

## License

This comparison document is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The projects compared are subject to their own licenses.
