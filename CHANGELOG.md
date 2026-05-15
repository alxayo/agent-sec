# Changelog

All notable changes to AgentSec will be documented in this file.

## [0.1.3] - 2026-05-15

### Breaking Changes

- **Default model changed** from `gpt-5` to `claude-haiku-4.5` across all packages (core, CLI, VS Code extension). Users relying on the `gpt-5` default must update their `agentsec.yaml` or `--model` flag if they wish to use a different model.

### Fixed

- **SDK 0.3.0 compatibility** — Updated import paths for `github-copilot-sdk` 0.3.0 which reorganized module exports:
  - `PermissionRequestResult` moved from `copilot` to `copilot.session`
  - `SessionEventType` moved from `copilot.session` to `copilot.generated.session_events`
  - Without this fix, all scans failed with `ImportError` at startup.

- **Tool permission denied errors** — Fixed `_auto_approve_permissions` handler returning invalid `kind="approved"` value. SDK 0.3.0 only accepts `'approve-once'`, `'reject'`, `'user-not-available'`, or `'no-result'`. The invalid value was silently treated as `'user-not-available'` (deny), causing every scanner tool call (`bash`, `view`, `skill`) to be blocked with "Permission denied and could not request permission from user".

- **Session working directory** — Added `working_directory` parameter to all `create_session()` calls (main scan session, parallel sub-agent sessions, LLM analysis session, synthesis session) so the Copilot CLI knows which directory the session is authorized to operate in.

### Changed

- **VS Code extension** — Updated default model setting from `gpt-5` to `claude-haiku-4.5` in both `package.json` configuration schema and `config.ts` runtime fallback.
- **Version bump** — All packages bumped from 0.1.2 to 0.1.3 (core, CLI, VS Code extension).

## [0.1.2] - Previous Release

- Initial parallel scanning orchestrator
- Multi-phase scan (sub-agents → LLM analysis → synthesis)
- Activity-based session wait with nudge/abort
- Progress tracking with CLI display
- VS Code extension with chat participant and dashboard
