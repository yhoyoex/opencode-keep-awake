# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] - 2026-12-19

### Added

- `graceMs` plugin option to set how long `caffeinate` keeps running after every session is idle (default `120000`; `0` restores the 0.1.0 behaviour).
- Named exports `createKeepAwake`, `DEFAULT_GRACE_MS`, and type `KeepAwakeOptions`.

### Fixed

- The Mac could idle-sleep in the gap between agent steps: `caffeinate` was killed the moment no session was busy and re-created about a second later, too late if macOS had already decided to sleep. It is now released only after the grace period, and work that resumes within it keeps the same `caffeinate` process.

## [0.1.0]

### Added

- Initial release: keep the Mac awake with `caffeinate -i -w <pid>` while any OpenCode session is busy.
