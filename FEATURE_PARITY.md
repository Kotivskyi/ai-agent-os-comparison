# IronClaw ↔ OpenClaw ↔ OpenFang Feature Parity Matrix

This document tracks feature parity between IronClaw (Rust, by NEAR AI), OpenClaw (TypeScript reference implementation), and OpenFang (Rust, by RightNow AI). Use this to coordinate work across developers and evaluate platforms.

**Legend:**
- ✅ Implemented
- 🚧 Partial (in progress or incomplete)
- ❌ Not implemented
- 🔮 Planned (in scope but not started)
- 🚫 Out of scope (intentionally skipped)
- ➖ N/A (not applicable to this implementation)

---

## 1. Architecture

| Feature | OpenClaw | IronClaw | OpenFang | Notes |
|---------|----------|----------|----------|-------|
| Hub-and-spoke architecture | ✅ | ✅ | ✅ | All use web gateway as central hub |
| WebSocket control plane | ✅ | ✅ | ✅ | Gateway with WebSocket + SSE |
| Single-user system | ✅ | ✅ | ✅ | |
| Multi-agent routing | ✅ | ❌ | ✅ | OpenFang: AgentRouter with per-channel default, user-agent binding, command prefix |
| Session-based messaging | ✅ | ✅ | ✅ | Per-sender sessions |
| Loopback-first networking | ✅ | ✅ | ✅ | |
| Modular crate/package structure | ✅ | ✅ | ✅ | OpenFang: 14 Rust crates, 137K LOC |
| Kernel boot sequence | ❌ | ❌ | ✅ | OpenFang: multi-phase kernel boot with subsystem initialization order |
| Cargo workspace | ➖ | ✅ | ✅ | Rust-specific |
| Daemon mode | ✅ | ❌ | ✅ | OpenFang: `openfang start` runs as daemon; CLI auto-detects |
| In-process ephemeral mode | ❌ | ✅ | ✅ | OpenFang: when no daemon is detected |

### Owner: _Unassigned_

---

## 2. Gateway System

| Feature | OpenClaw | IronClaw | OpenFang | Notes |
|---------|----------|----------|----------|-------|
| Gateway control plane | ✅ | ✅ | ✅ | OpenFang: 140+ REST/WS/SSE endpoints |
| HTTP endpoints for Control UI | ✅ | ✅ | ✅ | OpenFang: full dashboard with agents, memory, workflows, channels, skills |
| Channel connection lifecycle | ✅ | ✅ | ✅ | |
| Session management/routing | ✅ | ✅ | ✅ | |
| Configuration hot-reload | ✅ | ❌ | ❌ | |
| Network modes (loopback/LAN/remote) | ✅ | 🚧 | ✅ | |
| OpenAI-compatible HTTP API | ✅ | ✅ | ✅ | OpenFang: /v1/chat/completions with streaming support |
| Canvas hosting | ✅ | ❌ | ❌ | Agent-driven UI |
| Gateway lock (PID-based) | ✅ | ✅ | ✅ | |
| launchd/systemd integration | ✅ | ❌ | ❌ | |
| Bonjour/mDNS discovery | ✅ | ❌ | ❌ | |
| Tailscale integration | ✅ | ❌ | ❌ | |
| Health check endpoints | ✅ | ✅ | ✅ | OpenFang: redacted public health, full diagnostics require auth |
| `doctor` diagnostics | ✅ | ❌ | ❌ | |
| Agent event broadcast | ✅ | 🚧 | ✅ | OpenFang: SSE streaming |
| Channel health monitor | ✅ | ❌ | ✅ | OpenFang: exponential backoff, `watch::channel` graceful shutdown |
| Presence system | ✅ | ❌ | ❌ | Beacons on connect |
| Trusted-proxy auth mode | ✅ | ❌ | ❌ | Header-based auth for reverse proxies |
| APNs push pipeline | ✅ | ❌ | ❌ | |
| Oversized payload guard | ✅ | 🚧 | ✅ | OpenFang: per-channel message splitting |
| Pre-prompt context diagnostics | ✅ | ❌ | ❌ | |

### Owner: _Unassigned_

---

## 3. Messaging Channels

