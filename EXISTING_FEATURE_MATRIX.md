# OpenMausBot — Existing Feature Matrix

**Audit date:** 2026-11-25 | **Version:** 0.1.179

Status legend:  
✅ **Confirmed** — verified in source code  
⚠️ **Partial** — implemented but incomplete or limited  
❌ **Missing** — not found in codebase  
🗓️ **Planned** — explicitly noted as planned/upcoming in docs  

---

## 1. Chat and Frontend

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| React 19 SPA | ✅ | `src/App.tsx` | Vite 7 dev server, port 5199 |
| Tailwind CSS v4 | ✅ | `src/` | Design tokens from DESIGN.md |
| Single-reducer state | ✅ | `src/state/` | All slices in one reducer |
| SSE event stream | ✅ | `src/App.tsx` | Harness → frontend, one stream |
| HTTP command bus | ✅ | `src/` | React → harness typed commands |
| Internationalization | ⚠️ | `src/locales/` | English + pt-BR only |
| Control surface (test) | ✅ | `scripts/control-omb.ts` | MCP-based e2e driver |
| Settings UI | ⚠️ | `src/components/` | Not fully driveable by control surface |
| Sidebar drag-and-drop | ⚠️ | `src/components/` | Not provable by harness |
| Updater UI | ⚠️ | `electron/` | Not provable by harness |

---

## 2. AI Provider / Engine Integrations

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| Driver SPI (ProviderDriver) | ✅ | `server/contracts.ts` | 25+ capability flags |
| Claude driver | ✅ | `server/drivers/claude/` | ACP + direct |
| Codex driver | ✅ | `server/drivers/codex/` | ACP + direct |
| Grok driver | ✅ | `server/drivers/grok/` | ACP + API |
| OpenAI Chat driver | ✅ | `server/drivers/openai-chat/` | API key |
| OpenAI Responses driver | ✅ | `server/drivers/openai-responses/` | |
| OpenAI Compat driver | ✅ | `server/drivers/openai-compat/` | Generic OpenAI-compatible |
| OpenRouter driver | ✅ | `server/drivers/openrouter/` | |
| Anthropic (Antigravity) driver | ✅ | `server/drivers/antigravity/` | Native Antigravity CLI |
| Minimax driver | ✅ | `server/drivers/minimax/` | |
| Cerebras driver | ✅ | `server/drivers/cerebras/` | |
| Groq driver | ✅ | `server/drivers/groq/` | |
| Greenference driver | ✅ | `server/drivers/greenference/` | |
| ModelGo driver | ✅ | `server/drivers/modelgo/` | |
| Mistral driver | ✅ | `server/drivers/mistral/` | |
| Ollama driver | ✅ | `server/drivers/ollama/` | |
| Muse Code driver | ✅ | `server/drivers/muse-code/` | |
| Meta (Llama) driver | ✅ | `server/drivers/meta/` | |
| DeepSeek driver (dweb-proxy) | ✅ | `server/drivers/dweb-proxy/` | External proxy |
| Pi driver | ✅ | `server/drivers/pi/` | |
| Kimi driver | ✅ | `server/drivers/kimi/` | |
| Droid driver | ✅ | `server/drivers/droid/` | |
| Cursor driver | ✅ | `server/drivers/cursor/` | |
| Cline driver | ✅ | `server/drivers/cline/` | |
| Hermes driver | ✅ | `server/drivers/hermes/` | |
| Qwen driver | ✅ | `server/drivers/qwen/` | |
| OpenCode driver | ✅ | `server/drivers/opencode/` | |
| GitHub Copilot driver | ✅ | `server/drivers/github-copilot/` | |
| Command (Cohere) driver | ✅ | `server/drivers/command/` | |
| Kiro driver | ✅ | `server/drivers/kiro/` | |
| Devin driver | ✅ | `server/drivers/devin/` | |
| Fake engine (testing) | ✅ | `server/drivers/fake/` | Hermetic e2e |
| Helper model setting | ⚠️ | `config.json` / env | No Settings screen |
| Per-driver capability flags | ✅ | `server/contracts.ts` | supportsVision, etc. |

