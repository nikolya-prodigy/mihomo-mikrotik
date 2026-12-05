# ARM64 subscription-fix build

This fork branch publishes an independent ARM64 build of Mihomo v1.19.34 with the URI parser changes proposed in [wiktorbgu/mihomo-mikrotik#12](https://github.com/wiktorbgu/mihomo-mikrotik/pull/12) and the hpwnr conversion changes proposed in [wiktorbgu/hpwnr#1](https://github.com/wiktorbgu/hpwnr/pull/1).

The workflow pins the upstream Mihomo version, downloads the fork's ARM64 hpwnr release by tag, validates its SHA-256 checksum, runs the Mihomo conversion tests and performs a synthetic end-to-end JSON-to-URI check before publishing.

Image: `ghcr.io/nikolya-prodigy/mihomo-mikrotik:v1.19.34-subfix.1` (also tagged `latest` in this fork). No actual subscription URLs, credentials, user configuration or network endpoints are included. The upstream repositories are not modified by this workflow.
