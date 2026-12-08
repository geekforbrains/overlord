# Changelog

All notable changes to Overlord are documented here.

## [0.4.4] - 2026-12-08

### Fixed

- Pin `git` at the stable `PATH` location it was found at (e.g. `/opt/homebrew/bin/git`) instead of its versioned symlink target, so a Homebrew `git` upgrade no longer breaks the background service with "Failed to invoke git" on every sync. A service whose pinned `git` has already been removed now falls back to `PATH`.
- Correct the docs on how `overlord service` recognizes its own service file, and on which `CLAUDE.md` files are left untouched.

## [0.4.3] - 2026-11-11

### Fixed

- Treat project `CLAUDE.md` files that explicitly reference `AGENTS.md` (e.g. `See [AGENTS.md](AGENTS.md)...`) as intentional layered instructions rather than `instructions-conflict` warnings, while still flagging unrelated diverging `CLAUDE.md` files.
- Allow `overlord service install` (and `install.sh` upgrades) to proceed when the fleet has pending non-conflicting sync actions so the newly started watcher immediately reconciles them, blocking only on conflicts or validation errors.

## [0.4.2] - 2026-11-11

### Fixed

- Propagate unambiguous deletion of a previously rendered native custom agent file (`.claude/agents/<name>.md`, `.codex/agents/<name>.toml`, or `agy` `.md`) back to canonical `.agents/overlord/agents/<name>.md` and sibling outputs instead of re-rendering it, while raising `agent-delete-conflict` if canonical or another output was concurrently edited.
- Prune stale project scope entries from `~/.local/state/overlord/state.json` when a project directory is deleted from disk (preserving entries when a configured root is unreadable or unmounted).
- Prune empty `.codex/agents`, `.codex`, `.claude/skills`, `.claude/agents`, `.claude`, and `.agents/agents` skeleton directories when removing the last skill or custom agent from a project scope.
- Stop registering `$HOME`, provider session roots (`~/.claude`, `~/.codex`, `~/.gemini`), and build-heavy project roots with macOS `FSEvents`; watch only dedicated definition directories plus a lightweight 5-second read-only rescan check to eliminate background CPU churn and CoreServices memory bloat.
- Speed up `discover_scopes` by short-circuiting `.agents`/`.claude`/`.codex` checks, deferring `fs::canonicalize` to matched project candidates only, capping walk depth at 4 levels, and discovering nested Git repositories (`depth > 1`) carrying `AGENTS.md` or `CLAUDE.md`.

## [0.4.1] - 2026-11-11

### Fixed

- Run `launchctl enable` before `launchctl bootstrap` during `overlord service install` on macOS so LaunchAgents previously disabled by `service uninstall` re-bootstrap cleanly without I/O error 5, and write the `service.json` ownership receipt alongside the generated unit.

## [0.4.0] - 2026-11-11

### Added

- Rewrote Overlord as a single standalone Rust binary (`overlord`) with no Node.js or Python runtime dependency.
- Added prebuilt macOS (`aarch64-apple-darwin`, `x86_64-apple-darwin`) and Linux (`x86_64-unknown-linux-musl`, `aarch64-unknown-linux-musl`) release tarballs with SHA-256 checksums and a direct GitHub installer (`install.sh`).
- Added first-class Google Antigravity CLI (`agy`) support across user and project scopes:
  - User skills symlinked at `${GEMINI_DIR:-~/.gemini}/config/skills/<name>` (`agy` reads `<project>/.agents/skills/<name>/` natively in trusted workspaces).
  - Custom agents rendered and 3-way reconciled at `${GEMINI_DIR:-~/.gemini}/config/agents/<name>.md` and `<project>/.agents/agents/<name>.md` via `targets.agy`, enforcing YAML sequence `tools` and `agy`-compatible frontmatter.
  - User instructions linked at `${GEMINI_DIR:-~/.gemini}/AGENTS.md` (`agy` reads `<project>/AGENTS.md` natively in trusted workspaces).
