# OpenMausBot — Test Gap Report

**Audit date:** 2026-11-25 | **Version:** 0.1.179

Effort scale:  
**XS** — < 1 day | **S** — 1–2 days | **M** — 3–5 days | **L** — 1–2 weeks

Test type codes:  
**Unit** — isolated, no I/O | **E2e** — real harness + fake engine | **Eval** — LLM-judged correctness | **Smoke** — packaged binary check | **Security** — adversarial / boundary test

---

## 1. Chat and Frontend

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Settings UI state inspection | E2e | P2 | S | Add MCP tool to `scripts/mcp-server.ts`; assert settings persist across restart |
| Sidebar drag-and-drop | E2e | P2 | M | Requires control surface extension or Playwright |
| Built-in browser panel navigation | E2e | P2 | M | Add MCP tool for active browser URL |
| Updater UI | E2e | P3 | M | Mock update server; assert dialog shown |
| SSE reconnect on drop | Unit | P2 | S | Drop SSE mid-stream; assert UI recovers |
| React component unit tests | Unit | P2 | M | Vitest + React Testing Library; start with critical components |

**Existing tests:** Control surface e2e drives most frontend state. `src/testing/` helpers present.

---

## 2. AI Provider / Engine Integrations

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Per-driver capability flag assertions | Unit | P2 | M | One test per driver asserting declared flags match mock turn behaviour |
| Streaming error recovery | Unit | P1 | S | Fake that drops mid-stream; assert adapter retries or surfaces error |
| Helper model e2e path | E2e | P2 | S | Set helper model via config; assert it is used for helper tasks |
| Driver registration completeness | Unit | P3 | XS | Assert all `DriverKind` values have a registered driver |

**Existing tests:** Fake engine hermetic tests cover driver SPI contract. Per-driver integration tests absent.

---

## 3. CLI and ACP Agent Connections

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| `--help` output snapshot per verb | Unit | P3 | S | Run each verb with `--help`; snapshot output |
| Bad args / missing engine error path | Unit | P2 | S | Assert non-zero exit + message for each error class |
| ACP driver connect/disconnect | E2e | P2 | M | Mock ACP server; assert reconnect and timeout handling |

**Existing tests:** E2e tests use CLI verbs via control surface for happy paths.

---

## 4. API Key and Credential Management

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Keychain read/write round-trip | Unit | P2 | S | Write key → read back → assert equal; mock OS keychain |
| 1Password SDK fallback | Unit | P2 | S | Simulate vault unreachable; assert graceful fallback |
| Plaintext `config.json` exposure | Security | P1 | S | Assert credential values are not present in `config.json` after migration to vault |
| Credential access log entries | Unit | P2 | S | Read key → assert log entry recorded with correct fields |
| Rotation warning at 90 days | Unit | P3 | XS | Set key creation date to 91 days ago; assert doctor warning fires |

**Existing tests:** None confirmed for credential subsystem.

---

## 5. Computer Control

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Windows safety floor absent (P0) | Security | P0 | S | Assert `safetyFloorOn()` returns `true` on win32 (after fix); assert blocked command rejected |
| macOS < 15 version gate | Unit | P1 | XS | Mock `os.release()` = macOS 14; assert modal shown |
| Windows screen preview warning | E2e | P1 | XS | Enable host control on Windows; assert warning message present |
| Wayland detection notice | Unit | P2 | XS | Set `WAYLAND_DISPLAY` env; assert notice shown at startup |
| Boat recovery e2e | E2e | P2 | M | Simulate Boat API 500; assert recovery sequence runs |
| Connector Docker lifecycle | E2e | P2 | M | Start/stop connector; assert harness connects and disconnects correctly |

**Existing tests:** `connector/e2e/`, `connector/test/` cover connector unit cases.

---

