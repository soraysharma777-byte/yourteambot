# OpenMausBot — Baseline Audit

**Audit date:** 2026-11-25  
**Codebase version:** 0.1.179  
**Auditor:** Automated baseline scan (read-only, no source modifications)

> [!IMPORTANT]
> This document records what is **confirmed in code**. Where functionality is claimed in docs but not verified in code, that is noted explicitly. No source files were modified during this audit.

---

## 1. Chat and Frontend Architecture

### Confirmed functionality
- React 19 single-page app served by Vite 7 dev server on port 5199.
- Tailwind CSS v4 (JIT, design tokens from `DESIGN.md`).
- State managed by a single reducer pattern; `src/state/` holds all slices.
- SSE stream from harness (127.0.0.1:8799) feeds the frontend store; no WebSocket.
- HTTP commands (typed, no client-side transport logic) flow React → harness.
- i18n support via `src/locales/` (English default; Portuguese-BR locale file confirmed in `docs/localization-pt-br.md`).
- Control surface (`scripts/control-omb.ts`) drives UI state for e2e tests via MCP tools, not Playwright.

### Source files
| File | Role |
|------|------|
| `src/App.tsx` | Root component, SSE subscription, router |
| `src/state/` | All state slices and reducers |
| `src/components/` | All UI components |
| `src/hooks/` | Custom React hooks |
| `src/lib/analytics-allowlist.ts` | PostHog allowlist |
| `src/locales/` | i18n strings |
| `src/testing/` | Test helpers / fixtures for frontend |

### Dependencies
React 19, Vite 7, Tailwind 4, TypeScript 5.x, `@tanstack/react-query` (suspected; not explicitly confirmed from package.json scan—verify before assuming).

### Integration points
- Harness HTTP at `127.0.0.1:8799` (all API calls)
- SSE event stream at `127.0.0.1:8799/events`
- Electron preload bridge (desktop) via `electron/preload.cjs`

### Existing tests
- Control-surface e2e tests in `server/**/*.e2e.test.ts` drive frontend state indirectly.
- `src/testing/` helpers used by unit tests.

### Missing tests
- No direct React component unit tests confirmed (no `*.test.tsx` in `src/components/`—verify).
- Settings UI not driven by control surface.
- Sidebar drag-and-drop not provable by harness.
- Built-in browser panel not provable by harness.
- Updater UI not provable by harness.

### Limitations
- SSE stream is single; reconnect behaviour on network drop is undocumented in code.
- Localization limited to English and pt-BR confirmed; other locales planned but not present.

### Bugs
None discovered in audit (no runtime test).

### Security risks
None specific to frontend; API calls are loopback-only.

---

## 2. AI Provider / Engine Integrations

### Confirmed functionality
- Driver SPI defined in `server/contracts.ts` (680 lines): `ProviderDriver<Config>`, `ProviderAdapter`, `ProviderInstance` interfaces with 25+ capability flags.
- 30+ drivers confirmed in `server/drivers/`: claude, codex, grok, openai-chat, openai-responses, openai-compat, openrouter, anthropic (antigravity CLI), minimax, cerebras, groq, greenference, modelgo, mistral, ollama, muse-code, meta, dweb-proxy, pi, kimi, droid, cursor, cline, hermes, qwen, opencode, github-copilot, command (cohere), kiro, devin.
- Driver registration is a single line in `server/harness/registry.ts`.
- ACP (Anthropic Computer Protocol) agents: separate sub-folder `server/drivers/acp/`.
- `DriverKind` enum in `shared/runtime-events.ts` lists all registered kinds.
- Helper model selectable separately; no Settings screen for it (config.json / env var only).

### Source files
| File | Role |
|------|------|
| `server/contracts.ts` | Full driver SPI (ProviderDriver, ProviderAdapter, ProviderInstance) |
| `server/drivers/<name>/` | Per-driver implementation |
| `server/harness/registry.ts` | Driver registration |
| `server/harness/registry-start-read.ts` | Registry startup reader |
| `shared/runtime-events.ts` | DriverKind enum |

### Dependencies
`@anthropic-ai/sdk`, `openai` npm package, provider-specific SDKs per driver.

### API / integration points
Each driver implements: `createAdapter(config)` → `ProviderAdapter` with `start(turn)` → `ProviderInstance`. Capability flags gate tool calls, vision, streaming, computer use, etc.

### Existing tests
- E2e tests use `fake` driver (hermetic). Specific unit tests per driver not confirmed.

