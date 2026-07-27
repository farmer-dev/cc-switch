# Claude Code Switch (cc-switch) 🔧

> Switch between multiple Claude Pro accounts and OpenRouter instantly.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> **Fork notice** — this is a fork of [venkycs/cc-switch](https://github.com/venkycs/cc-switch) (MIT), adding Linux support. See [Linux support](#-linux-support).

## ✨ Features

If you use [Claude Code](https://docs.anthropic.com/en/docs/agents-and-tools/claude-code/overview), you might need to:
1.  **Switch Accounts**: Toggle between Personal and Work Claude Pro subscriptions.
2.  **Use API Providers**: Switch to OpenRouter for access to other models or billing.
3.  **Bypass Permissions**: Quickly run safe commands without constant approval checks.

**cc-switch** solves this with a simple `ccs` command.

## 📦 Installation

```bash
```bash
# One-line install
curl -fsSL https://raw.githubusercontent.com/farmer-dev/cc-switch/main/install.sh | bash

# Reload Shell
source ~/.zshrc  # or ~/.bashrc
```
```

## 🎮 Usage

### 1. Manage Profiles (Claude Pro)

Easily save and switch between different Claude accounts stored in your Keychain.

```bash
# Login and save a new profile (Interactive)
ccs login work

# Switch to 'work' profile
ccs use work

# List saved profiles
ccs list
```

### 2. Use OpenRouter

Switch to OpenRouter API backend.

```bash
# Set your key once
ccs set-key sk-or-your-key-here

# Switch to OpenRouter
ccs openrouter
```

### 3. Shortcut for Claude (`c`)

We added a super-short command `c` to run Claude Code faster (skipping permission checks).

Instead of typing:
```bash
claude --dangerously-skip-permissions
```

Just type:
```bash
c
```
(You can also pass arguments, e.g., `c "fix this bug"`)

### 4. Updates & Status

```bash
# Update to latest version
ccs update

# Check status
ccs status
```

## 🐧 Linux Support

Upstream stores and reads profiles through the macOS Keychain, and on Linux fell back to
`~/.cc-switch_linux_keychain` — a file Claude Code never reads or writes. This fork points
the Linux path at Claude Code's real credential store instead:

```
${CLAUDE_CONFIG_DIR:-$HOME/.claude}/.credentials.json
```

What this changes on Linux:

- `ccs login <name>` now finds credentials after login, instead of failing with
  `❌ No credentials found in Keychain. Login first.`
- `ccs use <name>` writes to the file Claude Code actually reads, so switching takes effect
  (after a Claude Code restart).
- Profile blobs are base64-encoded on a single line. GNU `base64` wraps at 76 columns, which
  previously corrupted `~/.cc-switch_accounts`.
- The `sed` expression that overwrites an existing profile uses `|` as its delimiter, since
  base64 payloads contain `/`.

An existing `~/.cc-switch_linux_keychain` is still read as a fallback, so upgrading does not
lose profiles saved by an older version. macOS behaviour is unchanged.

## 📚 Documentation
For detailed architecture and how it works under the hood, check out [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## 📄 License
[MIT](LICENSE)

## ⚠️ Disclaimer
**Use `ccs run` (or the `--dangerously-skip-permissions` flag) at your own risk.**
This tool switches authentication contexts and environment variables. While it aims to be safe, modifying your shell environment and running AI agents with permission overrides can have unintended consequences. The authors are not responsible for any data loss or issues arising from the use of this tool. Always review what the AI is doing.
