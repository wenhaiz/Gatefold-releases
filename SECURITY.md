# Security Policy

## Supported Versions

Only the latest release on the `main` branch is actively supported with security updates.

| Version | Supported |
| --- | --- |
| Latest release (`0.x`) | Yes |
| Older releases | No |

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues.

Instead, use [GitHub Private Vulnerability Reporting](https://github.com/wenhaiz/Gatefold-releases/security/advisories/new) to report the issue privately. If private reporting is unavailable, open a minimal issue asking the maintainer for a private contact channel without disclosing exploit details.

When reporting, please include:

- A clear description of the vulnerability and its potential impact
- Steps to reproduce or a proof of concept
- Affected Gatefold version and macOS version
- Any suggested mitigation, if known

We aim to acknowledge reports within 7 days and coordinate a fix before public disclosure.

## Security & Privacy Model

Gatefold is designed as a local-first macOS menu bar application:

- **Credentials**: API keys for OpenAI-compatible endpoints are stored in the macOS Keychain under the `com.wenhaiz.app.Gatefold` service and are never written to `cache.json` or logs.
- **Local storage**: Cached liner notes are stored in `~/Library/Application Support/Gatefold/cache.json`, and cached album artwork is stored in `~/Library/Application Support/Gatefold/artwork/`.
- **Network requests**:
  - **LLM generation**: Track metadata (title, artist, album, year/genre when available) is sent only when you explicitly click Generate or Regenerate, using your configured OpenAI-compatible endpoint or local CLI tool (`claude`, `codex`, `agy`).
  - **Artwork fallback**: When local artwork is unavailable from Apple Music, Gatefold queries Apple's public iTunes Search API with track metadata to fetch cover art.
  - **Update checks**: Gatefold queries the public GitHub Releases API (`https://api.github.com/repos/wenhaiz/Gatefold-releases/releases/latest`) to check for newer versions.
- **No telemetry**: Gatefold does not collect analytics, crash reports, or usage telemetry.
- **Code signing**: Prebuilt releases from v0.0.2 onward are signed with Developer ID and notarized by Apple. You can also verify downloaded `.zip` archives against the accompanying `.sha256` checksum file published on GitHub Releases.