## 6. Browser Automation

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Browser panel URL inspection | E2e | P2 | M | Control surface tool; navigate; assert URL |
| Google OAuth intercept | E2e | P1 | S | Navigate to `accounts.google.com`; assert redirect or modal shown |
| Tier 2 Chrome extension bridge | Unit | P2 | M | Mock extension message bus; assert CDP commands routed correctly |
| Tier 3 Playwright MCP connect | E2e | P2 | S | Spawn Playwright MCP; assert tool call succeeds |

**Existing tests:** None confirmed for browser automation tiers.

---

## 7. Connected Apps / Composio

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Token expiry / 401 refresh | Unit | P2 | S | Mock Composio returning 401; assert refresh attempted |
| Session reconnect on drop | E2e | P2 | M | Kill Composio long-poll; assert session reconnects |
| OAuth revocation handling | Unit | P2 | S | Revoke token; assert user prompted to re-auth |
| Webhook forwarding (hosted relay) | E2e | P1 | M | POST to relay; assert harness receives and dispatches turn |

**Existing tests:** `pnpm broker:test` covers Cloudflare Worker broker.

---

## 8. MCP Servers and Tools

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| All 14 MCP tool shapes | Unit | P1 | M | Call each tool against fixture harness; assert correct JSON-RPC response shape |
| MCP header plaintext exposure | Security | P1 | S | Assert MCP header values absent from `config.json` after vault migration |
| Custom MCP disconnect/reconnect | E2e | P2 | M | Kill custom MCP server mid-session; assert graceful error or reconnect |
| MCP server auth rejection | Security | P2 | S | Call tool with invalid auth; assert 401 and no data returned |

**Existing tests:** None confirmed for `scripts/mcp-server.ts` tools.

---

## 9. Agent Teams, Departments and Delegation

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| 2-bot fan-out correctness | E2e | P2 | M | Fan out to 2 fake bots; assert both complete and results merge |
| Chief handoff on sub-bot failure | E2e | P2 | M | Sub-bot fake error; assert chief surfaces error without silent drop |
| Room creation/deletion lifecycle | E2e | P2 | S | Create room, add bot, delete room; assert all state cleaned up |
| Room voice event routing | Unit | P2 | S | Emit room speech event; assert TTS pipeline called with correct text |

**Existing tests:** E2e tests cover single-bot turns via control surface.

---

## 10. Task Execution Runtime

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Timeout recovery | E2e | P2 | S | Fake driver hangs beyond timeout; assert timeout fires and turn errors cleanly |
| Stall detection threshold | Unit | P2 | XS | Mock stall delay; assert detector fires at correct threshold |
| Multi-turn queue ordering under load | E2e | P2 | M | Enqueue 10 turns; assert FIFO order preserved |

**Existing tests:** E2e tests cover normal turn dispatch.

---

## 11. Task Verification and Check Work

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Settings UI tools | E2e | P2 | S | See §1 — same gap |
| VM modal tools | E2e | P2 | S | Add MCP tool for VM panel state |
| Control surface tool count assertion | Unit | P3 | XS | Assert `scripts/mcp-server.ts` exports exactly N tools; prevent silent tool removal |

**Existing tests:** Substantial e2e suite with fake engine + control surface.

---

## 12. Permissions and Approval System

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Windows safety floor absent | Security | P0 | S | See §5 — same gap |
| Safety floor per-platform CI | E2e | P0 | S | Run blocked-command test on win32, macOS, Linux CI runners |
| Decision log completeness | Unit | P2 | S | Every approval event → log entry with mode + outcome |
| Auto-approve rule edge cases | Unit | P2 | S | Write tests for each rule boundary (file extension, path prefix) |
| `full` mode command fence | Security | P1 | S | Assert shell commands blocked on Windows in `full` mode (pending P0 fix) |

**Existing tests:** Approval flow partially covered by e2e tests.

---

## 13. Memory

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Memory cap boundary (24 KB) | Unit | P2 | XS | Write at 24 KB → accepted; 24 KB + 1 byte → rejected |
| Secret redaction correctness | Security | P2 | S | Known secrets in various encodings; assert all redacted |
| Secret redaction fuzz test | Security | P2 | M | Fuzz with random data containing embedded secrets |
| Archive recall accuracy | Eval | P2 | M | Archive known facts; assert recall surfaces them in context |
| Hash/ETag on new memory endpoint | Unit | P1 | S | Concurrent writes → assert second write sees conflict error |

