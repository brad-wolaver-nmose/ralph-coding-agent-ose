# Changelog

All notable changes to Ralph are documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.0] - 2026-03-01

### Fixed
- **Task detection false positives:** grep pattern matched `- [ ] ` substrings inside completed `[x]` task descriptions, causing "phantom tasks" — Ralph would repeatedly attempt already-completed work and waste iterations. Pattern now anchored to line start (`^\s*- \[ \]`).
- **Task count accuracy:** `count_remaining_tasks()` and `count_completed_tasks()` used the same unanchored pattern, inflating counts. Both now use anchored patterns.

### Changed
- **Progress file context depth:** Increased from 20 lines to 100 lines. Each Claude invocation now sees ~25-33 iterations of history (up from ~5-7), giving it enough context to avoid repeating failed approaches after rate-limit pauses or retries. Adds ~4-5KB to the prompt — negligible vs. the context window.

## [1.0.0] - 2026-02-27

Initial public release.

### Added
- Autonomous coding agent loop (`ralph.sh`)
- `/prd_create` slash command for interactive PRD generation
- `/code_review` slash command for systematic code review
- Auto-detection of test frameworks
- Rate limit detection with automatic pause/resume
- `--model` flag for model selection
- Git-based rollback on task failure
