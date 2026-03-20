# MaestroVault — Example Agent Setup

> **Project:** [rmkohlman/MaestroVault](https://github.com/rmkohlman/MaestroVault)
> **Description:** MaestroVault is a macOS-first CLI secrets manager with AES-256-GCM encryption, Keychain-backed master key, and Bubble Tea TUI.

---

## Why 7 Agents

MaestroVault is a focused project with clear domain boundaries. Each agent owns exactly one slice of the system with no overlap:

- **Two domain agents** (`vault-core`, `tui`) because the Bubble Tea programming model (Model/Update/View) is distinct enough from standard Go to warrant its own agent with specialized standards.
- **One advisory agent** (`security`) that never writes code but reviews all crypto, keychain, TouchID, and API auth work — keeping security concerns separate from implementation.
- **Three cross-cutting agents** (`test`, `document`, `release`) that operate across the full codebase but own specific concerns: tests, docs, and git/CI respectively.
- **One orchestrator** (`engineering-lead`) that only uses `gh` and the Task tool — it never reads code or writes files, keeping delegation clean.

This structure means every file in the repo has exactly one agent responsible for it, and every issue on the board has exactly one agent assigned at any given time.

---

## Agent Roster

| Agent | Type | Owns |
|-------|------|------|
| `engineering-lead` | Primary Orchestrator | GitHub Project, Issues, delegation — never writes code |
| `vault-core` | Domain | `cmd/`, `internal/` (except `tui/`), `pkg/client/` |
| `tui` | Domain | `internal/tui/` — Bubble Tea terminal UI |
| `security` | Advisory | Crypto, keychain, TouchID, API auth review |
| `test` | Cross-cutting | All `*_test.go`, test quality, TDD workflow |
| `document` | Cross-cutting | `docs/`, `README.md`, MkDocs site |
| `release` | Cross-cutting | Git operations, CI/CD, tags — the only agent that runs `git` |

---

## Custom Commands

Two slash commands automate the most-repeated Engineering Lead workflows:

| Command | What it does |
|---------|-------------|
| `/plan` | Fetches the live GitHub Project board and open issues, then builds a prioritized plan grouped by status, priority, and agent — flagging items missing fields and suggesting pipeline order |
| `/release` | Full release flow in one command: inspects dirty working tree, commits any staged changes, bumps semver (major/minor/patch), tags, pushes, and confirms the CI pipeline fired |

---

## Files in This Example

```
agents/
  engineering-lead.md   # Primary orchestrator
  vault-core.md         # Core CLI, crypto, storage, API
  tui.md                # Bubble Tea terminal UI
  security.md           # Advisory: security review
  test.md               # Cross-cutting: all tests
  document.md           # Cross-cutting: all docs
  release.md            # Cross-cutting: git + CI/CD
commands/
  plan.md               # /plan slash command
  release.md            # /release slash command
CLAUDE.md               # AI context for this project
```