---

## 3. CLI and ACP Agent Connections

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| Headless CLI entry point | ✅ | `server/openmausbot.ts` | 10-line shim |
| Full CLI parser | ✅ | `server/cli.ts` | All verbs |
| `run` command | ✅ | `server/cli.ts` | |
| `wait` command | ✅ | `server/cli.ts` | |
| `export` command | ✅ | `server/cli.ts` | |
| `events` command | ✅ | `server/cli.ts` | |
| `team apply/export` commands | ✅ | `server/cli.ts` | |
| `engine set/list` commands | ✅ | `server/cli.ts` | |
| `doctor` command | ✅ | `server/cli.ts` | |
| `sentinel` command | ✅ | `server/cli.ts` | |
| ACP agent driver | ✅ | `server/drivers/acp/` | |
| VPS CLI commands | ✅ | `server/vps-command.ts` | |
| `--headless` / `--port` flags | ✅ | `server/cli.ts` | |
| `--help` per subcommand | ⚠️ | `server/cli.ts` | Completeness not verified |

---

## 4. API Key and Credential Management

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| OS keychain (Electron) | ✅ | `electron/secure-credentials.mjs` | macOS/Win/Linux |
| 1Password SDK integration | ✅ | `@1password/sdk` dep | vault-based |
| Vault store abstraction | ✅ | `server/vault/vault-store.ts` | |
| `.env` file support | ✅ | `.env.example` | 26 entries |
| Plaintext `config.json` keys | ⚠️ | `config.json` (runtime) | **P1 security risk** |
| CLI setup plaintext save | ⚠️ | `server/cli.ts` | `0600` on Unix only |
| Credential rotation tracking | ❌ | — | Not implemented |
| Credential audit log | ❌ | — | Not implemented |

---

## 5. Computer Control

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| CUA host control (macOS) | ✅ | `electron/cua-connection.cjs` | macOS 15+ required |
| CUA host control (Windows) | ✅ | `electron/cua-connection.cjs` | Screen capture unavailable |
| CUA host control (Ubuntu Xorg) | ⚠️ | `electron/cua-connection.cjs` | Beta, explicit opt-in |
| CUA host control (Wayland) | ❌ | — | Disabled, issue #345 |
| Screen preview (macOS) | ✅ | `electron/screen-preview.cjs` | ScreenCaptureKit |
| Screen preview (Windows) | ❌ | — | Unavailable (capability table) |
| Local VM connector | ✅ | `connector/` | Docker-based |
| Cloud/Boat | ✅ | `server/boat.ts` | Boat API |
| Boat recovery | ✅ | `server/boat-recovery.ts` | |
| VPS support | ✅ | `server/vps-*.ts` | |
| CUA capability detection | ✅ | `electron/capabilities.cjs` | |

---

## 6. Browser Automation

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| Tier 1: Embedded Electron browser | ✅ | `electron/browser-pane-*.mjs` | Zero install, per-bot partitions |
| Tier 2: Chrome extension bridge | ✅ | `server/browser/` | Opt-in |
| Tier 3: Playwright MCP | ✅ | `server/drivers/turn-mcp.ts` | Opt-in |
| Google OAuth (embedded) | ❌ | — | Blocked by design, documented |
| Per-bot browser partition | ✅ | `electron/browser-pane-*.mjs` | Persistent sessions |

---

## 7. Connected Apps / Composio

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| Composio Sessions API | ✅ | `server/composio.ts` | 500+ apps |
| OAuth per-bot scoping | ✅ | `server/composio.ts` | |
| Cloudflare Worker broker | ✅ | `cloudflare/composio-broker/` | Long-poll relay |
| App events (long-poll) | ✅ | `server/app-triggers.ts` | No public URL needed |
| Always-on hosted relay | 🗓️ | — | Still being built |

