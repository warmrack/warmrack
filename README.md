# warmrack

Run your coding agent's builds and tests on warm machines: **https://warmrack.dev**

```
curl -fsSL https://warmrack.dev/install.sh | sh
```

If you still need to sign in, create a key under [API keys](https://warmrack.dev/app/keys).
Run `warmrack login --key -` and paste the key at the prompt to keep it out of your shell history.

```
warmrack status
warmrack setup agent           # skill and guard hook for Claude Code
warmrack run -- cargo test
```

This repository publishes the signed `warmrack` releases that `install.sh` and auto-updates
download. Each release has static binaries for Linux and macOS (amd64, arm64) and a
`manifest.json` with their sha256, signed with ed25519 (`manifest.json.sig`).

## Reporting a bug

[Search known issues](https://github.com/warmrack/warmrack/issues) first. If yours is new,
[share a minimal reproduction](https://github.com/warmrack/warmrack/issues/new?template=bug.yml).
Reports here are public. The Warmrack team uses AI to help reproduce bugs and prepare fixes.
Use a made-up project and remove personal data, private paths, job IDs, logs and secrets.
Contact the team privately for security, billing and account questions.
