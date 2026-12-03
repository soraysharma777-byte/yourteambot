# OpenMausBot — Implementation Map

**Audit date:** 2026-11-25 | **Version:** 0.1.179

This map tells implementers, for each system: what already exists (don't replace it), what needs to be improved in-place, and what must be built from scratch. Items are ordered by risk/priority.

Action codes:  
🔧 **Improve** — existing code, change behaviour or add to it  
🏗️ **Build new** — net-new module, file, or feature  
✅ **Keep as-is** — confirmed working, no action needed  
🗑️ **Remove** — deprecated code to delete after grace period  

---

## 1. Chat and Frontend

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| SSE reconnect on drop | 🔧 | `src/App.tsx` | Add exponential-backoff reconnect in SSE subscription; test with `server/harness/bus.ts` disconnection fixture |
| Settings UI control-surface hooks | 🏗️ | `scripts/mcp-server.ts` | Add 2–3 MCP tools that expose Settings state; use in e2e assertions |
| Additional locales | 🔧 | `src/locales/` | Add locale contributor guide; track untranslated key count in CI |
| Component unit tests | 🏗️ | `src/components/` | Add `*.test.tsx` files for critical components using Vitest + React Testing Library |

**Do not replace:** React 19 / Vite 7 / Tailwind 4 stack. The single-reducer pattern and SSE store are intentional architectural choices.

---

## 2. AI Provider / Engine Integrations

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Helper model Settings screen | 🏗️ | `src/components/` + `server/cli.ts` | Add UI selector in Settings; write to config via typed command. Existing config loading handles the rest |
| Per-driver capability flag tests | 🏗️ | `server/drivers/<name>/` | One `*.test.ts` per driver asserting declared flags (supportsVision, supportsStreaming, etc.) against a mock turn |
| Streaming error recovery | 🔧 | `server/drivers/` | Add retry-with-backoff wrapper in `ProviderAdapter` base; test with fake that drops mid-stream |

**Do not replace:** `server/contracts.ts` SPI — it is the stable extension point. Add new drivers by implementing it; never change the interface without a major version bump.

---

## 3. CLI and ACP Agent Connections

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| `--help` snapshot tests | 🏗️ | `server/cli.ts` | Add Vitest test that runs each verb with `--help` and asserts known options appear in output |
| Error-path coverage | 🔧 | `server/cli.ts` | Add tests for bad args (missing engine, invalid port) asserting non-zero exit + useful message |

**Do not replace:** CLI parser; `server/openmausbot.ts` shim; ACP driver SPI.

---

## 4. API Key and Credential Management

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Encrypt `config.json` secrets | 🔧 | `server/vault/vault-store.ts`, `electron/secure-credentials.mjs` | Move MCP header values + engine keys from plaintext `config.json` into OS keychain (`safeStorage`) on desktop; reference by key-id in `config.json`. For headless, document gap and add `--keys-from-env` flag |
| Windows plaintext key save | 🔧 | `server/cli.ts` | On Windows, use OS Credential Manager via `electron/secure-credentials.mjs` or document that headless mode keys are plaintext with 0600-equivalent NTFS ACL guidance |
| Credential rotation tracking | 🏗️ | `server/vault/vault-store.ts` | Store key creation timestamp; warn in doctor output when age > 90 days |
| Credential access log | 🏗️ | `server/vault/vault-store.ts` | Log (key-id only, never value) each read: timestamp, requesting engine, bot-id |

**Do not replace:** `electron/secure-credentials.mjs`, `@1password/sdk` integration, `server/vault/vault-store.ts`. Improve the vault to cover all secrets.

---

## 5. Computer Control

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Windows safety floor | 🏗️ | `server/safety-floor-gate.ts`, `server/command-allowlist.ts` | Port safety floor to Windows using `server/command-allowlist.ts` as policy; remove the `win32` early return |
| macOS version gate UI | 🔧 | `electron/capabilities.cjs`, `electron/main.mjs` | Check `os.release()` at startup; show modal on macOS < 15 explaining CUA requirement |
| Windows screen preview warning | 🔧 | `electron/screen-preview.cjs` | Surface explicit in-product message when user enables host control on Windows |
| Wayland detection message | 🔧 | `electron/capabilities.cjs` | Detect Wayland (`WAYLAND_DISPLAY` env), display user-visible notice instead of silent disable |
| Boat recovery e2e test | 🏗️ | `server/boat-recovery.ts` | Add fixture that simulates Boat API failure + asserts recovery path runs |

**Do not replace:** `@trycua/cua-driver` integration, `connector/` Docker structure, Boat API client.

---

## 6. Browser Automation

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Google OAuth detection + redirect | 🔧 | `electron/browser-pane-*.mjs` | Intercept `accounts.google.com` navigation in WebContentsView; offer "Open in system browser" or Tier 2 prompt |
| Browser panel e2e test | 🏗️ | `scripts/control-omb.ts` | Add control surface tool to query active browser panel URL; add e2e assertion for navigation |
| Chrome extension security review | 🔧 | (extension source) | Conduct targeted permission audit; ensure content-script cannot exfiltrate data |

**Do not replace:** 3-tier architecture (embedded / extension / Playwright). All three tiers serve distinct use cases.

---

## 7. Connected Apps / Composio

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Token expiry / refresh | 🔧 | `server/composio.ts` | Add refresh-on-401 logic; add unit test with mock Composio server returning 401 |
| Always-on hosted webhook relay | 🏗️ | `relay/`, `server/webhooks.ts` | Extend `relay/` to accept inbound webhook POSTs and forward to local harness; integrate with Cloudflare Worker pattern already in `cloudflare/composio-broker/` |

**Do not replace:** `server/composio.ts` session management; Cloudflare Worker broker pattern.

---

## 8. MCP Servers and Tools

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Encrypt MCP header values | 🔧 | `server/vault/vault-store.ts` | Move MCP headers to vault (see §4); config references vault key-id |
| MCP tool automated tests | 🏗️ | `scripts/mcp-server.ts` | Add Vitest tests that call each of the 14 tools against a fixture harness and assert correct response shape |
| Custom MCP disconnect/reconnect test | 🏗️ | `server/agents-mcp.ts` | Add e2e fixture that kills MCP server mid-session and asserts reconnect or graceful error |

**Do not replace:** stdio MCP server design; MCP proxy architecture.

---

## 9. Agent Teams, Departments and Delegation

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Room voice integration | 🏗️ | `server/room-*.ts`, `server/tts/` | Route room SSE `speech` events through the bot TTS pipeline; use room's configured TTS provider |
| Multi-bot fan-out test | 🏗️ | `server/coordinator.ts` | Add e2e test for 2-bot fan-out asserting both complete and results merge correctly |
| Chief handoff on failure | 🏗️ | `server/chief-level.ts` | Add test: sub-bot fails → chief retries or surfaces error; assert no silent drop |

**Do not replace:** Chief of Staff pattern; `coordinate_bots` tool; `WireBot`/`WireGroup` wire types.

---

## 10. Task Execution Runtime

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Timeout recovery test | 🏗️ | `server/room-turn-timeout.ts` | Add e2e fixture where fake driver hangs beyond timeout; assert recovery action fires |
| Stall detection threshold test | 🏗️ | `server/harness/` | Add unit test for stall detector with configurable delay mock |

**Do not replace:** SQLite `runtime.db` queue; event bus SSE design; turn-route / agents-turn split.

---

## 11. Task Verification and Check Work

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Settings UI tools | 🏗️ | `scripts/mcp-server.ts` | Expose settings read/write as MCP tools in control surface |
| VM modal tools | 🏗️ | `scripts/mcp-server.ts` | Expose VM panel state as MCP tool |

**Do not replace:** Verification recipe documentation pattern; fake engine driver; isolated fixture design.

---

## 12. Permissions and Approval System

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Windows safety floor (P0) | 🏗️ | `server/safety-floor-gate.ts` | See §5 above — this is the same P0 fix |
| Safety floor automated test | 🏗️ | `server/**/*.e2e.test.ts` | Add e2e test asserting blocked command is rejected on each platform; run on win32 CI |
| Decision log completeness test | 🏗️ | `server/decision-log.ts` | Assert every approval event produces a log entry with correct mode and outcome |

**Do not replace:** 4-mode approval system; `shared/approval-mode.ts` enum; `server/command-allowlist.ts`.

---

## 13. Memory

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Remove deprecated PUT API | 🗑️ | `server/memory-*.ts` | Delete `PUT /api/bots/:id/memory` after one-release grace expires; ensure new endpoint enforces ETag |
| Memory cap boundary test | 🏗️ | `server/bot-memory-cap.ts` | Add unit test asserting write at exactly 24 KB boundary is accepted; write at 24 KB + 1 byte is rejected |
| Secret redaction fuzz test | 🏗️ | `server/memory-*.ts` | Add fuzz test with known secrets in various encodings; assert all are redacted |

**Do not replace:** MEMORY.md budget model; topic file / daily log / archive structure; auto-recall keyword search; dream/tidy pipeline.

---

## 14. Skills and Imported Team Packages

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Path traversal guard test | 🏗️ | `server/agents-skills.ts` | Add unit test: skill attempting `../../outside` path is rejected |
| Skill YAML frontmatter validation | 🏗️ | `server/agents-skills.ts` | Add schema validation for skill YAML; return useful error on malformed skill |
| Skill-bench promotion to beta | 🔧 | `evals/skill-bench/` | Add 3 reference benchmarks (one per built-in skill category); document expected score range |

**Do not replace:** `--add-dir` / `userSkillsDir` mechanism; built-in skill set; skill burger toggle.

---

## 15. Routines, Scheduling and Webhooks

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Cron schedule unit test | 🏗️ | `server/app-triggers.ts` | Add Vitest test with mock clock; assert routine fires at correct intervals, skips when busy, respects run limit |
| Webhook delivery test | 🏗️ | `server/webhooks.ts` | Add e2e fixture: POST to `localhost:8800`; assert turn is dispatched |
| Hosted webhook relay (always-on) | 🏗️ | `relay/` | Extend relay to accept inbound POSTs from external services and forward to sleeping harness; use Cloudflare Worker pattern |

**Do not replace:** `croner` integration; webhook receiver design; Composio long-poll pattern.

---

## 16. Voice and Phone Companion

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| ElevenLabs spend meter | 🏗️ | `server/usage-ledger.ts`, `server/tts/elevenlabs/` | Count characters per TTS call; write to usage ledger with `voice` attribution; display in usage UI |
| Voice spend cap | 🏗️ | `server/usage-caps.ts` | Add per-bot monthly voice character cap; block TTS when cap reached |
| Barge-in (VAD) | 🏗️ | `server/live-call.ts` | Integrate WebRTC VAD or OS audio level detection; call OpenAI Realtime cancel on voice detected |
| Cloud live call e2e test | 🏗️ | `server/live-call.ts` | Add fixture (mock Realtime WebSocket) covering session open/close/error states |
| Room voice routing | 🏗️ | `server/room-*.ts` | See §9 — same item |
| Take-turns call unit test | 🏗️ | `server/live-call.ts` | Mock microphone input; assert call state machine transitions correctly |
| Windows on-device dictation | 🔧 | `server/tts/` | Evaluate Windows Speech Recognition API via Electron IPC; add as free STT tier before Fish Audio |

**Do not replace:** TTS provider abstraction in `server/tts/`; companion + relay + phone-protocol architecture.

---

## 17. Usage, Budgets and Analytics

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Voice spend tracking | 🏗️ | `server/usage-ledger.ts` | See §16 — same item |
| Cap enforcement test | 🏗️ | `server/usage-caps.ts` | Add unit test: ledger at cap → next turn rejected with over-cap error |
| Budget CSV export test | 🏗️ | `enterprise/server/` | Add test asserting CSV columns match spec; use known fixture data |

**Do not replace:** Usage ledger / caps / insights / attribution architecture; PostHog allowlist pattern.

---

## 18. Doctor, Sentinel and Recovery

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Sentinel stage 2 (health in app) | 🏗️ | `server/sentinel/`, `src/components/` | Add SSE event for sentinel findings; display in sidebar health badge |
| Doctor output snapshot test | 🏗️ | `server/cli.ts` | Run `openmausbot doctor` in fixture; assert known fields present in JSON output |
| Sentinel detector accuracy tests | 🏗️ | `server/sentinel/` | Add unit test per detector with known-bad + known-good fixture DB |
| Recovery scenario tests | 🏗️ | `server/automatic-recovery.ts`, `server/boat-recovery.ts` | Mock failure conditions; assert recovery actions in correct order |

**Do not replace:** Sentinel read-only DB access design; privacy-safe issue format; `server/automatic-recovery.ts`.

---

## 19. Desktop Packaging and OS Support

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Windows code signing | 🔧 | `electron-builder.yml` | Add EV code signing certificate to CI; set `win.signingHashAlgorithms` and `win.sign` in builder config |
| macOS version gate dialog | 🔧 | `electron/main.mjs`, `electron/capabilities.cjs` | Check OS version at startup; show blocking dialog on macOS < 15 when CUA is configured |
| Wayland detection UI | 🔧 | `electron/capabilities.cjs` | Detect `WAYLAND_DISPLAY`; show non-blocking notice at startup on Wayland |
| Fedora CI smoke test | 🔧 | CI config | Add Fedora runner to smoke matrix |

**Do not replace:** `electron-builder.yml` structure; `extraResources` CUA pattern; Electron Node test runner setup.

---

## 20. Headless CLI

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| `--help` snapshot tests | 🏗️ | `server/cli.ts` | See §3 — same item |
| Error path tests | 🔧 | `server/cli.ts` | See §3 — same item |

**Do not replace:** CLI design; `server/openmausbot.ts` shim; docs/headless-cli.md reference.

---

## 21. Enterprise Features

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| SSO implementation | 🏗️ | `enterprise/server/`, `server/enterprise.ts` | Implement SAML/OIDC using `passport-saml` or `openid-client`; gate behind `entitled('sso')`; add admin UI |
| Entitlement gate tests | 🏗️ | `server/enterprise.ts` | Add unit test per entitlement: entitled → feature active; non-entitled → 403 / degraded mode |

**Do not replace:** `entitled(id)` gate function; source-available license structure; existing 4 entitlements.

---

## 22. Testing and Evaluation Framework

| Item | Action | Existing file(s) | Recommended approach |
|------|--------|-----------------|----------------------|
| Skill-bench beta | 🔧 | `evals/skill-bench/` | See §14 |
| Per-driver smoke tests | 🏗️ | `server/drivers/` | See §2 |
| Sentinel / doctor tests | 🏗️ | `server/sentinel/`, `server/cli.ts` | See §18 |
| Coverage report | 🏗️ | `vitest.config.ts` | Enable `coverage: { reporter: ['text','lcov'] }`; track coverage in CI |
| Fedora CI | 🔧 | CI config | See §19 |

**Do not replace:** 3-tier eval design; Vitest + Node test runner + oxlint + tsc setup.

---

*End of IMPLEMENTATION_MAP.md*
