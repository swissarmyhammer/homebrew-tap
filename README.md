# SwissArmyHammer Homebrew Tap

Homebrew formulae for SwissArmyHammer tools. Requires macOS on Apple Silicon (ARM64) or Linux.

## Formulae

| Formula | Description |
|---------|-------------|
| `swissarmyhammer-cli` | Command-line interface for SwissArmyHammer prompt management |
| `avp-cli` | Agent Validator Protocol - Claude Code hook processor CLI |
| `code-context-cli` | Standalone MCP code-context tool CLI for AI coding agents |
| `kanban` | Git-native task board for humans and AI coding agents |

## Casks (macOS)

| Cask | Description |
|------|-------------|
| `kanban` | Kanban desktop app |

## Installation

```bash
brew tap swissarmyhammer/tap
brew install swissarmyhammer-cli
brew install avp-cli
brew install code-context-cli
brew install kanban
brew install --cask kanban   # desktop app
```

## CI

GitHub Actions runs style checks, an install, and a `--version` smoke test for each formula on macOS and Linux. A nightly run checks that all release URLs still resolve.
