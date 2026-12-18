# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- 「顺耳延伸」 recommendations are now rendered as cards with album artwork; clicking a card opens the matched song or album in the Music app, falling back to Apple Music search when no reliable match is found.

### Changed

- The liner-notes prompt now asks the model to output recommendations as a JSON code block and to keep original names for artists, songs, and albums.
- Recommendation lookups and artwork lookups share one iTunes Search API rate-limit cooldown.

## [0.0.1] - 2026-12-17

### Added

- Lightweight macOS menu bar app (`LSUIElement`) that tracks Apple Music playback via `com.apple.Music.playerInfo` without launching Apple Music when it is closed.
- On-demand streaming liner-notes generation with local persistence (`~/Library/Application Support/Gatefold/cache.json`).
- Multiple custom API gateways with per-gateway Keychain isolation (`com.wenhaiz.app.Gatefold`), supporting both OpenAI-compatible (`/v1/chat/completions`) and Anthropic (`/v1/messages`) protocols, optional API keys for local/unauthenticated gateways (such as Magpie), and `/v1/models` fetching with manual model input fallback.
- Local CLI provider supporting installed `claude` (Claude Code), `codex` (Codex CLI), and `agy` (Antigravity CLI) binaries with auto-detection, custom executable path, model override, and streaming output.
- Album artwork resolver with Apple Music local extraction, iTunes Search API fallback, and memory/disk LRU caching.
- Developer ID signed and Apple notarized universal macOS release builds (`arm64` + `x86_64`) with automatic and manual GitHub Releases update checker.

[Unreleased]: https://github.com/wenhaiz/Gatefold-releases/releases
[0.0.1]: https://github.com/wenhaiz/Gatefold-releases/releases/tag/v0.0.1