---

## 8. MCP Servers and Tools

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| Outgoing MCP server (stdio) | ✅ | `scripts/mcp-server.ts` | 14 tools, 1,411 lines |
| Custom user MCP servers | ✅ | `server/agents-mcp.ts` | Stdio or HTTP/SSE |
| Composio MCP proxy | ✅ | `cloudflare/composio-broker/` | |
| Computer MCP proxy | ✅ | `server/drivers/turn-mcp.ts` | |
| Browser MCP proxy | ✅ | `server/drivers/turn-mcp.ts` | |
| MCP Apps (`ext-apps`) | ✅ | `@modelcontextprotocol/ext-apps` | |
| MCP header values encrypted | ❌ | `config.json` | **P1 — plaintext** |

---

## 9. Agent Teams, Departments and Delegation

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| Chief of Staff pattern | ✅ | `server/chief-level.ts` | |
| `coordinate_bots` fan-out | ✅ | `server/coordinator.ts` | |
| Coordinator / HandoffView | ✅ | `server/coordinator.ts` | |
| Rooms / channels | ✅ | `server/room-*.ts` | |
| Departments | ✅ | `server/room-*.ts` | |
| Wire types (WireBot, WireGroup) | ✅ | `shared/wire.ts` | |
| BotMRR team packages | ✅ | `server/agents-skills.ts` | Markdown + YAML frontmatter |
| Room voice integration | ❌ | — | "Rooms don't speak yet" |

---

## 10. Task Execution Runtime

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| Assignment queue (SQLite) | ✅ | `runtime.db` | |
| Turn routing | ✅ | `server/turn-route.ts` | |
| Agent turn execution | ✅ | `server/agents-turn.ts` | |
| Room turn timeout | ✅ | `server/room-turn-timeout.ts` | |
| Stall detection / watchdog | ✅ | `server/harness/` | |
| Event bus (SSE) | ✅ | `server/harness/bus.ts` | |
| Live step streaming | ✅ | `server/harness/live-steps.ts` | |
| Progress gate | ✅ | `server/harness/progress-gate.ts` | |

---

## 11. Task Verification and Check Work

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| Verification recipe docs (100+) | ✅ | `docs/verification/README.md` | |
| Control surface CLI | ✅ | `scripts/control-omb.ts` | MCP-based |
| Fake engine driver | ✅ | `server/drivers/fake/` | |
| Isolated fixture (temp data dir) | ✅ | `server/**/*.e2e.test.ts` | |
| E2e test suite | ✅ | `server/**/*.e2e.test.ts` | |
| Settings UI verification | ❌ | — | Not driveable by harness |
| VM modal verification | ❌ | — | Not driveable by harness |

---

## 12. Permissions and Approval System

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| Approval modes (ask/edits/auto/full) | ✅ | `shared/approval-mode.ts` | |
| Safety floor (macOS/Linux) | ✅ | `server/safety-floor-gate.ts` | Opt-in |
| Safety floor (Windows) | ❌ | `server/safety-floor-gate.ts` | **P0 — not applied on win32** |
| Command allowlist | ✅ | `server/command-allowlist.ts` | |
| Auto-approve rules | ✅ | `server/auto-approve.ts` | |
| Decision log | ✅ | `server/decision-log.ts` | |

---

## 13. Memory

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| MEMORY.md (200 lines / 24 KB) | ✅ | `server/workspace.ts` | Per-bot |
| Topic files | ✅ | `server/memory-*.ts` | |
| Daily logs | ✅ | `server/memory-*.ts` | |
| Archive | ✅ | `server/memory-*.ts` | |
| Auto-recall | ✅ | `server/memory-*.ts` | Keyword search before turn |
| Memory upkeep (dream/tidy) | ✅ | `server/memory-*.ts` | |
| Journal with undo | ✅ | `server/memory-*.ts` | |
| Per-conversation notes | ✅ | `server/memory-*.ts` | |
| Secret redaction | ✅ | `server/memory-*.ts` | Pattern-based |
| Memory cap enforcement (24 KB) | ✅ | `server/bot-memory-cap.ts` | |
| Hash check on deprecated PUT API | ❌ | — | Deprecated, one-release grace |

