# warmrack

Run your coding agent's builds and tests on warm machines: **https://warmrack.dev**

```
curl -fsSL https://warmrack.dev/install.sh | sh
offload login --key wr_…      # from https://warmrack.dev/settings/keys
offload status
offload setup agent           # skill and guard hook for Claude Code
offload run -- cargo test
```

This repository publishes the signed `offload` releases that `install.sh` and auto-updates
download. Each release has static binaries for Linux and macOS (amd64, arm64) and a
`manifest.json` with their sha256, signed with ed25519 (`manifest.json.sig`).
