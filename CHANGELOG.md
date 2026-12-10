# Changelog

## 0.6.1 - 2026-12-10

- Verified compatibility with **OpenCode Desktop 2.5.1** and **OMO-slim 3.0.9**
- Panel `/health`, `/api/state`, `/api/models`, `/api/session-detail` and model test pass on 2.5.1; OMO-slim health check, 10-agent registration and marketplace agents are intact; `doctor.ps1` is fully green
- No kit config or code changes were needed: 2.4.6/2.5.0/2.5.1 add media and attachment recovery, MCP connection pooling, Code Mode `classify` and session interrupt access, artifact providers, Copilot Auto tiers, server-wide Home search, model-picker sync and revert fixes
- OpenCode 2.5.0 makes the `plugin.use` policy stricter for Git/URL sources; the kit uses a pinned npm plugin and does not configure that policy
- Updated the tested-version documentation and release/verify examples to 0.6.1

## 0.6.0 - 2026-12-07

- Updated to **OMO-slim 3.0.9**, which requires **OpenCode 2.4.3+**
- Verified the OMO-slim 3.0.9 plugin and health check on OpenCode 2.4.5; updated the schema URL, plugin pin, doctor checks and CI checks
- OMO-slim 3.0.9 preserves native prompts, loads Council seats on demand, adds `freshForIndependentWork` and `autoinvoke_skills`, updates sidebar colors and Herdr/Rex multiplexer support, and fixes the Bun-global config hook on non-Bun hosts
- The default OMO config no longer references the optional marketplace reviewer squad (Arbiter, Paladin, Proctor, Hunter). A fresh install therefore cannot fail agent registration when those packages are not installed
- `install.ps1` and `scripts/install-config.mjs` now preserve an existing marketplace activation when rewriting the OMO config; README documents the one-time marketplace install/enable commands
- OpenCode 2.4.4/2.4.5 compatibility: MCP reconnect resilience, clean interrupted-stream handling, queued prompt and parent-wake fixes, last-session model fallback, the new question UI, automation "Run now", and subagent cost totals
- Updated the tested-version documentation and release/verify examples to 0.6.0

## 0.5.3 - 2026-11-30

- Verified compatibility with **OpenCode Desktop 2.4.3**
- Panel `/health`, `/api/state`, `/api/models`, `/api/session-detail`, model test and retry pass on 2.4.3; OMO-slim 3.0.8 health check passes and `doctor.ps1` is fully green
- No config or code changes were needed: 2.4.3 adds the Desktop Automations view, 11 new themes with WCAG 2.2 contrast, OpenMono as the default mono font, a keep-running-in-background notice, markdown agent `name` frontmatter, Code Mode `agent()`/`llm()` and MCP/ACP fixes
- OpenCode now gzip-compresses request bodies sent to its endpoints; the panel's prompt and retry POST paths were explicitly verified against 2.4.3
- Plugin `session.update` now respects the `archived` field, and subagent cost totals are fixed; both improve OMO-slim's native lifecycle integration
- Updated the tested-version documentation and release/verify examples to 0.5.3

## 0.5.2 - 2026-11-26

- Verified compatibility with **OpenCode Desktop 2.4.2**
- Panel `/health`, `/api/state`, `/api/models`, `/api/session-detail` and model test pass on 2.4.2; OMO-slim 3.0.8 health check passes and `doctor.ps1` is fully green
- No config or code changes were needed: 2.4.2 is a feature/fix release with GPT-6.2 prompts, OpenCode Go onboarding, Esc-to-edit, site-scoped web-fetch approvals, automation failure handling, archived-session sends, Plan mode prompt rules and Code Mode image/video tools
- OpenCode 2.4.2 moves subagents with their parent session and shows the parent's side-panel tabs in subagent sessions; the panel's session-tree tracking remains compatible
- Promise plugin API calls now honor abort signals, which benefits OMO-slim's native subagent lifecycle
- Updated the tested-version documentation and release/verify examples to 0.5.2

## 0.5.1 - 2026-11-25

- Verified compatibility with **OpenCode Desktop 2.4.1**
- Panel `/health`, `/api/state`, `/api/models`, `/api/session-detail` and model test pass on 2.4.1; OMO-slim 3.0.8 health check passes and `doctor.ps1` is fully green
- No config or code changes were needed: 2.4.1 is a patch release with macOS 12 SQLite, config-only provider model visibility, `/btw` unread state, model speed tiers, focus/Tab navigation and plugin automation fixes
- OpenCode 2.4.1 also improves finished subagent handling in the Rust CLI; the kit keeps `oh-my-opencode-slim@3.0.8` as the tested plugin
- Updated the tested-version documentation and release/verify examples to 0.5.1