---

## 14. Skills and Team Packages

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| `--add-dir` skill injection | ✅ | `server/agents-skills.ts` | Claude Code mechanism |
| Built-in skills (7) | ✅ | `/skills/` | |
| Skill burger (feature toggle) | ✅ | `server/skill-*.ts` | |
| Skill review automation | ✅ | `server/skill-*.ts` | |
| BotMRR team packages | ✅ | `server/agents-skills.ts` | |
| Skill-bench (evals) | ⚠️ | `evals/skill-bench/` | Alpha |
| Path traversal guard | ⚠️ | `server/agents-skills.ts` | Not formally tested |

---

## 15. Routines, Scheduling and Webhooks

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| Cron scheduling (croner) | ✅ | `server/app-triggers.ts` | |
| Webhook receiver | ✅ | `server/webhooks.ts` | Port 8800 / OMB_PORT+1 |
| App event triggers (Composio) | ✅ | `server/app-triggers.ts` | Long-poll |
| Skip-when-busy guard | ✅ | `server/active-routines-context.ts` | |
| Advanced run limit | ✅ | `server/app-triggers.ts` | |
| Cloud VM runner option | ✅ | `server/app-triggers.ts` | |
| Always-on hosted webhook relay | 🗓️ | — | Not yet built |

---

## 16. Voice and Phone Companion

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| ElevenLabs TTS | ✅ | `server/tts/elevenlabs/` | |
| Fish Audio TTS | ✅ | `server/tts/fish/` | |
| Grok TTS | ✅ | `server/tts/grok/` | |
| Gemini TTS | ✅ | `server/tts/gemini/` | |
| OpenAI TTS | ✅ | `server/tts/openai/` | |
| DeepSeek TTS | ✅ | `server/tts/deepseek/` | |
| Chatterbox (local) TTS | ✅ | `server/tts/chatterbox/` | |
| System voices (macOS) | ✅ | `server/tts/system-voices/` | |
| Take-turns calls (macOS) | ✅ | `server/live-call.ts` | Apple on-device STT |
| Take-turns calls (Win/Linux) | ✅ | `server/live-call.ts` | Fish Audio STT |
| Live calls (GPT-Live) | ⚠️ | `server/live-call.ts` | Not tested on Cloud |
| Phone companion server | ✅ | `companion/` | |
| Phone relay | ✅ | `relay/` | |
| Phone pairing (QR) | ✅ | `companion/` | |
| Open Bot Avatar | ✅ | `packages/phone-protocol/` | |
| Voice barge-in | ❌ | — | Half-duplex by design |
| Voice spend meter | ❌ | — | No ElevenLabs spend tracking |
| Room voice integration | ❌ | — | Planned |
| Windows on-device dictation | ❌ | — | Fish Audio STT used instead |

---

## 17. Usage, Budgets and Analytics

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| PostHog analytics (opt-in) | ✅ | `src/lib/analytics-allowlist.ts` | |
| Usage ledger | ✅ | `server/usage-ledger.ts` | |
| Usage caps | ✅ | `server/usage-caps.ts` | |
| Usage insights | ✅ | `server/usage-insights.ts` | |
| Usage attribution (per-bot) | ✅ | `server/usage-attribution.ts` | |
| Enterprise budgets entitlement | ✅ | `enterprise/FEATURES` | Monthly spend cap |
| Enterprise billing entitlement | ✅ | `enterprise/FEATURES` | Sell prices, usage CSV |
| Voice spend meter | ❌ | — | **P1 — ElevenLabs unbounded** |

