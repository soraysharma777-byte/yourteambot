# OpenMausBot — Bugs and Limitations

**Audit date:** 2026-11-25 | **Version:** 0.1.179

Priority scale:  
**P0** — critical security / data-loss / build-breaking  
**P1** — core functionality broken or unreliable  
**P2** — significant usability or capability gap  
**P3** — minor improvement / polish  

---

## P0 — Critical

### P0-01 · Safety floor absent on Windows
**System:** Permissions / Approval (§12)  
**File:** `server/safety-floor-gate.ts`  
**Evidence:** Code comment: *"not applied on a Windows server yet"*. `safetyFloorOn()` always returns `false` on `win32`.  
**Impact:** Agents running in `full` approval mode on Windows can execute arbitrary shell commands without any policy fence. This is the highest-severity gap — the safety floor is the last guard before unrestricted host command execution.  
**Recommendation:** Implement Windows safety floor using the existing `server/command-allowlist.ts` as a fallback policy, or block `full` mode on Windows until the floor is ported.

---

## P1 — Core Functionality Broken or Unreliable

### P1-01 · `config.json` holds provider keys and MCP header values in plaintext
**System:** API Key / Credential Management (§4), MCP Servers (§8)  
**File:** `config.json` (runtime), `server/vault/vault-store.ts`  
**Evidence:** Documented in README: *"config.json still holds OpenCode provider keys, keys given to one engine, and MCP header values in plaintext"*.  
**Impact:** Any process that can read `config.json` (e.g., malicious npm postinstall, compromised dependency) obtains all provider credentials and MCP bearer tokens.  
**Recommendation:** Encrypt secrets at rest using `electron/secure-credentials.mjs` (OS keychain) for desktop, and document the gap clearly for headless deployments until a solution is in place.

### P1-02 · CLI `openmausbot setup` saves API keys as plaintext
**System:** API Key / Credential Management (§4)  
**File:** `server/cli.ts`  
**Evidence:** Documented: file saved with `0600` on Unix. No equivalent protection on Windows.  
**Impact:** Keys accessible to any process running as the same user; no protection from other users on a shared server.  
**Recommendation:** Use OS keychain on desktop. Document risk explicitly for headless/server deployments.

### P1-03 · Windows screen preview unavailable
**System:** Computer Control (§5)  
**File:** `electron/screen-preview.cjs`, `electron/capabilities.cjs`  
**Evidence:** Capability table in README lists Windows screen preview as "Unavailable". No runtime user-visible warning confirmed.  
**Impact:** Users enabling host computer control on Windows get no visual feedback; agent may try and silently fail.  
**Recommendation:** Surface a clear in-product warning when CUA is activated on Windows. Gate CUA screen preview on capability check with graceful degradation message.

### P1-04 · macOS 15+ required for CUA; app opens silently on older macOS
**System:** Computer Control (§5), Desktop Packaging (§19)  
**File:** `electron/capabilities.cjs`, `electron/cua-connection.cjs`  
**Evidence:** README states macOS 15+ required for ScreenCaptureKit. No confirmed version-gate dialog in code.  
**Impact:** Users on macOS 12–14 can open the app and attempt to use host computer control, receiving no explanation for failure.  
**Recommendation:** Add OS version check at startup; show modal on macOS < 15 explaining CUA requires macOS 15+.

### P1-05 · Windows installer unsigned (SmartScreen warning)
**System:** Desktop Packaging (§19)  
**File:** `electron-builder.yml`  
**Evidence:** Documented in README.  
**Impact:** Users see SmartScreen warning, reducing trust and install rates. Supply-chain risk (unsigned binary easier to tamper with undetected).  
**Recommendation:** Obtain Windows code signing certificate. EV certificate removes SmartScreen warning.

### P1-06 · Google OAuth blocked in embedded browser
**System:** Browser Automation (§6)  
**File:** `electron/browser-pane-*.mjs`, `docs/computer-use-integration.md`  
**Evidence:** Documented: Google blocks OAuth on embedded WebContentsView.  
**Impact:** Any workflow requiring Google sign-in fails silently or with a confusing error when using the default Tier 1 browser.  
**Recommendation:** Detect Google OAuth URLs and open in system browser or Tier 2/3. Surface user-facing instruction.

### P1-07 · No voice spend meter (ElevenLabs bills per character)
**System:** Voice / Phone (§16), Usage / Budgets (§17)  
**File:** `server/tts/elevenlabs/`, `server/usage-ledger.ts`  
**Evidence:** Confirmed absent in audit; `docs/voice-mode.md` does not mention spend tracking.  
**Impact:** ElevenLabs usage is unbounded; users can unknowingly accumulate large bills.  
**Recommendation:** Track character count per TTS call in `server/usage-ledger.ts`; display voice spend in the usage UI; support a per-bot voice cap.