| Channel | OpenClaw | IronClaw | OpenFang | Priority | Notes |
|---------|----------|----------|----------|----------|-------|
| CLI/TUI | ✅ | ✅ | ✅ | - | OpenFang: ratatui TUI with multi-panel dashboard |
| HTTP webhook | ✅ | ✅ | ✅ | - | |
| REPL (simple) | ✅ | ✅ | ❌ | - | |
| WASM channels | ❌ | ✅ | ❌ | - | IronClaw innovation |
| WebChat | ✅ | ✅ | ✅ | - | OpenFang: built-in at localhost:4200, WebSocket streaming |
| WhatsApp | ✅ | ❌ | ✅ | P1 | OpenFang: Cloud API webhook |
| Telegram | ✅ | ✅ | ✅ | - | OpenFang: Bot API long-polling |
| Discord | ✅ | ❌ | ✅ | P2 | OpenFang: Gateway WebSocket v10 |
| Signal | ✅ | ✅ | ✅ | P2 | OpenFang: signal-cli JSON-RPC |
| Slack | ✅ | ✅ | ✅ | - | OpenFang: Socket Mode WebSocket |
| iMessage | ✅ | ❌ | ❌ | P3 | |
| Linq | ✅ | ❌ | ❌ | P3 | |
| Feishu/Lark | ✅ | ❌ | ✅ | P3 | OpenFang: Open Platform webhook |
| LINE | ✅ | ❌ | ✅ | P3 | OpenFang: Messaging API webhook |
| Matrix | ✅ | ❌ | ✅ | P3 | OpenFang: Client-Server API /sync |
| Mattermost | ✅ | ❌ | ✅ | P3 | OpenFang: WebSocket + REST v4 |
| Google Chat | ✅ | ❌ | ✅ | P3 | OpenFang: Service account webhook |
| MS Teams | ✅ | ❌ | ✅ | P3 | OpenFang: Bot Framework v3 + OAuth2 |
| Twitch | ✅ | ❌ | ✅ | P3 | OpenFang: IRC gateway |
| Voice Call | ✅ | ❌ | ❌ | P3 | |
| Nostr | ✅ | ❌ | ✅ | P3 | OpenFang: NIP-01 relay WebSocket |
| Email (IMAP/SMTP) | ❌ | ❌ | ✅ | - | OpenFang-only |
| Webex | ❌ | ❌ | ✅ | - | OpenFang-only |
| Zulip | ❌ | ❌ | ✅ | - | OpenFang-only |
| XMPP | ❌ | ❌ | ✅ | - | OpenFang-only (stub) |
| Viber | ❌ | ❌ | ✅ | - | OpenFang-only |
| Facebook Messenger | ❌ | ❌ | ✅ | - | OpenFang-only |
| Mastodon | ❌ | ❌ | ✅ | - | OpenFang-only: Streaming API WebSocket |
| Bluesky | ❌ | ❌ | ✅ | - | OpenFang-only: AT Protocol WebSocket |
| Reddit | ❌ | ❌ | ✅ | - | OpenFang-only: OAuth2 polling |
| LinkedIn | ❌ | ❌ | ✅ | - | OpenFang-only |
| IRC | ❌ | ❌ | ✅ | - | OpenFang-only |
| Guilded | ❌ | ❌ | ✅ | - | OpenFang-only |
| Revolt | ❌ | ❌ | ✅ | - | OpenFang-only |
| Keybase | ❌ | ❌ | ✅ | - | OpenFang-only |
| Discourse | ❌ | ❌ | ✅ | - | OpenFang-only |
| Gitter | ❌ | ❌ | ✅ | - | OpenFang-only |
| Threema | ❌ | ❌ | ✅ | - | OpenFang-only: E2EE |
| Mumble | ❌ | ❌ | ✅ | - | OpenFang-only |
| Nextcloud Talk | ❌ | ❌ | ✅ | - | OpenFang-only |
| Rocket.Chat | ❌ | ❌ | ✅ | - | OpenFang-only |
| Pumble | ❌ | ❌ | ✅ | - | OpenFang-only |
| Flock | ❌ | ❌ | ✅ | - | OpenFang-only |
| Twist | ❌ | ❌ | ✅ | - | OpenFang-only |
| DingTalk | ❌ | ❌ | ✅ | - | OpenFang-only |
| ntfy | ❌ | ❌ | ✅ | - | OpenFang-only: SSE pub/sub |
| Gotify | ❌ | ❌ | ✅ | - | OpenFang-only: WebSocket |
| Generic Webhook | ❌ | ❌ | ✅ | - | OpenFang-only: HMAC-SHA256 |

**Channel totals:** OpenClaw: ~18 | IronClaw: ~8 | OpenFang: 40

### Channel Features

| Feature | OpenClaw | IronClaw | OpenFang | Notes |
|---------|----------|----------|----------|-------|
| DM pairing codes | ✅ | ✅ | ❌ | OpenFang uses DM/Group policies instead |
| Allowlist/blocklist | ✅ | 🚧 | ✅ | OpenFang: `allowed_users` per channel |
| Self-message bypass | ✅ | ❌ | ❌ | |
| Mention-based activation | ✅ | ✅ | ✅ | OpenFang: GroupPolicy::MentionOnly |
| Per-group tool policies | ✅ | ❌ | ❌ | |
| Thread isolation | ✅ | ✅ | ✅ | OpenFang: `threading` override + `send_in_thread()` |
| Per-channel media limits | ✅ | ✅ | ✅ | OpenFang: auto split_message() per platform |
| Typing indicators | ✅ | 🚧 | ✅ | OpenFang: `send_typing()` trait method |
| Per-channel model overrides | ✅ | ❌ | ✅ | OpenFang: ChannelOverrides with model, system_prompt |
| Per-channel output formatting | ❌ | ❌ | ✅ | OpenFang: Markdown, TelegramHTML, SlackMrkdwn, PlainText |
| Per-user rate limiting (channels) | ❌ | ❌ | ✅ | OpenFang: DashMap sliding-window per-user |
| DM/Group policies | ❌ | ❌ | ✅ | OpenFang: DmPolicy + GroupPolicy enums per channel |
| Agent routing | ❌ | ❌ | ✅ | OpenFang: AgentRouter with command prefix switching |
| Channel setup wizard (CLI) | ❌ | ❌ | ✅ | OpenFang: `openfang channel setup <platform>` |

### Owner: _Unassigned_

---

## 4. CLI Commands