**Existing tests:** `evals/dream/` covers dream/tidy. E2e tests cover memory turn integration.

---

## 14. Skills and Imported Team Packages

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Path traversal guard | Security | P2 | S | Skill requests `../../outside`; assert rejected |
| Skill YAML schema validation | Unit | P2 | XS | Malformed YAML → assert clear error; valid YAML → assert loaded |
| Skill isolation (A cannot read B) | Security | P2 | S | Skill A attempts to read skill B's private file; assert denied |
| Skill-bench 3 reference benchmarks | Eval | P3 | M | Cover create-verification-skill, data-dashboards, social-posts |

**Existing tests:** `evals/skill-bench/` (alpha). No security tests for skill isolation.

---

## 15. Routines, Scheduling and Webhooks

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Cron schedule accuracy (DST) | Unit | P1 | S | Mock clock with DST boundary; assert routine fires at correct real time |
| Skip-when-busy guard | Unit | P2 | XS | Routine fires while busy; assert skip recorded and next slot tried |
| Run limit enforcement | Unit | P2 | XS | Routine at max runs; assert no further dispatch |
| Webhook delivery | E2e | P1 | S | POST to `localhost:8800`; assert turn dispatched with correct payload |
| Webhook retry on harness busy | E2e | P2 | S | POST while harness mid-turn; assert webhook queued or retried |

**Existing tests:** None confirmed for routines or webhooks.

---

## 16. Voice and Phone Companion

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Take-turns call state machine | Unit | P2 | M | Mock microphone; assert call open/active/close states |
| Cloud live call session | Unit | P1 | M | Mock Realtime WebSocket; assert open/cancel/close sequences |
| TTS provider fallback on error | Unit | P2 | S | Primary TTS 500; assert fallback provider used |
| ElevenLabs character count tracking | Unit | P1 | S | TTS call with known text; assert character count written to usage ledger |
| Voice cap enforcement | Unit | P1 | S | Ledger at cap; assert TTS call blocked |
| Room voice event routing | Unit | P2 | S | See §9 — same item |

**Existing tests:** `companion/test/` covers companion server units.

---

## 17. Usage, Budgets and Analytics

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Cap enforcement at boundary | Unit | P2 | S | Ledger at cap; assert next turn rejected with correct error |
| Over-cap turn rejection | E2e | P2 | S | Configure cap; run turns until cap; assert 403 on next turn |
| Budget CSV export correctness | Unit | P2 | S | Known fixture usage data; assert CSV columns and values |
| PostHog event allowlist coverage | Unit | P3 | XS | Assert every analytics call uses an allowlisted event name |

**Existing tests:** None confirmed for usage subsystem.

---

## 18. Doctor, Sentinel and Recovery

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Doctor output snapshot | Unit | P2 | S | Run `openmausbot doctor` in fixture; assert known fields in JSON output |
| Sentinel detector accuracy | Unit | P2 | M | Known-bad + known-good fixture DB per detector; assert correct issues found |
| Sentinel false positive rate | Eval | P3 | L | Large sample of real data (anonymised); measure false positive rate |
| Automatic recovery sequence | E2e | P2 | M | Simulate failure condition; assert recovery steps in order |
| Boat recovery sequence | E2e | P2 | M | Simulate Boat API failure; assert BoatRecovery sequence |

**Existing tests:** None confirmed for doctor, sentinel, or recovery.

---

## 19. Desktop Packaging and OS Support

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| macOS version gate | Smoke | P1 | XS | Run packaged app on macOS 14; assert version dialog shown |
| Windows SmartScreen warning display | Manual | P1 | XS | Manual check; document as known until signing added |
| Wayland detection notice | Smoke | P2 | XS | Run on Wayland; assert notice at startup |
| Fedora CI smoke | Smoke | P3 | S | Add Fedora runner to CI matrix |
| Signed binary integrity | Security | P1 | S | macOS: `codesign --verify`; assert valid |