### P1-08 · No voice barge-in (half-duplex)
**System:** Voice / Phone (§16)  
**File:** `server/live-call.ts`, `docs/voice-mode.md`  
**Evidence:** Documented as half-duplex by design; full-duplex noted as "real follow-up".  
**Impact:** User cannot interrupt agent mid-speech; degrades conversational feel.  
**Recommendation:** Implement barge-in detection (VAD) and OpenAI Realtime's cancellation API for live calls.

### P1-09 · Live call not tested end-to-end on Cloud
**System:** Voice / Phone (§16)  
**File:** `server/live-call.ts`, `docs/voice-mode.md`  
**Evidence:** `docs/voice-mode.md`: *"no Live call has been made end to end on a real Cloud yet"*.  
**Impact:** Cloud live call is unverified; could fail silently in production.  
**Recommendation:** Add Cloud live call integration test before promoting to GA. Gate the feature in UI with a beta label.

### P1-10 · Webhook receiver not always-on (machine must be on)
**System:** Routines / Scheduling (§15)  
**File:** `server/webhooks.ts`  
**Evidence:** README Status section: "Webhook triggers use local receiver, not always-on hosted relay."  
**Impact:** Webhooks from external services fail when user's machine is off or sleeping.  
**Recommendation:** Build or integrate the hosted relay (noted as planned). Until then, document limitation prominently in webhook setup UI.

### P1-11 · Old memory API `PUT /api/bots/:id/memory` has no hash check
**System:** Memory (§13)  
**File:** `server/memory-*.ts`  
**Evidence:** Documented as deprecated one-release grace period with no hash check.  
**Impact:** Concurrent writes can silently overwrite memory without conflict detection.  
**Recommendation:** Remove deprecated endpoint on schedule; ensure new endpoint enforces hash/ETag.

### P1-12 · No cron schedule accuracy test
**System:** Routines / Scheduling (§15)  
**File:** `server/app-triggers.ts`  
**Evidence:** No test file found for routines subsystem.  
**Impact:** Cron schedule bugs (off-by-one timezone, DST handling) go undetected.  
**Recommendation:** Add unit test for `croner` integration covering DST boundaries and skip-when-busy guard.

---

## P2 — Significant Usability or Capability Gap

### P2-01 · Ubuntu Wayland local control disabled
**System:** Computer Control (§5)  
**File:** `server/safety-floor-gate.ts`, `electron/cua-connection.cjs`  
**Evidence:** Code comment and README: "Ubuntu Wayland: local control disabled". Tracking issue #345.  
**Impact:** Wayland users on Ubuntu cannot use host computer control. Growing default on modern Ubuntu.  
**Recommendation:** Track issue #345. Add Xorg fallback detection; show user-visible message if Wayland is detected.

### P2-02 · Helper model has no Settings screen
**System:** AI Provider Integrations (§2)  
**Evidence:** Confirmed in audit — only `config.json` or env var.  
**Impact:** Users must hand-edit `config.json` to change the helper model.  
**Recommendation:** Add helper model selector to Settings UI.

### P2-03 · Rooms don't speak
**System:** Agent Teams (§9), Voice / Phone (§16)  
**File:** `server/room-*.ts`, `server/tts/`  
**Evidence:** `docs/voice-mode.md`: "Rooms don't speak yet."  
**Impact:** Multi-agent rooms cannot use TTS output; voice is per-bot only.  
**Recommendation:** Route room SSE speech events through the same TTS pipeline as single-bot turns.

### P2-04 · Sentinel stages 2–6 not built
**System:** Doctor / Sentinel / Recovery (§18)  
**File:** `server/sentinel/`  
**Evidence:** `docs/sentinel.md` 6-stage roadmap; stages 2–6 documented as not yet built.  
**Impact:** Sentinel is a detector only; no in-app health display, no regression evals, no autonomous fixer.  
**Recommendation:** Prioritise stage 2 (health in app) as it surfaces sentinel findings to users.

### P2-05 · SSO enterprise feature not shipped
**System:** Enterprise (§21)  
**File:** `enterprise/FEATURES`  
**Evidence:** Listed as planned in `enterprise/FEATURES`.  
**Impact:** Enterprise customers cannot use SSO (SAML/OIDC).  
**Recommendation:** Implement SSO using a standard library (passport-saml, openid-client) gated behind `entitled('sso')`.

### P2-06 · Settings UI not driveable by control surface
**System:** Task Verification (§11), Frontend (§1)  
**File:** `scripts/control-omb.ts`, `src/components/`  
**Evidence:** Confirmed in audit — no MCP tool exposes Settings state.  
**Impact:** Settings-related regressions are not caught by automated e2e tests.  
**Recommendation:** Expose key Settings state via control surface MCP tools; add e2e assertions.

### P2-07 · VM modal not provable by harness
**System:** Task Verification (§11), Computer Control (§5)  
**Evidence:** Control surface has no VM modal tool.  
**Impact:** VM setup and configuration UI regressions untested.  
**Recommendation:** Add control surface tool for VM modal state inspection.