| Command | OpenClaw | IronClaw | OpenFang | Priority | Notes |
|---------|----------|----------|----------|----------|-------|
| `run` (agent) | ✅ | ✅ | ✅ | - | |
| `tool install/list/remove` | ✅ | ✅ | ✅ | - | |
| `gateway start/stop` | ✅ | ❌ | ✅ | P2 | OpenFang: `openfang start/stop` |
| `onboard` (wizard) | ✅ | ✅ | ✅ | - | OpenFang: 5-step ratatui TUI wizard + `--quick` mode |
| `tui` | ✅ | ✅ | ✅ | - | OpenFang: default command, multi-panel dashboard |
| `config` | ✅ | ✅ | ✅ | - | OpenFang: `config edit`, `config show`, `config path` |
| `channels` | ✅ | ❌ | ✅ | P2 | OpenFang: `channel setup <platform>` |
| `models` | ✅ | 🚧 | ✅ | - | OpenFang: `model list`, `model set` |
| `status` | ✅ | ✅ | ✅ | - | |
| `agents` | ✅ | ❌ | ✅ | P3 | OpenFang: `agent spawn`, `agent list`, `agent stop` |
| `sessions` | ✅ | ❌ | ❌ | P3 | |
| `memory` | ✅ | ✅ | ✅ | - | |
| `skills` | ✅ | ✅ | ✅ | - | |
| `pairing` | ✅ | ✅ | ❌ | - | OpenFang uses channel policies instead |
| `nodes` | ✅ | ❌ | ❌ | P3 | |
| `plugins` | ✅ | ❌ | ❌ | P3 | |
| `hooks` | ✅ | ✅ | ❌ | P2 | |
| `cron` | ✅ | ❌ | ✅ | P2 | OpenFang: `workflow` subcommand |
| `webhooks` | ✅ | ❌ | ❌ | P3 | |
| `message send` | ✅ | ❌ | ❌ | P2 | |
| `browser` | ✅ | ❌ | ✅ | P3 | OpenFang: Browser Hand with Playwright bridge |
| `sandbox` | ✅ | ✅ | ✅ | - | |
| `doctor` | ✅ | ❌ | ❌ | P2 | |
| `logs` | ✅ | ❌ | ❌ | P3 | |
| `update` | ✅ | ❌ | ❌ | P3 | |
| `completion` | ✅ | ✅ | ✅ | - | |
| `hand activate/pause/status` | ❌ | ❌ | ✅ | - | OpenFang-only: autonomous Hand management |
| `chat` | ❌ | ❌ | ✅ | - | OpenFang-only: `openfang chat <agent>` |
| `migrate` | ❌ | ❌ | ✅ | - | OpenFang-only: `migrate --from openclaw` |
| `mcp-server` | ❌ | ❌ | ✅ | - | OpenFang-only: expose agents as MCP tools |

### Owner: _Unassigned_

---

## 5. Agent System

| Feature | OpenClaw | IronClaw | OpenFang | Notes |
|---------|----------|----------|----------|-------|
| Pi agent runtime | ✅ | ➖ | ➖ | IronClaw/OpenFang use custom runtimes |
| RPC-based execution | ✅ | ✅ | ❌ | OpenFang uses kernel-based orchestration |
| Multi-provider failover | ✅ | ✅ | ✅ | OpenFang: intelligent routing with task complexity scoring |
| Per-sender sessions | ✅ | ✅ | ✅ | |
| Global sessions | ✅ | ❌ | ❌ | |
| Session pruning | ✅ | ❌ | ❌ | |
| Context compaction | ✅ | ✅ | ✅ | OpenFang: auto-summarization in memory crate |
| Post-compaction read audit | ✅ | ❌ | ❌ | |
| Post-compaction context injection | ✅ | ❌ | ❌ | |
| Custom system prompts | ✅ | ✅ | ✅ | OpenFang: per-agent + per-channel overrides |
| Skills (modular capabilities) | ✅ | ✅ | ✅ | OpenFang: 60 bundled skills, SKILL.md parser, FangHub marketplace |
| Skill routing blocks | ✅ | 🚧 | ✅ | |
| Thinking modes (low/med/high) | ✅ | ❌ | ❌ | |
| Block-level streaming | ✅ | ❌ | ✅ | OpenFang: SSE streaming |
| Tool-level streaming | ✅ | ❌ | ❌ | |
| Plugin tools | ✅ | ✅ | ✅ | |
| Tool policies (allow/deny) | ✅ | ✅ | ✅ | OpenFang: capability-based RBAC |
| Exec approvals | ✅ | ✅ | ✅ | OpenFang: approval gates in Hands |
| Elevated mode | ✅ | ❌ | ❌ | |
| Subagent support | ✅ | ✅ | ✅ | |
| Auth profiles | ✅ | ❌ | ❌ | |
| Stuck loop detection | ✅ | ❌ | ✅ | OpenFang: SHA256-based loop guard with circuit breaker |
| Prompt injection defense | ✅ | ✅ | ✅ | OpenFang: dedicated scanner for override attempts + shell injection in skills |
| Autonomous Hands | ❌ | ❌ | ✅ | OpenFang-only: 7 bundled Hands (Clip, Lead, Collector, Predictor, Researcher, Twitter, Browser) |
| Hand lifecycle (activate/pause) | ❌ | ❌ | ✅ | OpenFang-only: HAND.toml manifest, state persistence across pause |
| Agent templates | ❌ | ❌ | ✅ | OpenFang-only: pre-built agent archetypes |
| Cost tracking / budget | ❌ | ❌ | ✅ | OpenFang-only: per-model pricing, budget tracking in kernel |
| Task complexity scoring | ❌ | ❌ | ✅ | OpenFang-only: routes to appropriate model based on task |
| MCP client (connect to external tools) | ❌ | ❌ | ✅ | OpenFang-only: connects to any MCP server |
| MCP server (expose agents) | ❌ | ❌ | ✅ | OpenFang-only: agents callable from Cursor, VS Code, Claude Desktop |
| A2A protocol | ❌ | ❌ | ✅ | OpenFang-only: Agent-to-Agent interoperability |