- Added automatic `AGENTS.md` / `CLAUDE.md` symlink management across user and discovered project scopes (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.gemini/AGENTS.md` -> `../.agents/AGENTS.md`, and `<project>/CLAUDE.md` -> `AGENTS.md`), adopting standalone `CLAUDE.md` files when `AGENTS.md` is absent and preserving delegating `@AGENTS.md` files untouched.

### Changed

- Replaced copied provider skill directories with per-skill symlinks pointing back to each scope's canonical `.agents/skills/<name>/` directory so every skill lives in a single physical folder per scope.
- Automatically converts identical legacy copied skill directories in `.claude/skills/<name>` and `~/.gemini/config/skills/<name>` into symlinks during `overlord sync`, and adopts standalone physical skills created inside provider skill folders into `.agents/skills/<name>/` before linking.
- Preserves Claude-managed `skills/synced/` and `skills/.trash/` storage untouched and leaves foreign third-party symlinks in place with explicit warnings.
- Moved machine-local reconciliation state and singleton locks out of `~/.agents/.git/overlord` into `~/.local/state/overlord/` (or `$XDG_STATE_HOME/overlord/`).
- Included `~/.agents/AGENTS.md` alongside `skills/` and `overlord/` in automatic user-scope Git commits.
- Simplified `overlord service` around pinning the single `overlord` executable rather than separate Node and JS entrypoints; the TypeScript implementation remains archived on the `typescript` branch.

## [0.3.0-beta.1] - 2026-08-12

This is a macOS-first prerelease for broader testing. The launchd path has end-to-end Apple Silicon evidence; real-host systemd, Intel macOS, and actual logout/login or reboot recovery remain explicit beta test targets.

### Added

- Added `overlord watch` as a foreground macOS and Linux auto-sync process with an initial synchronization, exact managed-root watching, a 750 millisecond quiet-period debounce, and a full fleet rescan every 30 seconds.
- Added graceful `SIGINT` and `SIGTERM` shutdown for the foreground watcher.
- Added human-only `overlord service install [--dry-run]`, `service status`, `service logs`, and `service uninstall` commands for a user LaunchAgent on macOS or user systemd unit on Linux.
- Added existing-machine migration and background-service runbooks covering off-fleet backups, legacy configuration, definition audits, baseline-free conflicts, Git review, foreground-to-service handoff, platform paths, runtime pinning, logs, and safe uninstall.
- Added a macOS quick start covering an exact source release, reviewed initialization, LaunchAgent installation, automatic-sync verification, and safe removal.

### Changed

- Kept `--json` as a single-document option for the one-shot commands; `watch --json` is unsupported and no streaming JSON contract was added.
- Made service installation require a clean fleet baseline and print the exact service plan, including its absolute Node and CLI runtime, allowlisted environment, generated definition, state and log paths, and manager commands.
- Added timestamped service-mode watcher output and suppressed healthy no-op periodic scan lines while retaining action, attention, retry, and error reporting.
- Rebuilt service `PATH` deterministically around pinned physical Node and Git executables so transient shell, IDE, and agent-wrapper paths are not captured.
- Made new ownership receipts format version 2 while continuing to verify coherent version 1 installations with their historical renderer and upgrading them on explicit reinstall when stale.
- Set launchd `ExitTimeOut` to 60 seconds, retained systemd `TimeoutStopSec` at 120 seconds, and bounded the transient launchd bootstrap I/O retry to three delayed retries.
- Kept background integration strictly per-user and left Linux linger policy unchanged.
- Made operator-managed retention the explicit macOS log policy for this release and documented that historical log errors do not override a current clean check.
- Added macOS CI alongside Ubuntu for Node.js 22 and 24, and made `npm pack` rebuild ignored production output before packaging.
- Recorded launchd as the end-to-end validated beta path while keeping real-host systemd, Intel macOS, and logout/login or reboot validation as explicit tester targets.

### Safety

- Holds a watcher removal until the same complete removal action remains present after a two-second grace period and a second full synchronization cycle.
- Uses a stable private per-UID lock root below `/tmp`, independent of `TMPDIR`, so foreground, tmux, and service-managed watchers cannot reconcile one home concurrently even when their environments differ.
- Records an ownership receipt and definition digest so install and uninstall refuse unowned, mismatched, or externally modified service files.
- Serializes service lifecycle operations and verifies receipt coherence, file ownership and mode, physical parent chains, manager enablement, and rollback state before trusting or mutating an installation.
- Waits for launchd `bootout` to converge during owned updates and uninstall, retaining the plist and receipt throughout a bounded poll and failing safely if launchd does not settle.
- Makes uninstall remove only the unchanged Overlord-owned manager definition and receipt while preserving definitions, fleet configuration, ledger and Git history, project files, and logs.

## [0.2.0] - 2026-08-11

### Added

- Added `init` to create the user canonical source, its dedicated Git repository, the roots configuration, the bundled workflow skill, and the initial managed commit.
- Added recursive discovery from a small list of configured roots, including definitions located directly in a configured root.
- Added scope-local synchronization for user and project skills and custom agents across canonical, Claude, and Codex locations.
- Added a machine-local reconciliation ledger for tracking additions, edits, deletions, and incompatible concurrent changes from the last successful synchronization.
- Added automatic, fixed-message Git commits for managed changes in `~/.agents` before user provider outputs are updated.
- Added schema-versioned JSON output with explicit actions, diagnostics, conflicts, and commit metadata.

### Changed

- Made each scope's `.agents` directory the durable source after synchronization while still accepting unambiguous edits made in provider-native files.
- Simplified fleet configuration to a single `roots` list with no configuration-version or automatic-migration mechanism.
- Made Codex read skills directly from `.agents/skills`; `.codex/skills` is no longer discovered or synchronized.
- Defined the synchronized skill value as Git-representable file paths, bytes, and executable bits.
- Made clean repeated synchronization leave both Git and reconciliation-ledger state untouched.

### Removed

- Removed adoption, scan-only, persistent-backup, upgrade, and conflict-resolution command flows that were outside the current opinionated model.
- Removed project-level Git management; Overlord never inspects, initializes, stages, commits, or pushes a discovered project's repository.

### Safety

- Rejects symlinks and nested Git metadata in managed definition trees.
- Detects overlapping artifact roots and scope aliases before mutation.
- Preserves unrelated staged content and never pushes the user source repository.
- Stops user provider propagation when the required canonical commit fails.
- Keeps conflicts and invalid definitions visible without choosing a winner.

[Unreleased]: https://github.com/geekforbrains/overlord/compare/v0.4.4...HEAD
[0.4.4]: https://github.com/geekforbrains/overlord/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/geekforbrains/overlord/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/geekforbrains/overlord/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/geekforbrains/overlord/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/geekforbrains/overlord/compare/v0.3.0-beta.1...v0.4.0
[0.3.0-beta.1]: https://github.com/geekforbrains/overlord/compare/v0.2.0...v0.3.0-beta.1
[0.2.0]: https://github.com/geekforbrains/overlord/releases/tag/v0.2.0