### Missing tests
- No per-driver integration smoke test confirmed.
- Capability flag correctness (e.g., `supportsVision`) not unit-tested per driver.
- Streaming error recovery not unit-tested.

### Limitations
- Helper model has no Settings screen — only `config.json` or env var.
- Some drivers (dweb-proxy for DeepSeek) route through external proxy, adding latency.

### Bugs
None confirmed in code (no runtime test executed).

### Security risks
- **P2:** Provider API keys stored plaintext in `config.json`. See §4.

---

## 3. CLI and ACP Agent Connections

### Confirmed functionality
- Entry point: `server/openmausbot.ts` (10 lines) → `server/cli.ts`.
- Full command set: `run`, `wait`, `export`, `events`, `team apply/export`, `engine set/list`, `bots`, `channels`, `models`, `computers`, `doctor`, `sentinel`, `login`, `connect`, `token`, `mcp`, `--headless`, `--port`, `--data`.
- ACP driver in `server/drivers/acp/` for Anthropic Computer Protocol agents.
- Antigravity (native Antigravity CLI) driver in `server/drivers/antigravity/` or similar.
- `docs/headless-cli.md` (569 lines) documents the full CLI reference.

### Source files
| File | Role |
|------|------|
| `server/openmausbot.ts` | CLI shim (10 lines) |
| `server/cli.ts` | Full CLI parser and dispatcher |
| `server/drivers/acp/` | ACP agent driver |
| `server/vps-command.ts` | VPS-specific CLI commands |
| `docs/headless-cli.md` | Reference documentation |

### Dependencies
Likely `commander` or `yargs` (verify in `package.json`); no shell dependency.

### Integration points
- Harness HTTP (all CLI commands talk to running harness or spawn one).
- ACP agents via stdio/HTTP per ACP spec.

### Existing tests
- E2e tests call CLI verbs via control surface indirectly.

### Missing tests
- `--help` output correctness for each subcommand not automatically tested.
- Error-path coverage (bad args, missing engine) not confirmed.

### Limitations
- Some subcommands documented in `docs/headless-cli.md` but `--help` completeness not verified per verb.

### Bugs
None confirmed.

### Security risks
- **P1:** `openmausbot setup` saves API keys as plaintext files (`0600` on Unix, no equivalent on Windows). Documented.

---

## 4. API Key and Credential Management

### Confirmed functionality
- Desktop Electron: `electron/secure-credentials.mjs` — OS keychain (macOS Keychain, Windows Credential Manager, Linux Secret Service via libsecret).
- 1Password SDK integration: `@1password/sdk` in dependencies — vault-based secret retrieval.
- Vault store: `server/vault/vault-store.ts`.
- `config.json` holds: OpenCode provider keys, keys given to one engine, MCP header values — **all plaintext** (documented limitation in README).
- `.env` file read by harness for local dev; `.env.example` has 26 entries.
- CLI `openmausbot setup` saves keys as plaintext files (`0600` on Unix).

### Source files
| File | Role |
|------|------|
| `server/vault/vault-store.ts` | Vault abstraction |
| `electron/secure-credentials.mjs` | OS keychain integration |
| `.env.example` | Reference env vars (26 entries) |
| `config.json` (runtime, not in repo) | Runtime config — plaintext risk |

### Dependencies
`@1password/sdk`, Electron `safeStorage` (keychain).

### API / integration points
- 1Password Connect or CLI for secret retrieval.
- OS keychain APIs via Electron.

### Existing tests
None confirmed for credential round-trip.

### Missing tests
- Keychain read/write round-trip test.
- 1Password SDK fallback behaviour test.
- Plaintext `config.json` exposure test (security).

### Limitations / bugs
- **P1 (security):** `config.json` holds MCP header values, OpenCode provider keys, and engine keys in plaintext. No encryption at rest beyond OS file permissions.
- **P2:** No credential rotation or expiry tracking.

### Security risks
- **P1:** Plaintext `config.json` keys — any process reading the file gets all provider credentials.
- **P2:** No audit log of credential access.

---

## 5. Computer Control — Host, Local VM and Cloud/Boat