### Owner: _Unassigned_

---

## 6. Model & Provider Support

| Provider | OpenClaw | IronClaw | OpenFang | Priority | Notes |
|----------|----------|----------|----------|----------|-------|
| NEAR AI | ✅ | ✅ | ❌ | - | IronClaw primary provider |
| Anthropic (Claude) | ✅ | 🚧 | ✅ | - | OpenFang: native Anthropic driver |
| OpenAI | ✅ | 🚧 | ✅ | - | OpenFang: native OpenAI-compatible driver |
| AWS Bedrock | ✅ | ✅ | ✅ | - | |
| Google Gemini | ✅ | ✅ | ✅ | P3 | OpenFang: native Gemini driver |
| io.net | ✅ | ✅ | ❌ | P3 | |
| Mistral | ✅ | ✅ | ✅ | P3 | |
| Yandex AI Studio | ✅ | ✅ | ❌ | P3 | |
| Cloudflare Workers AI | ✅ | ✅ | ❌ | P3 | |
| NVIDIA API | ✅ | ✅ | ❌ | P3 | |
| OpenRouter | ✅ | ✅ | ✅ | - | |
| Tinfoil | ❌ | ✅ | ❌ | - | IronClaw-only |
| OpenAI-compatible | ❌ | ✅ | ✅ | - | |
| Ollama (local) | ✅ | ✅ | ✅ | - | |
| Perplexity | ✅ | ❌ | ✅ | P3 | |
| MiniMax | ✅ | ❌ | ✅ | P3 | |
| GLM-5 | ✅ | ❌ | ❌ | P3 | |
| Groq | ❌ | ❌ | ✅ | - | OpenFang: free tier available |
| DeepSeek | ❌ | ❌ | ✅ | - | OpenFang-only |
| Together | ❌ | ❌ | ✅ | - | OpenFang-only |
| Fireworks | ❌ | ❌ | ✅ | - | OpenFang-only |
| Cohere | ❌ | ❌ | ✅ | - | OpenFang-only |
| xAI | ❌ | ❌ | ✅ | - | OpenFang-only |
| AI21 | ❌ | ❌ | ✅ | - | OpenFang-only |
| Cerebras | ❌ | ❌ | ✅ | - | OpenFang-only |
| SambaNova | ❌ | ❌ | ✅ | - | OpenFang-only |
| HuggingFace | ❌ | ❌ | ✅ | - | OpenFang-only |
| Replicate | ❌ | ❌ | ✅ | - | OpenFang-only |
| vLLM (local) | ❌ | ❌ | ✅ | - | OpenFang-only |
| LM Studio (local) | ❌ | ❌ | ✅ | - | OpenFang-only |
| Qwen | ❌ | ❌ | ✅ | - | OpenFang-only |
| Zhipu | ❌ | ❌ | ✅ | - | OpenFang-only |
| Moonshot | ❌ | ❌ | ✅ | - | OpenFang-only |
| Qianfan | ❌ | ❌ | ✅ | - | OpenFang-only |
| node-llama-cpp | ✅ | ➖ | ➖ | - | N/A for Rust |
| llama.cpp (native) | ❌ | 🔮 | ❌ | P3 | |

**Provider totals:** OpenClaw: ~14 | IronClaw: ~13 | OpenFang: 27

### Model Features

| Feature | OpenClaw | IronClaw | OpenFang | Notes |
|---------|----------|----------|----------|-------|
| Auto-discovery | ✅ | ❌ | ✅ | OpenFang: auto-detects providers with API keys at boot |
| Failover chains | ✅ | ✅ | ✅ | |
| Cooldown management | ✅ | ✅ | ✅ | |
| Per-session model override | ✅ | ✅ | ✅ | |
| Model selection UI | ✅ | ✅ | ✅ | |
| Model catalog (builtin) | ❌ | ❌ | ✅ | OpenFang: 51 builtin models + 23 aliases |
| Model aliases | ❌ | ❌ | ✅ | OpenFang: e.g. "fast" → gpt-4o-mini |
| Cost tracking | ❌ | ❌ | ✅ | OpenFang: per-model pricing with budget tracking |
| Task complexity routing | ❌ | ❌ | ✅ | OpenFang: auto-routes to appropriate model tier |

### Owner: _Unassigned_

---

## 7. Media Handling

| Feature | OpenClaw | IronClaw | OpenFang | Priority | Notes |
|---------|----------|----------|----------|----------|-------|
| WIT inbound-attachment type | N/A | ✅ | ❌ | P1 | IronClaw WASM-specific |
| WIT outbound attachment type | N/A | ✅ | ❌ | P1 | IronClaw WASM-specific |
| Telegram media parsing | ✅ | ✅ | ✅ | P1 | |
| Telegram media sending | ✅ | ✅ | ✅ | P1 | OpenFang: auto split >4096 chars |
| Slack file parsing | ✅ | ✅ | ✅ | P1 | |
| WhatsApp media parsing | ✅ | ✅ | ✅ | P1 | |
| Discord attachment parsing | ✅ | ❌ | ✅ | P2 | |
| Image processing (Sharp) | ✅ | ❌ | ❌ | P2 | |
| Audio transcription | ✅ | ❌ | ✅ | P2 | OpenFang: 5 STT backends in Clip Hand |
| Video support | ✅ | ❌ | ✅ | P3 | OpenFang: Clip Hand with FFmpeg + yt-dlp |
| PDF parsing | ✅ | ❌ | ❌ | P2 | |
| MIME detection | ✅ | ✅ | ✅ | P2 | |
| Media caching | ✅ | ❌ | ❌ | P3 | |
| Vision model integration | ✅ | ❌ | ❌ | P2 | |
| TTS (Edge TTS / OpenAI) | ✅ | ❌ | ❌ | P3 | |
| Video short generation | ❌ | ❌ | ✅ | - | OpenFang-only: Clip Hand (YouTube→vertical shorts) |
| AI voice-over | ❌ | ❌ | ✅ | - | OpenFang-only: Clip Hand |