## 0.5.0 - 2026-11-23

- Updated to **OMO-slim 3.0.8**, which requires OpenCode 2.3+ and uses the native subagent lifecycle
- Migrated the OMO config to 3.0.8: `backgroundJobs.mode: "native"`; removed the retired `concurrency`, `wallClockTimeoutMs` and `sameProviderPolicy` keys
- Updated the OMO schema URL, plugin pin, doctor checks and CI checks to 3.0.8
- Verified compatibility with **OpenCode Desktop 2.4.0**: panel state, models, session detail, model test, retry and interrupt pass; OMO health check passes
- OMO-slim 3.0.8 brings native child task state, task_report wakeups, kill-all subagent handling and the stale-sidebar fixes
- Documented the 2.4.0 built-in browser, automations and the removed 3.0.8 background-job settings

## 0.4.19 - 2026-11-18

- Verified compatibility with OpenCode Desktop 2.3.2: panel state, models, session detail, model test, retry and interrupt all pass; OMO-slim health check passes
- Updated the tested-version documentation to OpenCode Desktop 2.3.2
- The live OMO config now uses `backgroundJobs.wallClockTimeoutMs: 0` (the kit default) instead of the old 30-minute deadline
- The live panel uses a 5-minute stuck threshold with auto-recover enabled
- OMO-slim 3.0.7 remains the latest npm/GitHub release; the upstream V2 fixes are on master but not yet published

## 0.4.18 - 2026-11-13

- Background subagent tasks are now tracked through `state.metadata.sessionID`; the panel uses the child session's outcome and last update for status and stuck detection
- **Kurtar** now appears on errored tasks and on tasks whose parent session is `interrupted`, not only on stuck tasks
- Interrupted-parent tasks show **iptal** instead of a misleading **çalışıyor**
- This fixes the exploration-freeze case where the parent session was interrupted but its subagent cards stayed in a running-looking state

## 0.4.17 - 2026-11-13

- Added **Otomatik kurtar**: when a subagent stays stuck for the configured threshold, the panel interrupts it and retries it once
- Added a manual **Kurtar** button to stuck task cards, stuck agent cards and the session detail dialog
- Added 2-minute and 5-minute stuck-threshold options
- Auto-recover runs only while the panel page is open and never deletes files or boards
- The live panel was switched to a 5-minute threshold with auto-recover enabled as a practical exploration-stall workaround

## 0.4.16 - 2026-11-13

- The kit no longer sets a 30-minute `backgroundJobs.wallClockTimeoutMs`; it now uses OMO's default `0` (disabled) so long background subagents are not aborted automatically
- Panel stuck detection now requires both the tool start and the last session/message activity to be older than the configured threshold
- The stuck-card label uses the configured threshold instead of a hardcoded 15 minutes
- Added subagent troubleshooting for OMO #1877 (stale spinner), OpenCode #61413 (`Step interrupted` on parent shutdown) and OpenCode stream-stall issues #53747/#59565/#57127

## 0.4.15 - 2026-11-13

- Added panel-wide appearance settings: theme (dark/light/system), density (comfortable/compact), accent color (gold/blue/green/purple) and reduced motion
- Refactored the panel CSS to design tokens, including a full light theme and focus-visible styles
- Appearance is stored in `localStorage` only; it does not call the server or change OpenCode config
- Added an early theme script to avoid a flash of the wrong theme on reload
- Lighthouse: accessibility 1.0, best practices 1.0, SEO 1.0

## 0.4.14 - 2026-11-13

- Added `install.ps1 -KeepBackups N` and `update.ps1 -KeepBackups N` to prune old `*-orchestrator-kit` backups while keeping the newest N
- `/api/diagnostic` now requires `X-Panel-Token`; the panel and `agent-board/diagnostic.ps1` send it automatically
- Added a Turkish signing guide at `docs/signing.tr.md`
- Added `.gitattributes` so shell scripts stay LF on Windows checkouts
- Added `scripts/test-linux.sh`; CI now runs install, panel health and uninstall/purge on Linux
- Fixed `uninstall.sh` so `pgrep` only matches the actual `node .../server.mjs` process

## 0.4.13 - 2026-11-13

- Panel retries a failed default-model lookup after 2 seconds instead of caching the failure for 10 seconds
- This removes most false "no model selected" banners during OpenCode startup

## 0.4.12 - 2026-11-13