### Confirmed functionality
- **Host (This computer):** CUA via `@trycua/cua-driver` v0.45.4. macOS 15+ (ScreenCaptureKit), Windows x64, Ubuntu Xorg (beta, explicit opt-in). `third_party/cua-driver/` holds provenance records.
- **Local VM / Connector:** `connector/` — Docker-based isolated container. `connector/src/`, `connector/host/`, `connector/e2e/`, `connector/profiles/`. No Podman required for dev (fixture hooks available).
- **Cloud/Boat:** `server/boat.ts`, `boatReadiness` checks, `BoatRecovery` logic.
- **VPS:** `server/vps-*.ts` files (vps-command, vps-launch, etc.).
- Electron CUA bridge: `electron/cua-connection.cjs`.
- Screen preview: `electron/screen-preview.cjs`.

### Source files
| File | Role |
|------|------|
| `server/boat.ts` | Boat API client |
| `server/vps-*.ts` | VPS launch and command |
| `electron/cua-connection.cjs` | CUA ↔ Electron bridge |
| `electron/screen-preview.cjs` | Screen preview (macOS/Windows) |
| `connector/` | Docker-based local VM connector |
| `third_party/cua-driver/` | CUA driver provenance |
| `scripts/prepare-cua-*.mjs` | CUA packaging scripts |

### Dependencies
`@trycua/cua-driver` v0.45.4, Docker (connector), Boat API (cloud).

### Integration points
- CUA driver IPC to Electron.
- Boat REST API for cloud VMs.
- Docker socket for connector.

### Existing tests
- `connector/e2e/` for connector.
- `connector/test/` for unit tests.

### Missing tests
- **Host CUA on Windows:** screen capture unavailable — no automated gate.
- **macOS 15+ gate:** app opens on macOS 12 silently; no capability check with user-visible error.
- **Boat recovery:** `BoatRecovery` logic not confirmed with e2e fixture.
- **Ubuntu Wayland:** `safetyFloorOn()` returns false — no automated gate.