### Owner: _Unassigned_

---

## 8. Plugin & Extension System

| Feature | OpenClaw | IronClaw | OpenFang | Notes |
|---------|----------|----------|----------|-------|
| Dynamic loading | ✅ | ✅ | ✅ | |
| Manifest validation | ✅ | ✅ | ✅ | |
| HTTP path registration | ✅ | ❌ | ✅ | |
| Workspace-relative install | ✅ | ✅ | ✅ | |
| Channel plugins | ✅ | ✅ | ✅ | OpenFang: 40 channel adapters via ChannelAdapter trait |
| Auth plugins | ✅ | ❌ | ✅ | OpenFang: OAuth2 PKCE in extensions crate |
| Memory plugins | ✅ | ❌ | ❌ | |
| Tool plugins | ✅ | ✅ | ✅ | OpenFang: 53 built-in tools |
| Hook plugins | ✅ | ✅ | ❌ | |
| Provider plugins | ✅ | ❌ | ❌ | |
| Plugin CLI | ✅ | ✅ | ✅ | |
| ClawHub / FangHub registry | ✅ | ❌ | ✅ | OpenFang: FangHub marketplace for Hands and skills |
| MCP integration | ❌ | ❌ | ✅ | OpenFang-only: client + server MCP support |
| A2A integration | ❌ | ❌ | ✅ | OpenFang-only: Agent-to-Agent protocol |
| 25 MCP templates | ❌ | ❌ | ✅ | OpenFang-only: pre-configured MCP server templates |
| AES-256-GCM credential vault | ❌ | ❌ | ✅ | OpenFang-only: encrypted credential storage |

### Owner: _Unassigned_

---

## 9. Configuration System

| Feature | OpenClaw | IronClaw | OpenFang | Notes |
|---------|----------|----------|----------|-------|
| Primary config file | ✅ `openclaw.json` | ✅ `.env` | ✅ `config.toml` | Different formats |
| JSON5 support | ✅ | ❌ | ❌ | |
| YAML alternative | ✅ | ❌ | ❌ | |
| TOML config | ❌ | ❌ | ✅ | OpenFang's native format |
| Environment variable interpolation | ✅ | ✅ | ✅ | |
| Config validation/schema | ✅ | ✅ | ✅ | OpenFang: typed Rust config structs |
| Hot-reload | ✅ | ❌ | ❌ | |
| Legacy migration | ✅ | ➖ | ✅ | OpenFang: `migrate --from openclaw` |
| State directory | ✅ | ✅ | ✅ | OpenFang: `~/.openfang/` |
| Credentials directory | ✅ | ✅ | ✅ | |
| File permissions (0600/0700) | ❌ | ✅ | ✅ | OpenFang: owner-only on Unix |
| `--quick` init mode | ❌ | ❌ | ✅ | OpenFang-only: non-interactive CI/script setup |

### Owner: _Unassigned_

---

## 10. Memory & Knowledge System

| Feature | OpenClaw | IronClaw | OpenFang | Notes |
|---------|----------|----------|----------|-------|
| Vector memory | ✅ | ✅ | ✅ | OpenFang: SQLite + vector embeddings |
| Session-based memory | ✅ | ✅ | ✅ | OpenFang: canonical sessions |
| Hybrid search (BM25 + vector) | ✅ | ✅ | ❌ | |
| Temporal decay | ✅ | ❌ | ❌ | |
| MMR re-ranking | ✅ | ❌ | ❌ | |
| LLM-based query expansion | ✅ | ❌ | ❌ | |
| OpenAI embeddings | ✅ | ✅ | ✅ | |
| Gemini embeddings | ✅ | ❌ | ✅ | |
| Local embeddings | ✅ | ❌ | ✅ | OpenFang: via Ollama, vLLM, LM Studio |
| SQLite backend | ✅ | ❌ | ✅ | OpenFang: primary storage |
| PostgreSQL backend | ❌ | ✅ | ❌ | |
| LanceDB backend | ✅ | ❌ | ❌ | |
| Atomic reindexing | ✅ | ✅ | ❌ | |
| Embeddings batching | ✅ | ✅ | ❌ | |
| Citation support | ✅ | ❌ | ✅ | OpenFang: Researcher Hand with APA formatting |
| Memory CLI commands | ✅ | ✅ | ✅ | |
| Flexible path structure | ✅ | ✅ | ✅ | |
| Identity files (AGENTS.md) | ✅ | ✅ | ✅ | |
| Daily logs | ✅ | ✅ | ❌ | |
| Heartbeat checklist | ✅ | ✅ | ❌ | |
| Knowledge graph construction | ❌ | ❌ | ✅ | OpenFang-only: Collector Hand builds knowledge graphs |
| Context compaction | ✅ | ✅ | ✅ | |

