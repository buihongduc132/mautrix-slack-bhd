# mautrix-slack-bhd

Patched build of [mautrix/slack](https://github.com/mautrix/slack) (AGPL-3.0).

- Base: tag `v0.2611.0`
- Patch: `mautrix-slack-channel-allowlist.patch`
  - adds `channel_allowlist: [C…]`; with `dm_only: true` the bridge mirrors all DMs + listed channels only.
  - (allowlist.2, CS-167) unknown channel in `dm_only` → one `conversations.info`; IM/MPIM is bridged. Group DMs created after bridge start get a portal on the first message (Slack's `mpim_joined` is not parsed by slackgo).
  - (allowlist.2) log writers `stdout`/`file` drop the benign crypto warn `Dropping OTK counts targeted to someone else` (~90% of lines with a double-puppet namespace).
- Build: `git clone --branch v0.2611.0 https://github.com/mautrix/slack && git apply mautrix-slack-channel-allowlist.patch && go test -tags goolm ./pkg/connector/ ./cmd/mautrix-slack/ && go build -tags goolm ./cmd/mautrix-slack`
- Releases: immutable tags `v0.2611.0-allowlist.N`, asset `mautrix-slack-amd64` + `.sha256`.
