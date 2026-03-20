# DevOpsMaestro — Real-World Example

DevOpsMaestro is a private planning repo and CLI toolkit for the DevOpsMaestro ecosystem — a multi-repo project managing dev environment tools.

> **Repos:** `rmkohlman/devopsmaestro` (public) + 6 extracted Go modules + homebrew tap
> **GitHub Project:** [DevOpsMaestro Toolkit #1](https://github.com/users/rmkohlman/projects/1)

---

## Why 13 Agents?

This setup has 13 agents because the ecosystem is large and genuinely multi-domain:

- **Extracted modules** — nvim, theme, and terminal functionality each live in their own Go module repos (`MaestroNvim`, `MaestroTheme`, `MaestroTerminal`), each with a dedicated domain agent
- **Shared foundation** — `MaestroSDK` and `MaestroPalette` are pure library modules that all other modules depend on, owned by the `sdk` agent
- **Cross-cutting concerns** — database, testing, docs, and releases each span multiple domains and justify dedicated agents
- **Advisory agents** — `architecture`, `cli-architect`, and `security` provide specialized review without modifying code, keeping quality high without bottlenecks

The engineering-lead orchestrates all of them through GitHub Issues — no ticket, no work.

---

## Agent Roster

| Agent | Type | Owns |
|-------|------|------|
| `engineering-lead` | Primary Orchestrator | GitHub Project, Issues, delegation — never writes code |
| `dvm-core` | Domain | `cmd/`, `models/`, `config/`, `operators/`, `builders/`, `render/`, `pkg/` |
| `nvim` | Domain | MaestroNvim module, `pkg/nvimbridge/`, `cmd/nvp/` |
| `theme` | Domain | MaestroTheme, `pkg/themebridge/`, `pkg/colorbridge/` |
| `terminal` | Domain | MaestroTerminal, `pkg/terminalbridge/`, `cmd/dvt/` |
| `sdk` | Domain | MaestroSDK, MaestroPalette shared foundation modules |
| `architecture` | Advisory | Design patterns, interfaces, decoupling — review only |
| `cli-architect` | Advisory | kubectl verb/flag patterns — review only |
| `security` | Advisory | Credentials, containers, input validation — review only |
| `database` | Cross-cutting | `db/`, `migrations/sqlite/`, DataStore interface |
| `test` | Cross-cutting | All `*_test.go`, test quality, TDD Phase 2 executor |
| `document` | Cross-cutting | README, CHANGELOG, ARCHITECTURE, `docs/` MkDocs site |
| `release` | Cross-cutting | All git operations, CI/CD, multi-binary releases |

---

## Multi-Repo Structure

The dvm monorepo (`rmkohlman/devopsmaestro`) is the primary codebase, but functionality is progressively extracted into standalone Go modules:

```
rmkohlman/devopsmaestro         # Main CLI: dvm, nvp, dvt binaries
rmkohlman/MaestroNvim           # Extracted: Neovim plugin/theme management
rmkohlman/MaestroTheme          # Extracted: Color/theme system
rmkohlman/MaestroTerminal       # Extracted: Terminal prompt/shell config
rmkohlman/MaestroSDK            # Shared interfaces (consumed by all modules)
rmkohlman/MaestroPalette        # Palette data model (consumed by all modules)
rmkohlman/homebrew-tap          # Homebrew distribution
rmkohlman/nvim-yaml-plugins     # Plugin library data
```

Each extracted module is owned by its domain agent. Bridge packages (`pkg/nvimbridge/`, `pkg/themebridge/`, `pkg/terminalbridge/`) in the monorepo are also owned by those respective domain agents, keeping cross-repo concerns co-located with the right owner.

---

## Files in This Example

```
agents/
  engineering-lead.md   # Primary orchestrator (no code access)
  dvm-core.md           # Core CLI, workspace management, containers
  nvim.md               # Neovim plugin/theme ecosystem
  theme.md              # Color/theme system
  terminal.md           # Terminal configuration system
  sdk.md                # Shared foundation modules
  architecture.md       # Advisory: design patterns and modularity
  cli-architect.md      # Advisory: kubectl CLI patterns
  security.md           # Advisory: security review
  database.md           # Cross-cutting: data layer
  test.md               # Cross-cutting: all tests and TDD workflow
  document.md           # Cross-cutting: all docs
  release.md            # Cross-cutting: git + CI/CD + multi-binary releases
CLAUDE.md               # AI context: project board, field IDs, directory structure
README.md               # This file
```