### Owner: _Unassigned_

---

## 11. Mobile Apps

| Feature | OpenClaw | IronClaw | OpenFang | Notes |
|---------|----------|----------|----------|-------|
| iOS app (SwiftUI) | ✅ | 🚫 | 🚫 | |
| Android app (Kotlin) | ✅ | 🚫 | 🚫 | |
| Apple Watch companion | ✅ | 🚫 | 🚫 | |
| Push notifications | ✅ | 🚫 | 🚫 | |

### Owner: _Unassigned_ (if ever prioritized)

---

## 12. Desktop App

| Feature | OpenClaw | IronClaw | OpenFang | Notes |
|---------|----------|----------|----------|-------|
| SwiftUI native app (macOS) | ✅ | 🚫 | ❌ | OpenClaw macOS-only |
| Tauri 2.0 desktop app | ❌ | ❌ | ✅ | OpenFang: cross-platform (macOS/Linux/Windows) |
| Menu bar / system tray | ✅ | 🚫 | ✅ | OpenFang: via Tauri system tray |
| Global shortcuts | ✅ | 🚫 | ✅ | |
| Notifications | ✅ | 🚫 | ✅ | OpenFang: native OS notifications |
| Bundled gateway | ✅ | 🚫 | ✅ | |
| Canvas hosting | ✅ | 🚫 | ❌ | |
| Voice wake | ✅ | 🚫 | ❌ | |
| Exec approval dialogs | ✅ | ✅ | ✅ | |
| Agent events debug window | ✅ | 🚫 | ❌ | |
| Sparkle auto-updates | ✅ | 🚫 | ❌ | |

### Owner: _Unassigned_

---

## 13. Web Interface

| Feature | OpenClaw | IronClaw | OpenFang | Priority | Notes |
|---------|----------|----------|----------|----------|-------|
| Control UI Dashboard | ✅ | ✅ | ✅ | - | OpenFang: at localhost:4200 |
| Channel status view | ✅ | 🚧 | ✅ | P2 | |
| Agent management | ✅ | ❌ | ✅ | P3 | |
| Model selection | ✅ | ✅ | ✅ | - | |
| Config editing | ✅ | ❌ | ❌ | P3 | |
| Debug/logs viewer | ✅ | ✅ | ✅ | - | |
| WebChat interface | ✅ | ✅ | ✅ | - | OpenFang: streaming via WebSocket |
| Canvas system (A2UI) | ✅ | ❌ | ❌ | P3 | |
| i18n | ✅ | ❌ | ❌ | P3 | |
| Partial output on abort | ✅ | ❌ | ❌ | P2 | |
| Hand status dashboard | ❌ | ❌ | ✅ | - | OpenFang-only |
| Workflow management UI | ❌ | ❌ | ✅ | - | OpenFang-only |

### Owner: _Unassigned_

---

## 14. Automation

| Feature | OpenClaw | IronClaw | OpenFang | Priority | Notes |
|---------|----------|----------|----------|----------|-------|
| Cron jobs | ✅ | ✅ | ✅ | - | |
| Timezone support | ✅ | ✅ | ✅ | - | |
| One-shot/recurring jobs | ✅ | ✅ | ✅ | - | |
| Channel health monitor | ✅ | ❌ | ✅ | P2 | OpenFang: exponential backoff + watch::channel |
| `beforeInbound` hook | ✅ | ✅ | ❌ | P2 | |
| `beforeOutbound` hook | ✅ | ✅ | ❌ | P2 | |
| `beforeToolCall` hook | ✅ | ✅ | ❌ | P2 | |
| `onMessage` hook | ✅ | ✅ | ❌ | - | |
| `onSessionStart` hook | ✅ | ✅ | ❌ | P2 | |
| `onSessionEnd` hook | ✅ | ✅ | ❌ | P2 | |
| `transformResponse` hook | ✅ | ✅ | ❌ | P2 | |
| Bundled hooks | ✅ | ✅ | ❌ | P2 | |
| Plugin hooks | ✅ | ✅ | ❌ | P3 | |
| Workspace hooks | ✅ | ✅ | ❌ | P2 | |
| Outbound webhooks | ✅ | ✅ | ❌ | P2 | |
| Heartbeat system | ✅ | ✅ | ❌ | - | |
| Autonomous Hands (scheduled agents) | ❌ | ❌ | ✅ | - | OpenFang-only: 7 Hands with schedule-based activation |
| Workflow engine | ❌ | ❌ | ✅ | - | OpenFang-only: kernel-level workflow orchestration |

### Owner: _Unassigned_

---

## 15. Security Features