- Added a generated multi-size launcher icon (`launcher/icon.ico`) and `scripts/build-icon.ps1`
- `scripts/build-launcher.ps1` now embeds the icon in `OpenCodeOrchestratorKit.exe`
- The Release workflow now runs on `v*` tag pushes: it skips if the release already exists, otherwise it builds and publishes (signing secrets required)
- `release.ps1` uses `--verify-tag` when the tag already exists and `--target` when it creates the tag
- Release verification now checks the icon and icon builder in the ZIP

## 0.4.11 - 2026-11-13

- Board Guard now canonicalizes the target path before `path.relative`, fixing false denials for board files under `boards/*.md` on Windows short paths
- 0.4.10 fixed `current.md` comparisons; 0.4.11 fixes all board comparisons
- Board Guard tests cover the Windows short-path case in CI

## 0.4.10 - 2026-11-13

- Board Guard now canonicalizes Windows short/long paths before board comparisons, preventing false isolation denials in worktrees and CI
- The Board Guard test now covers the Windows short-path case that failed in the 0.4.9 Windows CI run
- Fixed the Windows CI failure from 0.4.9; the Linux installer job remains green

## 0.4.9 - 2026-11-13

- `update.ps1 -CheckOnly` checks the latest or a specific release without downloading or installing
- Added `doctor.sh` and `uninstall.sh` for macOS/Linux, including `--config-dir`, `--dry-run` and `--purge`
- `install.sh` now checks the Node.js major version and points to `doctor.sh`/`uninstall.sh`
- Added `scripts/test-board-guard.mjs` for board isolation, worktree and agent-permission rules
- CI now runs Board Guard tests and a Linux shell/installer smoke test
- Documented the new cross-platform and updater options

## 0.4.8 - 2026-11-13

- `update.ps1` now refuses a release that has no `.sha256` asset or an invalid checksum file; SHA256 verification is mandatory
- `scripts/release.ps1` now checks the committed `HEAD:VERSION`, rejects a dirty tree before building, and pins the GitHub release tag to the exact commit
- Documented the stricter update and release integrity rules

## 0.4.7 - 2026-11-13

- Diagnostic bundles now recursively redact secret-like keys and values from config summaries, profiles and guard logs
- Added `scripts/test-panel.mjs` to verify panel token enforcement, origin checks, asset traversal protection and diagnostic redaction
- CI now runs the panel API tests

## 0.4.6 - 2026-11-13

- `update.ps1` now accepts `-Version` for installing or rolling back to a specific release
- The updater verifies that the release tag, asset name, ZIP `VERSION` and panel `VERSION` all match before installing
- Added `scripts/verify-release.ps1` to verify local or online release assets, SHA256, versions, required files, launcher signature and manifests
- CI now runs the release verifier after building the package
- Documented release verification in `README.md` and `docs/signing.md`

## 0.4.5 - 2026-11-13

- `scripts/sign.ps1` now supports certificate thumbprints and PFX files, verifies the signer, and can accept self-signed test signatures with `-AllowUntrusted`
- `scripts/release.ps1` can sign the launcher during a release and rejects a `-Version` that does not match `VERSION`
- Added an end-to-end code-signing smoke test to CI
- Added the optional `Release` GitHub Actions workflow for signed builds using `WINDOWS_CERT_PFX_BASE64` and `WINDOWS_CERT_PASSWORD`
- Added `docs/signing.md` with certificate, PFX, secret, verification and Winget submission steps
- `update.cmd` and `update.ps1` remain SHA256-verified; `VERSION` and the launcher version stay in sync

## 0.4.4 - 2026-11-13

- Launcher file version now follows `VERSION` automatically
- Fixed the GUI installer argument variable to avoid PowerShell's automatic `$args`
- Re-verified OpenCode Desktop 2.3.0 and OMO-slim 3.0.7 compatibility

## 0.4.3 - 2026-11-13

- Added `OpenCodeOrchestratorKit.exe`, a .NET Framework WinExe launcher for the GUI installer
- Added `update.cmd` / `update.ps1` with GitHub latest-release download, SHA256 verification and safe reinstall
- Added `scripts/build-launcher.ps1` and `scripts/sign.ps1` for build and code-signing workflows
- Scoop and Winget manifests now target the EXE launcher; `winget validate` passes
- Verified compatibility with OpenCode Desktop 2.3.0 and OMO-slim 3.0.7
- Updated docs to state OpenCode Desktop 2.3.x is the tested version
- CI now builds the launcher, validates the Winget manifest and parses the updater/signing scripts

## 0.4.2 - 2026-11-13

- Added opt-in auto-retry after auto-stop: one retry prompt 30 seconds later, once per stuck session

