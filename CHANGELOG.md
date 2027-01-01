# Changelog

All notable changes to this fork (the `custom` branch and its own
feature branches) are documented here, on top of whatever changes
come from upstream `tgrosinger/leader-hotkeys-obsidian`.

Versions are date-based (`YYYY-MM-DD`), assigned each time a tag is cut
and a release asset is built — not semantic versioning.

## [Unreleased]

### Added

- **Escape now aborts an in-progress leader sequence.** Previously, a stray Escape mid-sequence was evaluated against the trie like any other keypress, with no explicit way to back out once a sequence had started.
- **macOS: the active input source is temporarily overridden to a plain ASCII layout while a leader sequence is in progress.** Avoids a key like `w` in `Ctrl-m w` getting composed by an active Japanese IME instead of reaching the matched command. Requires the [macism](https://github.com/laishulu/macism) CLI; silently does nothing if it isn't installed, on a different OS, or on mobile.

### Fixed

- **A leader sequence now works inside a popout window ("Open in new window"), not just the main window.** The keydown listener was only ever registered on the main window's own `document`, so a popout's keydowns never reached it; it's now registered again for every popout as it opens.