### P2-08 · `--add-dir` path traversal not formally tested
**System:** Skills (§14)  
**File:** `server/agents-skills.ts`  
**Evidence:** No test found for path escape from skill directory.  
**Impact:** A malicious skill package could traverse outside its declared directory.  
**Recommendation:** Add unit test asserting paths outside skill dir are rejected.

### P2-09 · No credential rotation or expiry tracking
**System:** API Key / Credential Management (§4)  
**Evidence:** No rotation or expiry logic found.  
**Impact:** Expired or rotated keys cause silent failures.  
**Recommendation:** Track key creation date; warn when approaching common expiry windows (90 days). Support re-auth flow.

### P2-10 · No audit log of credential access
**System:** API Key / Credential Management (§4)  
**Evidence:** No credential access log found.  
**Impact:** Cannot detect or investigate credential misuse.  
**Recommendation:** Log (without values) each key read event: timestamp, engine, bot, action.

### P2-11 · Windows native on-device dictation unavailable
**System:** Voice / Phone (§16)  
**File:** `server/tts/`, `docs/voice-mode.md`  
**Evidence:** Documented: Fish Audio STT used on Windows/Linux.  
**Impact:** Windows users incur Fish Audio API costs for dictation; no offline fallback.  
**Recommendation:** Investigate Windows Speech Recognition API (available via Electron) as free on-device alternative.

### P2-12 · Take-turns calls have no automated test
**System:** Voice / Phone (§16)  
**File:** `server/live-call.ts`  
**Evidence:** Requires microphone + global shortcut; not in any test suite.  
**Impact:** Regressions in call setup/teardown go undetected.  
**Recommendation:** Add fixture-based unit test for call session state machine (mock microphone).

### P2-13 · Boat recovery not tested end-to-end
**System:** Computer Control (§5)  
**File:** `server/boat-recovery.ts`  
**Evidence:** No e2e test for BoatRecovery found.  
**Impact:** Cloud VM recovery path could be broken without detection.  
**Recommendation:** Add e2e fixture with simulated Boat API failure + recovery assertion.

### P2-14 · Composio OAuth revocation / token expiry not tested
**System:** Connected Apps (§7)  
**File:** `server/composio.ts`  
**Evidence:** No test found for token expiry or revocation.  
**Impact:** Expired OAuth tokens cause silent or confusing failures.  
**Recommendation:** Add unit test for token expiry handling; add retry-with-refresh logic.

### P2-15 · Enterprise entitlement gates have no test
**System:** Enterprise (§21)  
**File:** `server/enterprise.ts`  
**Evidence:** No test file found for `entitled()`.  
**Impact:** Entitlement bypass or breakage goes undetected.  
**Recommendation:** Add unit tests for entitled/non-entitled behaviour for each of the 4 entitlements.

---

## P3 — Minor Improvements

### P3-01 · `--help` completeness per CLI subcommand not verified
**System:** Headless CLI (§20)  
**File:** `server/cli.ts`  
**Evidence:** Docs list all verbs; `--help` output not tested.  
**Recommendation:** Add a snapshot test of `--help` output for each verb.

### P3-02 · Skill-bench is alpha
**System:** Testing / Evals (§22)  
**File:** `evals/skill-bench/`  
**Evidence:** Marked alpha in evals README.  
**Recommendation:** Promote to beta with at least 3 reference skill benchmarks.

### P3-03 · Fedora .rpm is community-supported only
**System:** Desktop Packaging (§19)  
**File:** `electron-builder.yml`  
**Evidence:** README notes community-supported.  
**Recommendation:** Add Fedora to CI smoke test matrix when resources allow.

### P3-04 · No voice barge-in (half-duplex) — user experience
**System:** Voice / Phone (§16)  
*(Also listed as P1-08 for core functionality; P3 for UX polish perspective.)*  
**Recommendation:** Interim: add visual "mute agent" button during TTS playback as a workaround until full barge-in is implemented.

### P3-05 · No per-driver capability flag unit tests
**System:** AI Provider Integrations (§2)  
**File:** `server/contracts.ts`  
**Evidence:** Capability flags gate vision, streaming, computer use — correctness not tested per driver.  
**Recommendation:** Add a unit test per driver asserting declared capability flags match driver behaviour.

### P3-06 · Localization incomplete (English + pt-BR only)
**System:** Chat / Frontend (§1)  
**File:** `src/locales/`  
**Evidence:** Only two locales confirmed.  
**Recommendation:** Add locale contribution guide; track missing keys.

### P3-07 · Memory secret redaction uses pattern matching only
**System:** Memory (§13)  
**File:** `server/memory-*.ts`  
**Evidence:** Pattern-based; adversarial injection not tested.  
**Recommendation:** Add fuzz test for redaction; consider entropy-based detection for unrecognised secrets.

### P3-08 · Chrome extension (Tier 2 browser) not audited
**System:** Browser Automation (§6)  
**Evidence:** Extension code not inspected in this audit.  
**Recommendation:** Conduct a targeted security review of the Chrome extension's content-script permissions.

---

*End of BUGS_AND_LIMITATIONS.md*