| Feature | OpenClaw | IronClaw | OpenFang | Notes |
|---------|----------|----------|----------|-------|
| Gateway token auth | ✅ | ✅ | ✅ | |
| Device pairing | ✅ | ❌ | ❌ | |
| Tailscale identity | ✅ | ❌ | ❌ | |
| Trusted-proxy auth | ✅ | ❌ | ❌ | |
| OAuth flows | ✅ | 🚧 | ✅ | OpenFang: OAuth2 PKCE in extensions crate |
| DM pairing verification | ✅ | ✅ | ❌ | OpenFang uses DM/Group policies |
| Allowlist/blocklist | ✅ | 🚧 | ✅ | OpenFang: `allowed_users` per channel |
| Per-group tool policies | ✅ | ❌ | ❌ | |
| Exec approvals | ✅ | ✅ | ✅ | OpenFang: approval gates in Hands |
| TLS 1.3 minimum | ✅ | ✅ | 🚧 | OpenFang: uses rustls but no explicit TLS 1.3 minimum enforcement |
| SSRF protection | ✅ | ✅ | ✅ | OpenFang: blocks private IPs, cloud metadata, DNS rebinding |
| SSRF IPv6 transition bypass block | ✅ | ❌ | ❌ | OpenFang: checks ULA/link-local IPv6 but no explicit IPv4-mapped IPv6 (::ffff:x.x.x.x) blocking |
| Loopback-first | ✅ | 🚧 | ✅ | |
| Docker sandbox | ✅ | ✅ | ❌ | |
| Podman support | ✅ | ❌ | ❌ | |
| WASM sandbox | ❌ | ✅ | ✅ | OpenFang: dual-metered with fuel + epoch interruption |
| WASM watchdog thread | ❌ | ❌ | ✅ | OpenFang-only: kills runaway code |
| Sandbox env sanitization | ✅ | 🚧 | ✅ | OpenFang: `env_clear()` + selective passthrough |
| Tool policies | ✅ | ✅ | ✅ | OpenFang: capability-based RBAC |
| Elevated mode | ✅ | ❌ | ❌ | |
| Safe bins allowlist | ✅ | ❌ | ❌ | |
| LD*/DYLD* validation | ✅ | ❌ | ❌ | |
| Path traversal prevention | ✅ | ✅ | ✅ | OpenFang: canonicalization + symlink escape prevention |
| Credential theft via env injection | ✅ | 🚧 | ✅ | |
| Session file permissions (0o600) | ✅ | ✅ | ✅ | |
| Webhook signature verification | ✅ | ✅ | ✅ | OpenFang: HMAC-SHA256 |
| Media URL validation | ✅ | ❌ | ❌ | |
| Prompt injection defense | ✅ | ✅ | ✅ | OpenFang: dedicated scanner with override + exfiltration detection |
| Leak detection | ✅ | ✅ | ✅ | |
| **Ed25519 signed agent manifests** | ❌ | ❌ | ✅ | OpenFang-only: cryptographic agent identity |
| **Merkle hash-chain audit trail** | ❌ | ❌ | ✅ | OpenFang-only: tamper-evident logging |
| **Information flow taint tracking** | ❌ | ❌ | ✅ | OpenFang-only: secrets tracked source to sink |
| **Secret zeroization** | ❌ | ❌ | ✅ | OpenFang-only: `Zeroizing<String>` auto-wipes credentials |
| **OFP mutual authentication** | ❌ | ❌ | ✅ | OpenFang-only: HMAC-SHA256 nonce-based P2P auth |
| **Security headers** | ❌ | ❌ | ✅ | OpenFang-only: CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Cache-Control on every response |
| **Health endpoint redaction** | ❌ | ❌ | ✅ | OpenFang-only: minimal public info, full diagnostics require auth |
| **Loop guard (SHA256-based)** | ❌ | ❌ | ✅ | OpenFang-only: circuit breaker for tool-call loops |
| **Session repair (3-phase)** | ❌ | ❌ | ✅ | OpenFang-only: collect ToolUse IDs → filter orphans/empties → merge same-role messages |
| **GCRA rate limiter** | ❌ | ❌ | ✅ | OpenFang-only: cost-aware token bucket with per-IP tracking |
| **AES-256-GCM credential vault** | ❌ | ❌ | ✅ | OpenFang-only: encrypted credential storage |
| **Subprocess sandbox** | ❌ | ❌ | ✅ | OpenFang-only: process tree isolation with cross-platform kill |

**Security system totals:** OpenClaw: ~3 basic | IronClaw: ~10 | OpenFang: 16 discrete systems

### Owner: _Unassigned_

---

## 16. Development & Build System

| Feature | OpenClaw | IronClaw | OpenFang | Notes |
|---------|----------|----------|----------|-------|
| Primary language | TypeScript | Rust | Rust | |
| Build tool | tsdown | cargo | cargo | |
| Linting | Oxlint | clippy | clippy | OpenFang: 0 warnings policy |
| Formatting | Oxfmt | rustfmt | rustfmt | |
| Test framework | Vitest | built-in | built-in | OpenFang: 1,767+ tests |
| CI/CD | GitHub Actions | GitHub Actions | GitHub Actions | |
| Docker support | ✅ | ✅ | ✅ | |
| LOC | ~unknown | ~unknown | 137,728 | 14 crates |
| Install size | ~500 MB | ~unknown | ~32 MB | Single binary |
| Cold start time | ~5.98s | ~unknown | <200ms | |
| Idle memory | ~394 MB | ~unknown | ~40 MB | |
| Migration engine | ❌ | ❌ | ✅ | OpenFang: imports from OpenClaw, LangChain, AutoGPT |

### Owner: _Unassigned_

---

## 17. Autonomous Hands (OpenFang-only)

This section covers OpenFang's unique "Hands" system — autonomous capability packages that run independently on schedules.

