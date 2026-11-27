# mautrix-slack-bhd

Patched build of [mautrix/slack](https://github.com/mautrix/slack) (AGPL-3.0).

- Base: tag `v0.2611.0`
- Patch: `mautrix-slack-channel-allowlist.patch` — adds `channel_allowlist: [C…]`; with `dm_only: true` the bridge mirrors all DMs + listed channels only.
- Build: `git clone --branch v0.2611.0 https://github.com/mautrix/slack && git apply mautrix-slack-channel-allowlist.patch && go build -tags goolm ./cmd/mautrix-slack`
- Releases: immutable tags `v0.2611.0-allowlist.N`, asset `mautrix-slack-amd64` + `.sha256`.