**Existing tests:** `electron/*.node-test.mjs`, `scripts/smoke-*.mjs`, `pnpm test:packaged-server`.

---

## 20. Headless CLI

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| `--help` snapshot per verb | Unit | P3 | S | See §3 |
| Error path coverage | Unit | P2 | S | See §3 |
| `run` command end-to-end | E2e | P2 | S | `openmausbot run` in fixture; assert assignment created and completed |

**Existing tests:** E2e tests cover some CLI verbs via control surface.

---

## 21. Enterprise Features

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| `entitled()` gate unit tests | Unit | P2 | S | Per entitlement: entitled → feature active; non-entitled → degraded/403 |
| Budget cap enforcement | Unit | P1 | S | See §17 — same item |
| Billing CSV correctness | Unit | P2 | S | See §17 — same item |
| SSO SAML round-trip | E2e | P2 | L | Requires SSO implementation (see IMPLEMENTATION_MAP) |

**Existing tests:** None confirmed for enterprise subsystem.

---

## 22. Testing and Evaluation Framework

| Gap | Type | Priority | Effort | Notes |
|-----|------|----------|--------|-------|
| Code coverage reporting | — | P3 | XS | Enable `coverage` in `vitest.config.ts`; track in CI |
| Skill-bench beta benchmarks | Eval | P3 | M | See §14 |
| Tier 3 live eval required secrets | — | P3 | S | Document required env vars; add CI secret provisioning guide |

**Existing tests:** Comprehensive across unit, e2e, and 3-tier eval. Framework itself is well-structured.

---

## Summary Table

| System | Existing tests | Critical gaps | Total new tests needed |
|--------|---------------|---------------|----------------------|
| Frontend | ⚠️ Control surface only | Settings UI, SSE reconnect | ~6 |
| AI Providers | ⚠️ Fake engine only | Per-driver caps, streaming error | ~4 |
| CLI / ACP | ⚠️ Happy paths | --help, error paths | ~3 |
| Credentials | ❌ None | Plaintext exposure, keychain | ~5 |
| Computer Control | ⚠️ Connector tests | Safety floor (P0), macOS gate | ~6 |
| Browser | ❌ None | Google OAuth, panel navigation | ~4 |
| Composio | ⚠️ Broker tests | Token expiry, reconnect | ~4 |
| MCP | ❌ None | 14 tool shapes, auth rejection | ~5 |
| Agent Teams | ⚠️ Single bot | Fan-out, failure handoff | ~4 |
| Task Runtime | ⚠️ Normal dispatch | Timeout, stall, ordering | ~3 |
| Verification | ✅ Good coverage | VM modal, Settings tools | ~2 |
| Permissions | ⚠️ Partial | Windows P0, decision log | ~5 |
| Memory | ⚠️ Dream evals | Cap, redaction, hash | ~4 |
| Skills | ⚠️ Skill-bench (α) | Path traversal, isolation | ~3 |
| Routines | ❌ None | Cron DST, webhook delivery | ~5 |
| Voice | ⚠️ Companion tests | Call state, TTS fallback, cap | ~6 |
| Usage | ❌ None | Cap enforcement, CSV | ~4 |
| Doctor/Sentinel | ❌ None | Doctor snapshot, detector | ~5 |
| Desktop Packaging | ✅ Smoke tests | Version gate, Wayland | ~3 |
| Headless CLI | ⚠️ Control surface | --help, error paths | ~3 |
| Enterprise | ❌ None | Entitlement gates, budget | ~4 |
| Test Framework | ✅ Well-structured | Coverage report | ~1 |

**Estimated new tests: ~94 across all systems**  
**Highest priority (P0/P1): ~20 tests** — Windows safety floor, credential exposure, MCP tool shapes, voice cap, webhook delivery.

---

*End of TEST_GAP_REPORT.md*