### Limitations / bugs
- **P1:** Windows screen preview unavailable (capability table in README). No runtime warning.
- **P1 (Ubuntu):** Wayland local control disabled (tracking issue #345). Fail-closed but no automated test.
- **P2:** macOS 15+ required but app opens silently on older macOS — silent capability gap.
- **P2:** `BoatRecovery` not tested end-to-end against real Cloud.

### Security risks
- **P2:** Docker socket access in connector — standard risk; ensure connector network is isolated.

---

## 6. Browser Automation

### Confirmed functionality
3 tiers per `docs/computer-use-integration.md`:
1. **Tier 1 — Embedded Electron WebContentsView + CDP:** Zero install. Per-bot persistent browser partitions. Google OAuth blocked (documented).
2. **Tier 2 — Chrome extension bridge:** Opt-in. Routes CDP through installed extension.
3. **Tier 3 — Playwright MCP:** Opt-in. Full Playwright capabilities.

### Source files
| File | Role |
|------|------|
| `server/browser/` | Browser tool implementations |
| `electron/browser-pane-*.mjs` | Electron browser pane (Tier 1) |
| `server/drivers/agents-*.ts` | Agent browser tool wiring |
| `docs/computer-use-integration.md` | Architecture documentation |

### Dependencies
Electron WebContentsView, Chrome DevTools Protocol, Playwright (optional Tier 3).

### Integration points
- CDP over Electron IPC (Tier 1).
- Chrome extension message bus (Tier 2).
- Playwright stdio MCP (Tier 3).

### Existing tests
- Tier 1 panel not provable by harness (no automated test).

### Missing tests
- **Tier 1 e2e**: browser panel UI test.
- **Google OAuth block** assertion test.
- **Tier 2 extension bridge** unit/integration test.

### Limitations / bugs
- **P1:** Google OAuth blocked on embedded browser — documented, no workaround in-product.
- **P3:** No Live call tested end-to-end on Cloud browser tier.

### Security risks
- **P2:** Tier 2 Chrome extension has access to all page content — extension code not audited in this scan.

---

## 7. Connected Apps / Composio

### Confirmed functionality
- Composio Sessions API (500+ apps). `server/composio.ts` (953 lines) owns session management.
- Cloudflare Worker broker: `cloudflare/composio-broker/` (proxies Composio long-poll to avoid public URL requirement on desktop).
- `server/connector-*.ts` — connector management.
- Per-bot OAuth scoping.
- App events via long-poll (desktop needs no public URL).

### Source files
| File | Role |
|------|------|
| `server/composio.ts` | Session management (953 lines) |
| `cloudflare/composio-broker/` | Cloudflare Worker broker |
| `server/connector-*.ts` | Connector management |

### Dependencies
Composio JS SDK, Cloudflare Workers runtime.

### API / integration points
- Composio REST API (Sessions, OAuth).
- Cloudflare Worker (long-poll relay).

### Existing tests
- `pnpm broker:test` runs broker tests.

### Missing tests
- OAuth revocation / token expiry handling.
- Composio session reconnect on drop.
- 500+ app coverage (impossible to fully test; representative sample recommended).

### Limitations / bugs
- **P2:** Webhook triggers use local receiver, not always-on hosted relay — documented limitation.

### Security risks
- **P2:** Per-bot OAuth scoping depends on correct session isolation in `server/composio.ts`. Not independently audited in this scan.

---

## 8. MCP Servers and Tools

### Confirmed functionality
- **Outgoing MCP server:** `scripts/mcp-server.ts` (1,411 lines, stdio) — 14 tools for Claude Desktop / Cursor / other MCP clients. Read-only + create/run operations.
- **Custom user MCP servers:** `config.json` or Settings. Stdio or HTTP/SSE. `server/agents-mcp.ts`.
- **Internal MCP proxies:** Composio broker, computer proxy, browser proxy, data proxy, email proxy, phone proxy, agents bridge. Defined in `server/drivers/turn-mcp.ts` and related files.
- **MCP Apps:** `@modelcontextprotocol/ext-apps` integration.
- Security model documented in `docs/mcp-server.md` (157 lines).

### Source files
| File | Role |
|------|------|
| `scripts/mcp-server.ts` | Outgoing stdio MCP server (1,411 lines) |
| `server/agents-mcp.ts` | Custom MCP server wiring |
| `server/drivers/turn-mcp.ts` | MCP turn driver |
| `docs/mcp-server.md` | Security model and tool list |
| `docs/custom-mcp-servers.md` | User-facing MCP docs |

### Dependencies
`@modelcontextprotocol/sdk`, `@modelcontextprotocol/ext-apps`.

### API / integration points
- MCP stdio protocol (JSON-RPC).
- HTTP/SSE for remote MCP servers.

### Existing tests
- None confirmed for `scripts/mcp-server.ts` tools.

### Missing tests
- **P1:** No automated test for MCP tool correctness or security model.
- MCP header credential exposure (plaintext in `config.json`) — no security test.

### Limitations / bugs
- **P1 (security):** MCP header values stored plaintext in `config.json`.
- **P2:** Custom MCP server disconnect/reconnect not tested.

### Security risks
- **P1:** MCP header values (which may carry bearer tokens) stored plaintext.

---

## 9. Agent Teams, Departments and Delegation

### Confirmed functionality
- Chief of Staff pattern with `coordinate_bots` fan-out tool.
- `server/coordinator.ts` — `Coordinator`, `HandoffView`, `ComposedTurn`.
- `server/chief-level.ts` — Chief-level delegation logic.
- `server/room-*.ts` — Room management (channels, departments).
- Wire types: `shared/wire.ts` — `WireBot`, `WireGroup`.
- BotMRR team packages (Markdown + YAML frontmatter).

### Source files
| File | Role |
|------|------|
| `server/coordinator.ts` | Coordinator, HandoffView, ComposedTurn |
| `server/chief-level.ts` | Chief delegation |
| `server/room-*.ts` | Rooms, channels, departments |
| `shared/wire.ts` | WireBot, WireGroup wire types |

### Dependencies
Internal; no third-party delegation framework.

### Integration points
- `coordinate_bots` tool → coordinator → per-bot turns.
- Room SSE events → frontend.

### Existing tests
- E2e tests cover bot turns via control surface.

### Missing tests
- Multi-bot fan-out correctness (race conditions, ordering).
- Chief-level handoff on failure.
- Room creation/deletion lifecycle.

### Limitations / bugs
- **P2:** Rooms don't speak yet (voice integration pending — see §16).

---

## 10. Task Execution Runtime

### Confirmed functionality
- Assignment queue in `runtime.db` (SQLite).
- Turn dispatch: `server/turn-route.ts`, `server/agents-turn.ts`.
- Room turn timeout: `server/room-turn-timeout.ts`.
- Stall detection and watchdog logic confirmed in harness.
- `server/harness/bus.ts` — event bus.
- `server/harness/live-steps.ts` — live step streaming.
- `server/harness/progress-gate.ts` — progress gating.
- `server/harness/unasked-stop.ts` — unsolicited stop handling.

### Source files
| File | Role |
|------|------|
| `server/coordinator.ts` | ComposedTurn, HandoffView |
| `server/turn-route.ts` | Turn routing |
| `server/agents-turn.ts` | Agent turn execution |
| `server/room-turn-timeout.ts` | Timeout handling |
| `server/harness/bus.ts` | Event bus |
| `server/harness/live-steps.ts` | Live step streaming |
| `server/harness/progress-gate.ts` | Progress gate |
| `runtime.db` | SQLite assignment queue (runtime, not in repo) |

### Dependencies
SQLite (`better-sqlite3` or similar), internal event bus.

### Integration points
- SSE bus → frontend.
- Per-bot driver instances.

### Existing tests
- E2e tests drive turns via control surface with fake engine.

### Missing tests
- Timeout recovery on real driver hang.
- Stall detection threshold test.
- Multi-turn queue ordering under load.

### Limitations / bugs
- **P2:** No live call tested end-to-end on Cloud.

---

## 11. Task Verification and Check Work

### Confirmed functionality
- `docs/verification/README.md` (385 lines) documents 100+ verification recipes.
- Control surface: `scripts/control-omb.ts` → `scripts/mcp-server.ts` tools.
- Fake engine driver for hermetic tests.
- Isolated fixture with temporary data directory.
- E2e tests: `server/**/*.e2e.test.ts` (Vitest + real harness + fake engine).

### Source files
| File | Role |
|------|------|
| `docs/verification/README.md` | 100+ verification recipes |
| `scripts/control-omb.ts` | Control surface CLI |
| `scripts/mcp-server.ts` | MCP tools used by control surface |
| `server/**/*.e2e.test.ts` | E2e test files |

### Dependencies
Vitest, fake engine driver, temporary data dir fixture.

### Integration points
- Control surface talks to running harness via MCP stdio.
- Fake engine replaces real AI driver.

### Existing tests
- Substantial e2e suite (exact count not measured in this audit).

### Missing tests
- **P2:** Settings UI not driven by control surface.
- **P2:** VM modal not provable by harness.
- **P2:** Browser panel not provable by harness.

### Limitations
- Control surface limited to what MCP tools expose; UI state not directly inspectable.

---

## 12. Permissions and Approval System

### Confirmed functionality
- 4 approval modes: `ask`, `edits`, `auto`, `full` (defined in `shared/approval-mode.ts`).
- Safety floor: `server/safety-floor-gate.ts`, `server/safety-floor.ts` — opt-in.
- **Safety floor NOT applied on Windows** (`safetyFloorOn()` always returns false on win32).
- Command allowlist: `server/command-allowlist.ts`.
- Decision log: `server/decision-log.ts`.
- Auto-approve rules: `server/auto-approve.ts`.
- `docs/approval-levels.md` documents levels.

### Source files
| File | Role |
|------|------|
| `shared/approval-mode.ts` | Approval mode enum |
| `server/safety-floor-gate.ts` | Safety floor gate (Windows: disabled) |
| `server/safety-floor.ts` | Safety floor policy |
| `server/command-allowlist.ts` | Allowed command list |
| `server/auto-approve.ts` | Auto-approve rules |
| `server/decision-log.ts` | Decision audit log |
| `docs/approval-levels.md` | Level documentation |

### Existing tests
- Approval flow driven by e2e tests (partial).

### Missing tests
- **P0:** Safety floor Windows bypass — no automated test to confirm it is disabled on win32 and that the gap is tracked.
- Decision log completeness test.
- Auto-approve rule edge cases.

### Limitations / bugs
- **P0 (security):** Safety floor not applied on Windows. Documented as "not applied on a Windows server yet" in code comment. This means the full-auto approval mode has no shell-command fence on Windows.

### Security risks
- **P0:** Windows safety floor absent — agents in `full` approval mode can run arbitrary shell commands without policy enforcement on Windows hosts.

---

## 13. Memory

### Confirmed functionality
- Full system: `server/workspace.ts`, `server/memory-*.ts`, `server/bot-memory-cap.ts`, `server/warm-summary.ts`.
- MEMORY.md (200 lines / 24 KB budget per bot).
- Topic files, daily logs, archive.
- Auto-recall (keyword search before each turn).
- Memory upkeep: capture, organize, dream/tidy, About Me.
- Journal with undo.
- Per-conversation notes.
- Secret redaction on write.
- Dream evals: `evals/dream/`.
- `docs/memory.md` (525 lines).

### Source files
| File | Role |
|------|------|
| `server/workspace.ts` | Workspace/memory root |
| `server/memory-*.ts` | Memory subsystems |
| `server/bot-memory-cap.ts` | 24 KB budget enforcement |
| `server/warm-summary.ts` | Warm-up summary |
| `evals/dream/` | Dream / memory tidy evals |
| `docs/memory.md` | Full documentation |

### Existing tests
- `evals/dream/` covers dream/tidy.
- `server/**/*.e2e.test.ts` includes memory turn tests.

### Missing tests
- Secret redaction correctness test.
- Memory cap enforcement at boundary (24 KB).
- Archive recall accuracy.

### Limitations / bugs
- **P1 (deprecated):** Old memory API `PUT /api/bots/:id/memory` has no hash check — documented as deprecated one-release grace period.

### Security risks
- **P2:** Secret redaction relies on pattern matching; adversarial memory injection not tested.

---

## 14. Skills and Imported Team Packages

### Confirmed functionality
- Claude Code `--add-dir` / `userSkillsDir` mechanism: `shared/skill-files.ts`, `server/agents-skills.ts`.
- 7 built-in skills in `/skills/`: create-verification-skill, data-dashboards, openmausbot-docs, phone-connection, phone-harness, publish-to-netlify, social-posts.
- Skill burger (feature toggle) confirmed.
- Skill review automation: `server/skill-*.ts`.
- BotMRR team packages (Markdown + YAML frontmatter) importable.

### Source files
| File | Role |
|------|------|
| `server/agents-skills.ts` | Skill injection into agents |
| `shared/skill-files.ts` | Skill file resolver |
| `server/skill-*.ts` | Skill management |
| `/skills/` | 7 built-in skills |

### Existing tests
- Skill-bench: `evals/skill-bench/` (alpha).

### Missing tests
- Skill isolation (skill A cannot read skill B's private files).
- `--add-dir` path traversal guard test.
- Skill YAML frontmatter validation.

### Limitations
- Skill-bench is alpha; not production-reliable.

### Security risks
- **P2:** `--add-dir` path traversal — skill directory injection not formally fenced.

---

## 15. Routines, Scheduling and Webhooks

### Confirmed functionality
- `croner` library for cron scheduling.
- `server/app-triggers.ts` — app event triggers.
- `server/webhooks.ts` — webhook receiver on port 8800 (or OMB_PORT+1).
- `server/active-routines-context.ts` — active routine context.
- Interval skip-when-busy guard.
- Advanced run limit.
- Cloud VM runner option.
- Composio long-poll app events.

### Source files
| File | Role |
|------|------|
| `server/app-triggers.ts` | App event triggers |
| `server/webhooks.ts` | Webhook receiver |
| `server/active-routines-context.ts` | Routine context |

### Dependencies
`croner`.

### Integration points
- Composio long-poll events → `server/app-triggers.ts`.
- Webhook POST → `server/webhooks.ts` → turn dispatch.

### Existing tests
- None confirmed for routines or webhooks.

### Missing tests
- **P1:** Cron schedule accuracy test.
- **P1:** Webhook delivery and retry test.
- Skip-when-busy guard test.

### Limitations / bugs
- **P1:** Webhook triggers use local receiver — not always-on if machine is off. Documented.
- **P2:** Hosted relay (for always-on webhooks) still being built.

---

## 16. Voice and Phone Companion

### Confirmed functionality
- TTS providers: ElevenLabs, Fish Audio, Grok (xAI), Gemini (Google), OpenAI, DeepSeek, Chatterbox (local), System voices (macOS). Files in `server/tts/`.
- Take-turns calls: macOS (on-device Apple STT), Windows/Linux (Fish Audio STT).
- Live calls: GPT-Live (OpenAI Realtime). `server/live-call.ts`.
- Companion server: `companion/` (desktop companion app).
- Phone relay: `relay/`.
- Phone pairing via QR code.
- `packages/phone-protocol/` — Open Bot Avatar included.
- `docs/voice-mode.md` (123 lines).

### Source files
| File | Role |
|------|------|
| `server/tts/` | All TTS provider drivers |
| `server/live-call.ts` | Live call session management |
| `companion/` | Desktop companion server |
| `relay/` | Phone relay |
| `packages/phone-protocol/` | Phone protocol package |
| `docs/voice-mode.md` | Voice documentation |

### Existing tests
- `companion/test/` unit tests.

### Missing tests
- **P1:** Take-turns calls: no automated test (requires microphone, global shortcut).
- **P2:** Live call end-to-end (confirmed in docs: "no Live call has been made end to end on a real Cloud yet").
- TTS provider fallback on error.
- ElevenLabs spend tracking (none exists).

### Limitations / bugs
- **P1:** No voice spend meter (ElevenLabs bills per character — no tracking).
- **P1:** No voice barge-in (half-duplex by design; full-duplex noted as real follow-up).
- **P1:** No Live call tested end-to-end on Cloud.
- **P2:** Rooms don't speak yet.
- **P2:** Windows native on-device dictation unavailable (uses Fish Audio STT).

### Security risks
None specific beyond API key handling (see §4).

---

## 17. Usage, Budgets and Analytics

### Confirmed functionality
- PostHog analytics (opt-in). `src/lib/analytics-allowlist.ts` controls events.
- Daily `app_snapshot` event.
- Usage ledger: `server/usage-ledger.ts`.
- Usage caps: `server/usage-caps.ts`.
- Usage insights: `server/usage-insights.ts`.
- Usage attribution: `server/usage-attribution.ts`.
- Enterprise: `budgets` entitlement (monthly spend cap), `billing` (sell prices, usage CSV).
- `docs/analytics.md` (206 lines), `docs/usage-caps.md`.

### Source files
| File | Role |
|------|------|
| `server/usage-ledger.ts` | Usage ledger |
| `server/usage-caps.ts` | Spend caps |
| `server/usage-insights.ts` | Usage insights |
| `server/usage-attribution.ts` | Per-bot attribution |
| `src/lib/analytics-allowlist.ts` | PostHog allowlist |

### Existing tests
- None confirmed for usage subsystem.

### Missing tests
- Cap enforcement at boundary.
- Over-cap turn rejection.
- Budget CSV export correctness.

### Limitations / bugs
- **P1:** No voice spend meter (ElevenLabs — see §16).

---

## 18. Doctor, Sentinel and Recovery

### Confirmed functionality
- `doctor` CLI command: health check, engine readiness, host checks (Linux only for `--host`).
- `doctor --data [--fix]`: data folder check/repair.
- Sentinel: `server/sentinel/` — opt-in scheduler, reads DBs read-only, 5 detector kinds, privacy-safe issue format, 6-stage roadmap.
- **Sentinel stages 2–6 not built** (stage 1 = detectors only).
- Automatic recovery: `server/automatic-recovery.ts`.
- Boat recovery: `server/boat-recovery.ts`.
- `docs/sentinel.md` (206 lines).

### Source files
| File | Role |
|------|------|
| `server/sentinel/` | Sentinel scanner |
| `server/automatic-recovery.ts` | Automatic recovery |
| `server/boat-recovery.ts` | Boat-specific recovery |
| `server/cli.ts` | `doctor` command |
| `docs/sentinel.md` | Sentinel documentation |

### Existing tests
- None confirmed for doctor or sentinel.

### Missing tests
- Doctor health check output correctness.
- Sentinel detector accuracy (false positive / false negative).
- Recovery scenario tests.

### Limitations / bugs
- **P2:** Sentinel stages 2–6 not built (health in app, friction report, regression evals, community counts, autonomous fixer).

---

## 19. Desktop Packaging and OS Support

### Confirmed functionality
- Electron 43.5.0, electron-builder 26.15.3.
- macOS: signed + notarized DMG (Apple silicon + Intel universal). Requires macOS 15+ for CUA.
- Windows x64: unsigned installer (SmartScreen warning documented in README).
- Ubuntu 24.04: .deb + AppImage (beta, GNOME supported, Wayland disabled).
- Fedora: .rpm (community-supported).
- CUA driver outside ASAR (`extraResources`), re-signed with OpenMausBot Team ID on macOS.
- `scripts/prepare-cua-*.mjs`, `scripts/prepare-cloudflared.mjs`.
- `electron/capabilities.cjs` — capability detection.

### Source files
| File | Role |
|------|------|
| `electron-builder.yml` | Build configuration |
| `electron/main.mjs` | Electron main process |
| `electron/capabilities.cjs` | Capability detection |
| `scripts/prepare-cua-*.mjs` | CUA packaging |
| `scripts/prepare-cloudflared.mjs` | cloudflared packaging |
| `electron/*.node-test.mjs` | Electron unit tests (Node test runner) |

### Dependencies
Electron 43.5.0, electron-builder 26.15.3, `@trycua/cua-driver` (extraResources).

### Existing tests
- `pnpm test:electron` — `electron/*.node-test.mjs` (Node test runner).
- `pnpm test:packaged-server` — packaged server smoke test.
- `scripts/smoke-*.mjs` — 7 smoke scripts.

### Missing tests
- macOS 15+ version gate with user-visible warning.
- Windows SmartScreen warning display.
- Wayland detection + disable message automated test.

### Limitations / bugs
- **P1:** Windows installer unsigned — SmartScreen warning.
- **P1:** macOS 15+ required for CUA; app opens silently on older macOS.
- **P2:** Ubuntu Wayland support disabled (issue #345).

### Security risks
- **P2:** Windows unsigned installer — supply chain risk; documented.

---

## 20. Headless CLI

### Confirmed functionality
- Full CLI documented in `docs/headless-cli.md` (569 lines).
- Commands: `run`, `wait`, `export`, `events`, `team`, `engine`, `bots`, `channels`, `models`, `computers`, `doctor`, `sentinel`, `login`, `connect`, `token`, `mcp`.
- `--headless`, `--port`, `--data` flags.
- VPS command dispatch: `server/vps-command.ts`.

### Source files
| File | Role |
|------|------|
| `server/cli.ts` | CLI implementation |
| `server/openmausbot.ts` | Entry point shim |
| `server/vps-command.ts` | VPS commands |
| `docs/headless-cli.md` | Reference (569 lines) |

### Existing tests
- E2e tests cover some CLI paths via control surface.

### Missing tests
- `--help` output completeness per verb.
- Error path coverage (bad args, missing engine).

---

## 21. Enterprise Features

### Confirmed functionality
- 4 shipped entitlements: `whitelabel`, `admin`, `budgets`, `billing`.
- `sso` entitlement: planned, not shipped.
- Source-available license: `enterprise/LICENSE`.
- `server/enterprise.ts` — `entitled(id)` gate function.
- `enterprise/server/` — enterprise-specific server code.
- `enterprise/scripts/` — enterprise scripts.

### Source files
| File | Role |
|------|------|
| `enterprise/FEATURES` | Entitlement list |
| `enterprise/LICENSE` | Source-available license |
| `enterprise/server/` | Enterprise server code |
| `server/enterprise.ts` | Entitlement check |

### Existing tests
- None confirmed for enterprise entitlement paths.

### Missing tests
- Entitlement gate enforcement (entitled vs. non-entitled behaviour).
- Budget cap enforcement.
- Billing CSV correctness.

### Limitations / bugs
- **P2:** SSO not shipped.

---

## 22. Testing and Evaluation Framework

### Confirmed functionality
- **Vitest:** `pnpm test` → `vitest run && pnpm broker:test && pnpm test:electron && pnpm test:packaged-server`.
- **Node test runner:** `electron/*.node-test.mjs`.
- **E2e:** `server/**/*.e2e.test.ts` (real harness + fake engine).
- **Evals (3 tiers):**
  - Tier 1: Scripted hermetic (`evals/scenarios/`).
  - Tier 2: Golden-thread replay (`evals/golden/`).
  - Tier 3: Opt-in live (`evals/live/`).
- **Tool-choice evals:** `evals/tool-choice/`.
- **Turn-routing evals:** `evals/turn-routing/`.
- **Dream evals:** `evals/dream/`.
- **Skill-bench:** `evals/skill-bench/` (alpha).
- **Benchmarks:** 7 bench scripts in `scripts/` (observation, persistence, registry, runtime-reads, today, browser-stream, desktop).
- **Lint:** oxlint 1.80.0 (`.oxlintrc.json`).
- **Type check:** `pnpm typecheck` (tsc -b).

### Source files
| File | Role |
|------|------|
| `vitest.config.ts` | Vitest configuration |
| `server/**/*.e2e.test.ts` | E2e test suite |
| `server/**/*.test.ts` | Unit test suite |
| `evals/` | All eval tiers |
| `electron/*.node-test.mjs` | Electron unit tests |
| `scripts/smoke-*.mjs` | Smoke tests |
| `.oxlintrc.json` | Lint configuration |

### Dependencies
Vitest, Node test runner, oxlint 1.80.0, TypeScript compiler.

### Existing tests
Substantial suite across unit, e2e, and eval tiers.

### Missing tests
See `TEST_GAP_REPORT.md` for complete per-system breakdown.

### Limitations
- Skill-bench is alpha.
- Tier 3 live evals require real API keys and are opt-in.
- Control surface cannot drive all UI surfaces (see §11).

---

*End of BASELINE_AUDIT.md*