## 0.4.1 - 2026-11-13

- Session detail now fetches child sessions directly from OpenCode, so the lineage tree is complete even when the project session list is truncated

## 0.4.0 - 2026-11-13

- Added panel version display and GitHub release update check
- Added a per-process panel token for all write endpoints
- Added a live model health test (temporary session, tiny prompt, automatic cleanup)
- Added primary + fallback model chains per agent
- Added `session` / `opencode-go` preset switching from the dashboard
- Added per-project OMO profiles written to `<project>/.opencode/oh-my-opencode-slim.json`
- Added configurable stuck threshold, opt-in auto-stop and Web Notifications
- Added session detail live refresh, tool filter, copy error, lineage tree and retry
- Added agent analytics, Board Guard log viewer and board archive button
- Added a redacted diagnostic JSON endpoint and ZIP script
- Added a WinForms installer GUI with searchable model selection
- Added a macOS/Linux `install.sh` installer and config merge helper
- Added `scripts/release.ps1`, SHA256 checksums, Scoop manifest and Winget template
- Added GitHub Actions CI for syntax, installer, config merge and server smoke tests
- Documented the Winget signing limitation and the macOS/Linux experimental status

## 0.3.0 - 2026-11-12

- Added model selection to the installer: lists models from the running OpenCode service, preserves the current model, supports `-NoModelPrompt` and `-Model "provider/model"`
- Added a first-run warning when no default model is selected
- Added a dashboard **Modeller** dialog for per-agent model profiles with a timestamped config backup
- The model list is sanitized; provider API keys and settings never reach the browser
- Added a dashboard **Detay** dialog with recent tool calls, errors, model, tokens and cost
- Added secret redaction to the session detail output
- `doctor.cmd` now checks the default model and reports `Varsayilan model`

## 0.2.0 - 2026-11-12

- Removed the OpenCode Go requirement
- The kit no longer pins a model in `opencode.json`
- Added a model-agnostic `session` preset that inherits the model selected in OpenCode
- Kept the tested `opencode-go` preset as an optional alternative
- The installer preserves the user's selected model
- `doctor.cmd` accepts both `session` and `opencode-go` presets
- Documented per-agent model overrides and the Observer vision requirement

## 0.1.5 - 2026-11-12

- Added a **Durdur** button to stuck session and subagent-task cards
- The button asks for confirmation and calls OpenCode's session interrupt
- Server-side guard: only active sessions with a running subagent task can be interrupted
- Same-origin check on `POST /api/interrupt`
- Documented that a stopped fixer may leave uncommitted changes; check `git status` before retrying

## 0.1.4 - 2026-11-12

- Hide the legacy `current.md` board when it is only an index without a task table

## 0.1.3 - 2026-11-12

- Added **Alt Görevler** to the dashboard: running `subagent`/`task` tool calls are shown even when no child session exists
- Added a **takıldı?** state for sessions and subagent tasks with no update for 15 minutes
- Added a stuck count to the header and project selector
- The active filter now keeps stale active sessions and sessions with running subagent tasks visible
- Child and worktree sessions are attached to their parent project
- Added `backgroundJobs.wallClockTimeoutMs: 1800000` to the OMO-slim config as a 30-minute safety net
- Documented the native background-subagent hang and the dashboard warning path

## 0.1.2 - 2026-11-12

- Made the installer safe to re-run
- Stop the dashboard before replacing its files
- Stage and validate the dashboard before swapping it in
- Preserve the existing `guard.log`
- Back up the current dashboard directory
- Keep the current dashboard intact if staging fails
- Added a README section explaining safe re-installation

## 0.1.1 - 2026-11-12

- Rewrote the main README for a global English-speaking audience
- Documented the installation order: OpenCode Desktop -> provider login -> Node.js -> kit
- Clarified that the kit configures OMO-slim automatically; no manual OMO-slim install is required
- Added the project motivation: OMO-slim has no first-class project-aware Desktop dashboard
- Added a Turkish quick-reference section
- Added SECURITY.md and CONTRIBUTING.md
- Removed a personal Windows path from the dashboard README

## 0.1.0 - 2026-11-12

- Windows one-click installer (`install.cmd`)
- OpenCode + OMO-slim 3.0.7 config bootstrap
- Global `AGENTS.md` and orchestrator policy
- Board guard OpenCode V2 plugin
- Ajan Panosu local dashboard with avatars, sessions, boards, tokens and cost
- Startup and desktop shortcuts
- `doctor.cmd` diagnostics
- `uninstall.cmd` shortcut/process cleanup
