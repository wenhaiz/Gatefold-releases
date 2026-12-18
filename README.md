# Gatefold

[![Release](https://img.shields.io/github/v/release/wenhaiz/Gatefold-releases)](https://github.com/wenhaiz/Gatefold-releases/releases)
[![Platform](https://img.shields.io/badge/platform-macOS%2014%2B-lightgrey)](https://www.apple.com/macos/)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-lightgrey)](LICENSE)

English | [简体中文](README.zh-CN.md)

A lightweight macOS menu bar app that tracks what you are playing in Apple Music and generates streaming, liner-notes-style song background guides on demand—with local caching and zero external Swift dependencies.

## Features

- **Unobtrusive live tracking**: Listens to macOS `com.apple.Music.playerInfo` notifications and Apple Music process state. Never launches Apple Music when it is closed.
- **On-demand streaming & caching**: Switching tracks only updates metadata and checks your local cache. Models are only called when you explicitly click **Generate** or **Regenerate**, streaming text as it arrives.
- **OpenAI-compatible APIs (optional API key)**: Supports custom `Base URL`, `Model`, and `API Key` for OpenAI, DeepSeek, OpenRouter, Gemini (OpenAI-compatible), as well as local/unauthenticated gateways like Ollama or local proxies.
- **Local CLI providers**: Reuse your existing local CLI subscriptions—`claude` (Claude Code), `codex` (Codex CLI), or `agy` (Antigravity CLI)—with automatic path detection, custom executable paths, model overrides, and streaming output.
- **Album artwork with fallback**: Reads artwork directly from Apple Music and automatically falls back to the iTunes Search API when local artwork is unavailable, backed by an in-memory and on-disk LRU cache.
- **Local-first storage**: Stores API keys in the macOS Keychain (`com.wenhaiz.app.Gatefold`) and keeps cached notes and artwork under `~/Library/Application Support/Gatefold/`.
- **Update notifications**: Checks GitHub Releases on launch and every 24 hours, with manual update checks and one-click download links in Settings.

## Requirements

- macOS 14.0 (Sonoma) or later
- Apple Music app
- An OpenAI-compatible API endpoint or a supported local CLI (`claude`, `codex`, or `agy`)

## Installation

1. Download the latest `Gatefold-<version>-macos.zip` (universal binary for Apple Silicon and Intel) from [GitHub Releases](https://github.com/wenhaiz/Gatefold-releases/releases).
2. *(Optional)* Verify the archive checksum using the accompanying `.sha256` file:

   ```bash
   shasum -a 256 -c Gatefold-<version>-macos.zip.sha256
   ```

3. Unzip and move `Gatefold.app` to `/Applications`.

> **Note on macOS Gatekeeper**: Releases from v0.0.2 onward are signed with Developer ID and notarized by Apple, so they open without Gatekeeper warnings.

## Setup

### Apple Music Automation Permission

The first time Gatefold reads playback metadata from Apple Music, macOS will prompt you to allow Gatefold to control the **Music** app. Click **Allow**. If you previously denied it, re-enable it under **System Settings → Privacy & Security → Automation**.

### Configuring an LLM Provider

Open Gatefold from the menu bar and open **Settings**:

#### Option 1: OpenAI-Compatible API

Configure `Base URL`, `Model`, and `API Key` (optional for non-`api.openai.com` endpoints such as local gateways):

| Provider | Example Base URL | Example Model |
| --- | --- | --- |
| OpenAI | `https://api.openai.com/v1` | `gpt-4o-mini` |
| DeepSeek | `https://api.deepseek.com` | `deepseek-chat` |
| OpenRouter | `https://openrouter.ai/api/v1` | `openai/gpt-4o-mini` |
| Gemini (OpenAI-compatible) | `https://generativelanguage.googleapis.com/v1beta/openai` | `gemini-2.5-flash` |
| Ollama (local) | `http://127.0.0.1:11434/v1` | `qwen2.5:7b` |

#### Option 2: Local CLI

Select **Local CLI** and choose one of the installed tools:

- `claude` (Claude Code)
- `codex` (Codex CLI)
- `agy` (Antigravity CLI)

Gatefold automatically resolves the executable path; you can also specify a custom binary path or override the default model in Settings.

## Storage & Privacy

- **API keys**: Stored in the macOS Keychain under service `com.wenhaiz.app.Gatefold`.
- **Liner notes cache**: `~/Library/Application Support/Gatefold/cache.json`
- **Artwork cache**: `~/Library/Application Support/Gatefold/artwork/`
- **Network traffic**: Gatefold sends no analytics or telemetry. Outbound requests are limited to your configured LLM provider (only when you click Generate/Regenerate), Apple's iTunes Search API (only when local album artwork is missing), and GitHub Releases API (for update checks). See [SECURITY.md](SECURITY.md) for details.

## Feedback

Bug reports and feature requests are welcome via [GitHub Issues](https://github.com/wenhaiz/Gatefold-releases/issues). Release history is tracked in [CHANGELOG.md](CHANGELOG.md).

## License

Copyright (c) 2026 wenhaiz. All rights reserved. Gatefold is closed-source freeware; see [LICENSE](LICENSE) for details.
