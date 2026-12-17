# Changelog

All notable changes to this project follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and [Semantic Versioning](https://semver.org/).

## [2.2.0] - 2026-12-17

### Added
- **Execution.** Each invocation now runs Plan → Sign-off → Execution. After you reply
  "proceed", the agent implements the uplift on a `jfmsu/uplift-<task>` branch, dispatches
  subagents for independent parts, runs your existing tests, and commits. It never pushes or
  merges.

## [2.1.0] - 2026-12-15

### Changed
- **Opt-in invocation.** JFMSU now runs only when you summon it (`/jfmsu`, or by naming it).
  It no longer activates automatically on every task.
- The `SessionStart` hook now registers the command instead of forcing the doctrine on.
- First activation opens with the engagement banner.

## [2.0.1] - 2026-12-15

### Fixed
- The `SessionStart` hook now also runs after `/clear` and after compaction.

## [2.0.0] - 2026-12-01

### Added
- Directive area 10: plans and reviews.
- Cursor rule with `alwaysApply: true`, Codex plugin manifest, Gemini CLI extension.
- Reference topology for the "save a note" feature.

### Changed
- **Breaking:** the interchange envelope moves to `urn:enterprise:envelope:v2`.
- Year-partitioned tables now use `UNION ALL` views by default.

## [1.4.0] - 2026-10-20

### Added
- Justification lexicon.
- Self-check list at the end of the doctrine.

## [1.0.0] - 2026-09-02

### Added
- First public release: data layer, interchange, and architecture directives.