| Hand | Description | Status |
|------|------------|--------|
| **Clip** | YouTube → vertical shorts pipeline. 8-phase: download, identify moments, cut, caption, thumbnail, AI voice-over, publish to Telegram/WhatsApp. FFmpeg + yt-dlp + 5 STT backends. | ✅ |
| **Lead** | Daily lead generation. Discovers prospects matching ICP, enriches via web research, scores 0-100, deduplicates, delivers CSV/JSON/Markdown. Builds ICP profiles over time. | ✅ |
| **Collector** | OSINT intelligence. Continuous monitoring, change detection, sentiment tracking, knowledge graph construction, critical alerts. | ✅ |
| **Predictor** | Superforecasting engine. Multi-source signal collection, calibrated reasoning chains, predictions with confidence intervals, Brier score accuracy tracking, contrarian mode. | ✅ |
| **Researcher** | Deep autonomous research. Cross-reference sources, CRAAP credibility evaluation, APA-formatted cited reports, multi-language support. | ✅ |
| **Twitter** | Autonomous Twitter/X management. 7 rotating content formats, optimal scheduling, mention responses, performance metrics, approval queue. | ✅ |
| **Browser** | Web automation via Playwright bridge. Form filling, multi-step workflows, session persistence. Mandatory purchase approval gate. | ✅ |

---

## 18. Protocols (OpenFang-only)

| Feature | Description | Status |
|---------|------------|--------|
| MCP Client | Connects to external MCP servers (GitHub, filesystem, databases, Puppeteer, etc.) | ✅ |
| MCP Server | Exposes agents as MCP tools for Cursor, VS Code, Claude Desktop | ✅ |
| MCP transport: stdio | Subprocess communication via stdin/stdout | ✅ |
| MCP transport: SSE | HTTP Server-Sent Events connection | ✅ |
| A2A Agent Card | Agent capability advertisement | ✅ |
| A2A Server | Accept tasks from external agents | ✅ |
| A2A Client | Send tasks to external agents | ✅ |
| OFP Wire Protocol | P2P agent communication with HMAC-SHA256 mutual auth | ✅ |

---

## Implementation Priorities

### P0 - Core (Already Done)

**IronClaw:**
- ✅ TUI channel with approval overlays
- ✅ HTTP webhook channel
- ✅ DM pairing (ironclaw pairing list/approve)
- ✅ WASM tool sandbox
- ✅ Workspace/memory with hybrid search + embeddings batching
- ✅ Prompt injection defense
- ✅ Heartbeat system
- ✅ Session management + context compaction
- ✅ Gateway control plane + Web Control UI
- ✅ Telegram + Slack + WebChat channels
- ✅ Docker sandbox
- ✅ Cron job scheduling
- ✅ Skills system
- ✅ Tinfoil private inference + OpenRouter

**OpenFang:**
- ✅ 40 channel adapters with per-channel policies
- ✅ 16 security systems (defense in depth)
- ✅ 27 LLM providers + 51 builtin models
- ✅ 7 autonomous Hands
- ✅ 53 built-in tools + MCP + A2A
- ✅ WASM dual-metered sandbox
- ✅ Merkle hash-chain audit trail
- ✅ Ed25519 signed agent manifests
- ✅ Tauri 2.0 desktop app
- ✅ 60 bundled skills + FangHub marketplace
- ✅ OpenClaw migration engine
- ✅ SQLite + vector memory

### P1 - High Priority (IronClaw)
- ❌ WhatsApp channel
- ✅ Multi-provider failover
- ✅ Hooks system

### P2 - Medium Priority (IronClaw)
- ❌ Media handling (images, PDFs)
- ❌ Configuration hot-reload
- ❌ Channel health monitor

### P3 - Lower Priority (IronClaw)
- ❌ Discord channel (available in OpenFang)
- ❌ Matrix channel (available in OpenFang)
- ❌ Streaming (block/tool)
- ❌ Memory: temporal decay, MMR, query expansion

---

## How to Contribute

1. **Claim a section**: Edit this file and add your name/handle to the "Owner" field
2. **Create a tracking issue**: Link to GitHub issue for the feature area
3. **Update status**: Change ❌ to 🚧 when starting, ✅ when complete
4. **Add notes**: Document any design decisions or deviations

### Coordination

- Each major section should have one owner to avoid conflicts
- Owners can delegate sub-features to others
- Update this file as part of your PR

---

## Architectural Deviations

### IronClaw vs OpenClaw
1. **Rust vs TypeScript**: Native performance, memory safety, single binary
2. **WASM sandbox vs Docker**: Lighter weight, faster startup, capability-based security
3. **PostgreSQL + libSQL vs SQLite**: Dual-backend
4. **NEAR AI focus**: Primary provider with session-based auth
5. **No mobile/desktop apps**: Focus on server-side and CLI
6. **WASM channels**: Novel extension mechanism not in OpenClaw
7. **Tinfoil private inference**: IronClaw-only provider
8. **Prompt-based skills**: Trust gating, attenuation

### OpenFang vs OpenClaw
1. **Rust vs TypeScript**: Single ~32MB binary, <200ms cold start, ~40MB idle memory
2. **WASM dual-metered sandbox**: Fuel metering + epoch interruption + watchdog
3. **16 security systems**: Defense-in-depth with no single point of failure
4. **40 channel adapters**: 3x more platforms than OpenClaw
5. **Autonomous Hands**: 7 pre-built agents that run on schedules without prompting
6. **MCP + A2A protocols**: Full interoperability with IDEs and other agent frameworks
7. **Tauri 2.0 desktop app**: Cross-platform native app (macOS/Linux/Windows)
8. **27 LLM providers**: Intelligent routing with cost tracking and task complexity scoring
9. **Migration engine**: One-command import from OpenClaw, LangChain, AutoGPT
10. **TOML configuration**: Instead of JSON5/YAML
11. **No hook system**: Replaced by Hands, workflows, and kernel-level orchestration
12. **FangHub marketplace**: For sharing Hands and skills

These are intentional architectural choices, not gaps to be filled.
