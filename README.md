# Witty Scoop Bucket

[![CI](https://github.com/witty-terminal/scoop-bucket/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/witty-terminal/scoop-bucket/actions/workflows/ci.yml)
[![Witty Release](https://img.shields.io/github/v/release/witty-terminal/witty?include_prereleases&style=flat&color=6546EF&label=witty)](https://github.com/witty-terminal/witty/releases/latest)

Official [Scoop](https://scoop.sh) bucket for the [Witty](https://github.com/witty-terminal/witty) terminal emulator on Windows.

## Install

```powershell
scoop bucket add witty https://github.com/witty-terminal/scoop-bucket
scoop install witty/witty
```

## Update

```powershell
scoop update
scoop update witty/witty
```

## Platform Support

| Architecture | Asset |
|--------------|-------|
| `64bit` (`x86_64`) | `witty-windows-x86_64.zip` |
| `arm64` (`aarch64`) | `witty-windows-aarch64.zip` |

## Other Channels

| Channel | How |
|---------|-----|
| GitHub Releases | [`witty-terminal/witty` releases](https://github.com/witty-terminal/witty/releases) |
| Homebrew | [`witty-terminal/homebrew-tap`](https://github.com/witty-terminal/homebrew-tap) (`brew install witty-terminal/tap/witty`) |
| Arch Linux AUR | [`witty-terminal/aur-package`](https://github.com/witty-terminal/aur-package) (`witty-bin`, `witty`) |
| Source | Build from [`witty-terminal/witty`](https://github.com/witty-terminal/witty) |

## License

MIT. See [LICENSE](LICENSE).
