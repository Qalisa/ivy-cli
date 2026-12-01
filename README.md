# ivy-cli

Releases of `ivy-cli`, the command-line client for [Ivy](https://dashboard.ivy.community): sign in, call the dashboard, and serve it to AI agents over MCP. The source lives in a private repository; this one only publishes binaries.

## Install

Pick the binary for your machine from the [latest release](https://github.com/Qalisa/ivy-cli/releases/latest), make it executable and put it on your `PATH`. On macOS (Apple silicon):

```bash
curl -fsSL -o ivy-cli https://github.com/Qalisa/ivy-cli/releases/latest/download/ivy-cli-darwin-arm64
chmod +x ivy-cli && mv ivy-cli ~/.local/bin/
```

Other binaries: `ivy-cli-darwin-x64`, `ivy-cli-linux-x64`, `ivy-cli-linux-arm64`, `ivy-cli-windows-x64.exe`. Each release lists their SHA-256 digests, and each binary carries a build provenance attestation:

```bash
gh attestation verify ivy-cli -R Qalisa/ivy-cli
```

## Use

```bash
ivy-cli login
ivy-cli dashboard viewer
ivy-cli update
```

## Release (maintainers)

Tag `cli-v<version>` in the private source repository (matching `apps/cli/src/version.ts`), then:

```bash
gh workflow run release -R Qalisa/ivy-cli -f ref=cli-v<version>
```
