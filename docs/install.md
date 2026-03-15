# Install

## Go Install

```bash
go install github.com/leszko11/google-play-console-cli@latest
```

## GitHub Releases

Download the archive for your platform from the releases page, then verify it with the published SHA256 checksums file.

```bash
VERSION=v0.3.0
curl -LO "https://github.com/leszko11/google-play-console-cli/releases/download/${VERSION}/gpc_${VERSION}_darwin_arm64.tar.gz"
curl -LO "https://github.com/leszko11/google-play-console-cli/releases/download/${VERSION}/gpc_${VERSION}_checksums.txt"
shasum -a 256 --check gpc_${VERSION}_checksums.txt
tar -xzf "gpc_${VERSION}_darwin_arm64.tar.gz"
mv gpc /usr/local/bin/gpc
```

On Linux, replace `shasum -a 256 --check` with `sha256sum --check` when `shasum` is unavailable.

## Homebrew

```bash
brew tap leszko11/tap
brew install leszko11/tap/gpc
```

## Shell Completion

```bash
# Bash
gpc completion bash > ~/.local/share/bash-completion/completions/gpc

# Zsh
mkdir -p ~/.zfunc
gpc completion zsh > ~/.zfunc/_gpc
```

## CI Notes

- prefer `--output json` or `GPC_DEFAULT_OUTPUT=json`
- keep stdout reserved for data and stderr for errors/help
- use service-account auth for automation and CI