---

## 18. Doctor, Sentinel and Recovery

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| Doctor command (health check) | ✅ | `server/cli.ts` | |
| Doctor `--data [--fix]` | ✅ | `server/cli.ts` | |
| Sentinel (stage 1 — detectors) | ✅ | `server/sentinel/` | 5 detector kinds |
| Sentinel stage 2 (health in app) | 🗓️ | — | Not built |
| Sentinel stages 3–6 | 🗓️ | — | Not built |
| Automatic recovery | ✅ | `server/automatic-recovery.ts` | |
| Boat recovery | ✅ | `server/boat-recovery.ts` | |

---

## 19. Desktop Packaging and OS Support

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| macOS DMG (signed + notarized) | ✅ | `electron-builder.yml` | Apple silicon + Intel |
| Windows x64 installer | ⚠️ | `electron-builder.yml` | **Unsigned** (SmartScreen) |
| Ubuntu 24.04 .deb + AppImage | ⚠️ | `electron-builder.yml` | Beta, Wayland disabled |
| Fedora .rpm | ⚠️ | `electron-builder.yml` | Community-supported |
| CUA outside ASAR | ✅ | `scripts/prepare-cua-*.mjs` | extraResources |
| macOS re-signing CUA | ✅ | `scripts/prepare-cua-*.mjs` | OpenMausBot Team ID |
| Capability detection | ✅ | `electron/capabilities.cjs` | |
| Electron smoke tests | ✅ | `electron/*.node-test.mjs` | |
| Packaged server test | ✅ | `scripts/smoke-*.mjs` | |

---

## 20. Headless CLI

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| All CLI verbs | ✅ | `server/cli.ts` | Full set documented |
| VPS commands | ✅ | `server/vps-command.ts` | |
| `--help` completeness | ⚠️ | `server/cli.ts` | Not verified per verb |

---

## 21. Enterprise Features

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| Whitelabel entitlement | ✅ | `enterprise/FEATURES` | |
| Admin entitlement | ✅ | `enterprise/FEATURES` | |
| Budgets entitlement | ✅ | `enterprise/FEATURES` | |
| Billing entitlement | ✅ | `enterprise/FEATURES` | |
| SSO entitlement | 🗓️ | `enterprise/FEATURES` | Planned, not shipped |
| Org library | 🗓️ | `docs/org-library.md` | Docs only |
| Team sharing | 🗓️ | `docs/team-sharing.md` | Docs only |

---

## 22. Testing and Evaluation Framework

| Feature | Status | Source File | Notes |
|---------|--------|-------------|-------|
| Vitest unit tests | ✅ | `vitest.config.ts` | |
| E2e test suite | ✅ | `server/**/*.e2e.test.ts` | |
| Electron Node test runner | ✅ | `electron/*.node-test.mjs` | |
| Packaged server smoke test | ✅ | `scripts/smoke-*.mjs` | |
| Tier 1 scripted evals | ✅ | `evals/scenarios/` | Hermetic |
| Tier 2 golden-thread evals | ✅ | `evals/golden/` | |
| Tier 3 live evals | ✅ | `evals/live/` | Opt-in, real API keys |
| Tool-choice evals | ✅ | `evals/tool-choice/` | |
| Turn-routing evals | ✅ | `evals/turn-routing/` | |
| Dream evals | ✅ | `evals/dream/` | |
| Skill-bench | ⚠️ | `evals/skill-bench/` | Alpha |
| Benchmarks (7 scripts) | ✅ | `scripts/bench-*.mjs` | |
| oxlint | ✅ | `.oxlintrc.json` | v1.80.0 |
| TypeScript type check | ✅ | `tsconfig.server.json` | tsc -b |
| Broker tests | ✅ | Cloudflare worker test | `pnpm broker:test` |

---

*End of EXISTING_FEATURE_MATRIX.md*
