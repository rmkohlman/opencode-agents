# OpenCode Agents Template

> A template repo and reference guide for building AI agent systems with [OpenCode](https://opencode.ai). Learn how to structure multi-agent teams that plan, implement, test, document, and ship software — entirely through GitHub Issues.

---

## Table of Contents

1. [What Are OpenCode Agents?](#what-are-opencode-agents)
2. [Architecture Overview](#architecture-overview)
3. [Directory Structure](#directory-structure)
4. [Agent Types](#agent-types)
5. [The Ticket-Driven Workflow](#the-ticket-driven-workflow)
6. [Issue Pipeline](#issue-pipeline)
7. [Agent Frontmatter Reference](#agent-frontmatter-reference)
8. [CLAUDE.md](#claudemd)
9. [GitHub Project Setup](#github-project-setup)
10. [Quick Start: Adding Agents to a New Project](#quick-start-adding-agents-to-a-new-project)
11. [Repo Contents](#repo-contents)
12. [Real-World Examples](#real-world-examples)

---

## What Are OpenCode Agents?

OpenCode agents are persistent, role-scoped AI collaborators defined as Markdown files in `.opencode/agents/`. Each agent has:

- A **name** — used to invoke it (`@vault-core`, `@security`, `@test`)
- A **domain** — the directories and concerns it owns and is responsible for
- **Tool permissions** — what it can read, write, execute, and delegate
- A **workflow** — how it receives work, does it, and reports back

Agents are not one-shot prompts. They are long-running collaborators with defined responsibilities that persist across sessions. A `@security` agent reviews crypto code the same way every time. A `@document` agent always knows it owns `docs/` and `README.md`. A `@release` agent always knows the git and CI workflow.

The result: a consistent, auditable engineering team that works in your repo, communicates through GitHub Issues, and picks up interrupted work exactly where it left off.

---

## Architecture Overview

Every project using this pattern has one **primary orchestrator** (the Engineering Lead) and a set of **specialist agents** organized into three categories:

```
+-------------------------------------------------------------+
|                    USER / HUMAN                             |
+---------------------------+---------------------------------+
                            |  talks to
                            v
+-------------------------------------------------------------+
|              ENGINEERING LEAD (primary)                     |
|  - Plans and delegates -- never writes code                 |
|  - Owns GitHub Project and Issue operations                 |
|  - Routes work to the right agent at the right time        |
|  - Enforces: No Ticket, No Work                            |
+------+---------------+--------------+----------------------+
       |               |              |
       v               v              v
+-----------+   +------------+  +----------------------------+
|  DOMAIN   |   |  ADVISORY  |  |      CROSS-CUTTING        |
|  AGENTS   |   |   AGENTS   |  |        AGENTS             |
|           |   |            |  |                           |
| Own code  |   | Read-only  |  | @test    -- all tests     |
| in their  |   | reviewers  |  | @document -- all docs     |
| dirs      |   | No edits   |  | @release  -- git + CI/CD  |
+-----------+   +------------+  +----------------------------+
```

### The Three Agent Categories

| Category | Description | Examples |
|----------|-------------|---------|
| **Domain** | Own specific directories. Full read/write/bash access within their domain. | `@vault-core`, `@tui`, `@dvm-core`, `@nvim` |
| **Advisory** | Read-only reviewers called before or after implementation. Never modify code. | `@security`, `@architecture`, `@cli-architect` |
| **Cross-cutting** | Handle concerns that span all domains. | `@test`, `@document`, `@release` |

### Key Design Principles

- **One primary agent** — the engineering-lead is the single entry point. You talk to it; it delegates everything else.
- **Agents never talk to each other directly** — all communication flows through GitHub Issue comments and the engineering-lead.
- **GitHub Issues are the single source of truth** — not in-session memory, not local files, not chat history.
- **No Ticket, No Work** — every delegation requires a GitHub Issue number. If a ticket doesn't exist, create one first.

---

## Directory Structure

```
your-repo/
+-- CLAUDE.md                    <- Project context for every agent (required)
+-- .opencode/
|   +-- agents/                  <- Agent definition files
|   |   +-- engineering-lead.md  <- Primary orchestrator (mode: primary)
|   |   +-- vault-core.md        <- Domain agent
|   |   +-- security.md          <- Advisory agent
|   |   +-- test.md              <- Cross-cutting agent
|   |   +-- document.md          <- Cross-cutting agent
|   |   +-- release.md           <- Cross-cutting agent
|   +-- commands/                <- Custom slash commands (optional)
|       +-- plan.md              <- /plan command
|       +-- release.md           <- /release command
+-- ... (your project files)
```

Each file in `.opencode/agents/` defines one agent. The filename (without `.md`) is the agent's name — used to invoke it and referenced in the GitHub Project's `Agent` field.

---

## Agent Types

### Primary Orchestrator: Engineering Lead

The engineering-lead is the **only `mode: primary` agent** in a project. It is the agent you talk to. Its defining characteristics:

- **Cannot read or write code** — `read`, `glob`, `grep`, `write`, `edit` tools are all disabled
- **Has broad bash access** — uses `gh` CLI exclusively to manage GitHub Issues and Project
- **Delegates via Task tool** — calls all other agents with a ticket number
- **Never summarizes other agents' output** — agents comment on their own tickets directly

```yaml
---
description: Engineering Lead orchestrator -- plans, delegates, and coordinates. Never writes code.
mode: primary
model: github-copilot/claude-opus-4.6
temperature: 0.1
tools:
  write: false
  read: false
  glob: false
  grep: false
permission:
  edit: deny
  bash:
    "*": allow
  task:
    "*": allow
---
```

**Body of the agent file** contains:
- The cardinal rule (No Ticket, No Work)
- How to delegate (ensure ticket exists → set project fields → call Task)
- What the agent explicitly does NOT do
- The issue pipeline (Design → Tests → Implement → Verify → Ship)
- The full agent team table and delegation guide

---

### Domain Agents

Domain agents **own specific directories** and have full implementation access within them. They receive a GitHub Issue number, read their task from the ticket, implement it, and comment their results.

```yaml
---
description: Owns all core Go code -- cmd/, internal/ (except tui/), pkg/client/.
mode: subagent
model: github-copilot/claude-opus-4.6
temperature: 0.1
tools:
  read: true
  glob: true
  grep: true
  bash: true
  write: true
  edit: true
  task: true
permission:
  task:
    "*": deny
    security: allow   # can call advisory agents
    test: allow       # can call test agent
---
```

**Body of the agent file** contains:
- Explicit directory ownership (what this agent can and cannot touch)
- Coding standards for this domain
- Build and test commands
- Workflow: read ticket → implement → comment → return to engineering-lead

**Domain agent examples from real projects:**

| Project | Agent | Owns |
|---------|-------|------|
| MaestroVault | `@vault-core` | `cmd/`, `internal/` (except tui), `pkg/client/` |
| MaestroVault | `@tui` | `internal/tui/` — Bubble Tea terminal UI |
| DevOpsMaestro | `@dvm-core` | `cmd/`, `models/`, `operators/`, `builders/`, `render/`, `pkg/` |
| DevOpsMaestro | `@nvim` | MaestroNvim, `pkg/nvimbridge/`, `cmd/nvp/` |
| DevOpsMaestro | `@theme` | MaestroTheme, `pkg/themebridge/`, `pkg/colorbridge/` |
| DevOpsMaestro | `@database` | `db/`, `migrations/sqlite/` |

---

### Advisory Agents

Advisory agents **review code without modifying it**. They have `read`/`glob`/`grep` but no `write`/`edit`/`bash`. They are called before implementation (design review) or after (security audit).

```yaml
---
description: Reviews code for security vulnerabilities. Advisory only.
mode: subagent
model: github-copilot/claude-opus-4.6
temperature: 0.1
tools:
  read: true
  glob: true
  grep: true
  bash: false
  write: false
  edit: false
  task: true
permission:
  task:
    "*": deny
    vault-core: allow  # can request context from domain agents
---
```

**Body of the agent file** contains:
- Review areas and checklist
- Severity levels (CRITICAL / HIGH / MEDIUM / LOW) and required actions per level
- High-risk files to always check
- Workflow: read ticket → review code → comment findings → return to engineering-lead

**Advisory agent examples:**

| Agent | Called when... |
|-------|---------------|
| `@security` | Crypto changes, auth changes, input handling, file permissions |
| `@architecture` | New packages, interface design, decoupling questions |
| `@cli-architect` | New CLI commands, flag design, output format changes |

---

### Cross-Cutting Agents

Cross-cutting agents handle concerns that span every domain. They run after domain implementation and before (or as part of) shipping.

**`@test`** — writes and runs all test files:
- Phase 2: writes failing tests before implementation (TDD gate)
- Phase 4: runs tests after implementation, reports pass/fail, creates bug issues for failures

**`@document`** — owns all documentation:
- Updates `docs/`, `README.md`, and site pages after every feature
- Mandatory final step before shipping any user-facing change
- Never documents unimplemented features

**`@release`** — handles all git operations:
- Commits, pushes, tags, and triggers CI/CD
- Never touches source code — only git operations and release configuration
- Blocks on failing tests or open CRITICAL security findings

---

## The Ticket-Driven Workflow

### The Cardinal Rule: No Ticket, No Work

> **Every agent delegation MUST have a GitHub Issue ticket. The ticket IS the work order.**
> **No ticket = no delegation. No exceptions.**

This is not bureaucracy. It is the mechanism that makes everything else work:

- **Resumability** — sessions end unexpectedly. The ticket has all the context. Next session picks up from the comments.
- **Auditability** — every decision, finding, and result is recorded as an issue comment, not in ephemeral chat.
- **Parallelism** — multiple issues can be in-flight simultaneously. The project board shows the full picture.
- **Decoupling** — the engineering-lead does not need to remember what happened. It reads the ticket.

### The Ticket Lifecycle

Every ticket flows through this loop:

```
User Request
    |
    v
Engineering Lead creates (or finds) a GitHub Issue
    |
    v
Issue enriched with: Agent, Status=In Progress, Sprint, Effort
    |
    v
Agent reads ticket -> does work -> comments on ticket
    |
    v
Engineering Lead reviews comment -> reassigns Agent for next phase
    |
    v
Repeat until Ship phase
    |
    v
Release agent commits -> closes issue -> Status=Done
```

### How the Engineering Lead Delegates

1. **Ensure a ticket exists** — find an existing issue or create one:
   ```bash
   gh issue create \
     --repo OWNER/REPO \
     --title "feat: add X" \
     --label "type: feature" --label "priority: high" \
     --body "## Task\n\nImplement X.\n\n## Acceptance Criteria\n\n- [ ] X works\n- [ ] Tests pass"
   ```

2. **Add to project and set fields**:
   ```bash
   # Add issue to project
   gh project item-add PROJECT_NUMBER --owner OWNER --url ISSUE_URL

   # Set Status = In Progress, Agent, Effort, Sprint
   gh project item-edit --project-id PROJECT_ID --id ITEM_ID \
     --field-id STATUS_FIELD_ID --single-select-option-id IN_PROGRESS_OPTION_ID
   ```

3. **Delegate via Task tool** — pass the issue number so the agent reads its task from the ticket:
   ```
   Task to @vault-core: "Implement the changes described in issue #42."
   ```

4. **Agents are self-service** — they read their ticket, comment their progress/findings, and create new bug issues they discover. The engineering-lead does NOT relay information between agents.

5. **After each agent completes** — review their ticket comment, reassign the `Agent` field to the next agent in the pipeline.

### How Agents Receive and Report Work

Every domain agent follows this workflow:

```bash
# 1. Read the assigned ticket
gh issue view 42 --repo OWNER/REPO

# 2. Do the work (read code, implement, test)

# 3. Comment with structured results
gh issue comment 42 --repo OWNER/REPO --body "
## Work Completed

**Files changed:**
- \`internal/crypto/encrypt.go\` -- added AES-256-GCM support
- \`internal/crypto/encrypt_test.go\` -- 12 new tests

**Implementation notes:**
- Used crypto/rand for nonce generation
- Master key never written to disk

**Tests:** All pass (\`go test ./internal/crypto/... -count=1\`)

**Next:** Ready for security review
"

# 4. Return summary to Engineering Lead
```

This comment becomes the context for every subsequent agent in the pipeline.

---

## Issue Pipeline

An issue flows through agents as a pipeline. The Engineering Lead reassigns the `Agent` field at each step:

```
PHASE 1: DESIGN
  Agent = security | architecture | cli-architect (as needed)
  Purpose: review design BEFORE implementation
  When: crypto/auth changes, new commands, architectural questions
  Output: approval + recommendations as issue comment

PHASE 2: TESTS (TDD)
  Agent = test
  Purpose: write FAILING tests that define expected behavior
  When: always for new features; sometimes for bug fixes
  Output: new test files committed, failing test run shown

PHASE 3: IMPLEMENT
  Agent = <domain agent>
  Purpose: implement against the failing tests + design comments
  Input: reads ALL prior issue comments (design + test output)
  Output: implementation committed, tests now passing

PHASE 4: VERIFY
  Agent = test (then) document
  Purpose: confirm tests pass; update docs
  Output: test run report + updated documentation files

PHASE 5: SHIP
  Agent = release
  Purpose: commit, push, tag
  Output: commit hash, CI status, release (if versioned)
```

**Not every issue needs every phase.** The engineering-lead decides scope:

| Issue type | Typical pipeline |
|------------|-----------------|
| New feature (security-sensitive) | Design → Tests → Implement → Verify → Ship |
| New feature (standard) | Tests → Implement → Verify → Ship |
| Bug fix | Implement → Verify → Ship |
| Documentation only | Document → Ship |
| Security audit | Design (security) only |

### Handling Bugs Discovered Mid-Pipeline

When any agent discovers a bug, it creates a new issue and references it:

```bash
# Agent creates a new bug issue
gh issue create \
  --repo OWNER/REPO \
  --title "Bug: clipboard clear fails on timeout" \
  --label "type: bug" --label "priority: high" \
  --body "## Steps to Reproduce\n..."

# Agent comments on current issue
gh issue comment 42 --repo OWNER/REPO \
  --body "Discovered bug during implementation. Created #47."
```

The new bug issue enters the backlog. The engineering-lead adds it to the project and schedules it.

---

## Agent Frontmatter Reference

Every agent file starts with YAML frontmatter that configures its capabilities.

```yaml
---
description: <string>
mode: primary | subagent
model: <model-id>
temperature: <float 0.0-1.0>
tools:
  read: true | false
  glob: true | false
  grep: true | false
  bash: true | false
  write: true | false
  edit: true | false
  task: true | false
  webfetch: true | false
permission:
  edit: deny | allow
  bash:
    "<pattern>": allow | deny
  task:
    "<agent-name>": allow | deny
---
```

### Field Reference

| Field | Type | Description |
|-------|------|-------------|
| `description` | string | One-line summary shown in OpenCode's agent picker. Lead with what the agent owns. |
| `mode` | `primary` or `subagent` | `primary` = the agent you talk to directly. `subagent` = called via Task tool. One primary per project. |
| `model` | string | The LLM model ID. Use Opus for orchestrator and complex domain agents; Sonnet for test/doc/release. |
| `temperature` | float 0.0–1.0 | Controls determinism. Use `0.1` for most agents. Higher for UI/creative work. |
| `tools.*` | boolean | Explicitly enable/disable each tool. Always set all tools explicitly — do not rely on defaults. |
| `permission.edit` | `deny` or `allow` | Deny file edits even when `edit: true` in tools. Use on engineering-lead. |
| `permission.bash.*` | glob pattern | Allowlist/denylist specific bash commands. `"*": allow` for broad access. |
| `permission.task.*` | agent name | Allowlist which agents this agent can delegate to. Start with `"*": deny` then allowlist. |

### Tool Profiles by Agent Type

| Agent Type | read | glob | grep | bash | write | edit | task |
|------------|------|------|------|------|-------|------|------|
| Engineering Lead | false | false | false | (via permission) | false | false | (via permission) |
| Domain Agent | true | true | true | true | true | true | true |
| Advisory Agent | true | true | true | false | false | false | true |
| Document Agent | true | true | true | false | true | true | false |
| Release Agent | true | true | true | true | true | true | true |

### Model Guidelines

| Agent | Recommended Model | Reason |
|-------|-------------------|--------|
| Engineering Lead | `claude-opus-4.6` | Needs complex reasoning about delegation and prioritization |
| Domain (complex) | `claude-opus-4.6` | Deep implementation work, crypto, architecture |
| Domain (simple) | `claude-sonnet-4.6` | Straightforward implementation tasks |
| Advisory | `claude-opus-4.6` | Deep code analysis required |
| Test | `claude-sonnet-4.6` | Sufficient for test writing and running |
| Document | `claude-sonnet-4.6` | Sufficient for documentation work |
| Release | `claude-sonnet-4.6` | Straightforward git/CI operations |

### Temperature Guidelines

| Value | Behavior | Use for |
|-------|----------|---------|
| `0.0–0.1` | Very deterministic | Orchestration, code implementation, security review |
| `0.2–0.3` | Slight variation | Testing, documentation |
| `0.4–0.6` | Moderate creativity | UI design, creative work |

---

## CLAUDE.md

`CLAUDE.md` is the project context file loaded by OpenCode at the start of every session. It is **not agent-specific** — every agent reads it. It answers the question: "What project am I working in, and how does work get done here?"

### Why Every Project Needs One

Without `CLAUDE.md`, agents start each session with no context: they don't know the project's purpose, the GitHub Project number, the field IDs needed to update the board, or the session protocols. With it, every agent — including ones you add months later — immediately knows the full context.

### What Goes in CLAUDE.md

```markdown
# ProjectName -- AI Context

> **Purpose:** One-sentence description of what the project does.
> **Work tracking:** [GitHub Project "Name"](URL)

---

## Quick Start

1. Check GitHub Project for current sprint and open issues
2. Work in the repo root for code changes
3. All work must go through GitHub Issues -- no ad-hoc changes

---

## Session Maintenance Protocol

### Session Start Protocol

At the beginning of every session, before doing any work:

1. **Check project board state**
   ```bash
   gh project item-list PROJECT_NUMBER --owner OWNER --format json --limit 200
   gh issue list --repo OWNER/REPO --state open
   ```
2. **Identify interrupted work** -- Items with Status = "In Progress" were interrupted. Resume first.
3. **Enrich any new items** -- Check for items missing Agent, Effort, or Sprint fields.
   - Field IDs: Status (`PVTSSF_...`), Agent (`PVTSSF_...`), Effort (`PVTSSF_...`), Sprint (`PVTSSF_...`)
   - Status options: Todo=`abc12345`, In Progress=`def67890`, Done=`ghi11111`
   - Agent options: agent-name=`optionid`, ...
   - Project ID: `PVT_kwHO...`

### Session End Protocol

1. Comment on every issue touched this session with current status
2. Close completed issues
3. Set project board fields for all touched items

---

## Directory Structure

```
~/path/to/repo/
+-- CLAUDE.md
+-- README.md
+-- .opencode/
|   +-- agents/
|   +-- commands/
+-- (your project dirs)
```

## GitHub Resources

| Resource | Visibility |
|----------|------------|
| `owner/repo` | Public |
| GitHub Project #N "Name" | Private |

## Current State

- **Version:** v1.0.0
- **See GitHub Project for active work**
```

### The Field IDs Section

The most critical part of `CLAUDE.md` is the field IDs block in Session Maintenance Protocol. These are the GraphQL IDs for your GitHub Project's custom fields. The engineering-lead reads them to update issue status, agent assignment, effort, and sprint without prompting.

See [GitHub Project Setup](#github-project-setup) for how to get these IDs.

### CLAUDE.md vs Agent Files

| `CLAUDE.md` | Agent files |
|-------------|-------------|
| Project-wide context | Agent-specific role, tools, permissions |
| Read by all agents | Read by that agent only |
| One file, always at repo root | One file per agent in `.opencode/agents/` |
| Contains GitHub Project IDs and session protocols | Contains domain boundaries, standards, workflow |

---

## GitHub Project Setup

The agent system uses a GitHub Project V2 with four custom single-select fields. These fields are how the engineering-lead tracks what work exists, who owns it, and what state it's in.

### Required Fields

| Field | Type | Options |
|-------|------|---------|
| **Status** | Single select | Todo, In Progress, Done |
| **Agent** | Single select | One option per agent (e.g., vault-core, tui, security, test, document, release) |
| **Effort** | Single select | S, M, L |
| **Sprint** | Single select | Sprint 1, Sprint 2, ... |

### Setup Steps

**1. Create the project:**
```bash
gh project create --owner YOUR_USERNAME --title "My Project"
# Note the project number from output (e.g., "3")
```

**2. Add custom fields** — in the GitHub UI:
1. Open the project in the browser
2. Click `+` to add a field → **Single select**
3. Create each field with the options listed above

**3. Get field and option IDs** — needed for `CLAUDE.md`:
```bash
gh api graphql -f query='
{
  user(login: "YOUR_USERNAME") {
    projectV2(number: YOUR_PROJECT_NUMBER) {
      id
      fields(first: 20) {
        nodes {
          ... on ProjectV2SingleSelectField {
            id
            name
            options { id name }
          }
        }
      }
    }
  }
}' | jq .
```

The output gives you everything you need for `CLAUDE.md`:

```json
{
  "data": {
    "user": {
      "projectV2": {
        "id": "PVT_kwHOAr08hs4BSRTi",
        "fields": {
          "nodes": [
            {
              "id": "PVTSSF_lAHOAr08hs4BSRTizg_2sUk",
              "name": "Status",
              "options": [
                { "id": "f75ad846", "name": "Todo" },
                { "id": "47fc9ee4", "name": "In Progress" },
                { "id": "98236657", "name": "Done" }
              ]
            },
            {
              "id": "PVTSSF_lAHOAr08hs4BSRTizg_2sVc",
              "name": "Agent",
              "options": [
                { "id": "5ebb3a65", "name": "vault-core" },
                ...
              ]
            }
          ]
        }
      }
    }
  }
}
```

**4. Populate `CLAUDE.md`** with the IDs from the query output. See the template in [CLAUDE.md](#claudemd).

**5. Add issues to the project** when creating them:
```bash
gh issue create --repo OWNER/REPO --title "feat: add X" ...
# Output: https://github.com/OWNER/REPO/issues/42

gh project item-add PROJECT_NUMBER --owner OWNER \
  --url https://github.com/OWNER/REPO/issues/42
```

See [`docs/github-project-setup.md`](docs/github-project-setup.md) for full reference including `gh project item-edit` usage.

---

## Quick Start: Adding Agents to a New Project

Follow these steps to add the agent system to an existing repo.

### Step 1: Create the `.opencode/agents/` directory

```bash
mkdir -p .opencode/agents
mkdir -p .opencode/commands
```

### Step 2: Create your GitHub Project

```bash
gh project create --owner YOUR_USERNAME --title "Your Project"
```

Add the four custom fields (Status, Agent, Effort, Sprint) in the GitHub UI. Get the field IDs via the GraphQL query above.

### Step 3: Create `CLAUDE.md`

Copy [`CLAUDE.md`](CLAUDE.md) from this repo and fill in the placeholders:

```bash
cp /path/to/opencode-agents/CLAUDE.md ./CLAUDE.md
# Edit: replace all {{PLACEHOLDER}} values with your project's values
```

Key values to fill in:
- `{{REPO_OWNER}}` / `{{REPO_NAME}}` — your GitHub repo
- `{{GITHUB_PROJECT_NUMBER}}` — the project number (from step 2)
- `{{PROJECT_ID}}` — the `PVT_kw...` ID (from the GraphQL query)
- `{{FIELD_ID_STATUS}}`, `{{FIELD_ID_AGENT}}`, etc. — the `PVTSSF_...` IDs
- Status, Agent, Effort, Sprint option IDs (8-character hex strings)

### Step 4: Create the engineering-lead agent

Copy from [`examples/maestrovault/agents/engineering-lead.md`](examples/maestrovault/agents/engineering-lead.md) and customize:

- Update the `description` to reference your project name
- Update the GitHub repo references
- Update the agent team table to match your agents
- Update the delegation table

### Step 5: Define your domain agents

For each major domain in your project, create an agent file:

1. **Identify your domains** — look at your directory structure. Natural domain boundaries are: separate packages, separate concerns (CLI vs storage vs UI), separate tech stacks.

2. **Create the agent file**:
   ```bash
   cp examples/maestrovault/agents/vault-core.md .opencode/agents/my-domain.md
   ```

3. **Customize it**:
   - Set `description` to describe what this agent owns
   - List the exact directories in the **Domain Boundaries** section
   - Define coding standards for this domain
   - Add build/test commands

4. **Add the agent's name as an option** in your GitHub Project's `Agent` field.

### Step 6: Add cross-cutting agents

Copy these from the examples directory:
- `test.md` — customize test commands for your language/framework
- `document.md` — customize with your docs structure
- `release.md` — customize with your git workflow and CI/CD setup

### Step 7: Add advisory agents (optional)

Add advisory agents for specialized review needs:
- `security.md` — for security-sensitive projects
- `architecture.md` — for complex systems needing design review
- `cli-architect.md` — for CLI tools needing command-design consistency

### Step 8: Test your setup

Open OpenCode in your repo and invoke the engineering-lead:

```
@engineering-lead Check the project board and tell me what's in progress.
```

It should run `gh project item-list` and report back. If it does, your setup works.

### Step 9: Create your first ticket

```bash
gh issue create \
  --repo OWNER/REPO \
  --title "feat: implement first feature" \
  --label "type: feature" --label "priority: high" \
  --body "## Task\n\n...\n\n## Acceptance Criteria\n\n- [ ] ..."

gh project item-add PROJECT_NUMBER --owner OWNER --url ISSUE_URL
```

Then tell the engineering-lead: `"Work on issue #1."`

---

## Repo Contents

```
opencode-agents/
+-- README.md                        <- This file
+-- CLAUDE.md                        <- Template CLAUDE.md with placeholders
+-- .opencode/
|   +-- agents/
|       +-- engineering-lead.md      <- Template engineering-lead agent
+-- docs/
|   +-- frontmatter-reference.md     <- Full frontmatter field reference
|   +-- github-project-setup.md      <- GitHub Project V2 setup guide
|   +-- workflow-patterns.md         <- Delegation, pipeline, and resumption patterns
+-- examples/
    +-- maestrovault/                <- 7-agent example (Go CLI secrets manager)
    |   +-- README.md                <- Project overview and agent team table
    |   +-- CLAUDE.md                <- Filled-in CLAUDE.md (with real field IDs redacted)
    |   +-- agents/
    |   |   +-- engineering-lead.md
    |   |   +-- vault-core.md        <- Domain: CLI, crypto, storage, API
    |   |   +-- tui.md               <- Domain: Bubble Tea terminal UI
    |   |   +-- security.md          <- Advisory: security review
    |   |   +-- test.md              <- Cross-cutting: tests
    |   |   +-- document.md          <- Cross-cutting: docs
    |   |   +-- release.md           <- Cross-cutting: git/CI
    |   +-- commands/
    |       +-- plan.md              <- /plan command
    |       +-- release.md           <- /release command
    +-- devopsmaestro/               <- 13-agent example (multi-repo DevOps toolkit)
        +-- README.md                <- Project overview and agent team table
        +-- CLAUDE.md                <- Filled-in CLAUDE.md
        +-- agents/
            +-- engineering-lead.md
            +-- dvm-core.md          <- Domain: core CLI and operators
            +-- nvim.md              <- Domain: Neovim integration
            +-- theme.md             <- Domain: color/theme system
            +-- terminal.md          <- Domain: terminal prompts
            +-- sdk.md               <- Domain: shared SDK interfaces
            +-- database.md          <- Cross-cutting: SQLite + migrations
            +-- architecture.md      <- Advisory: design patterns
            +-- cli-architect.md     <- Advisory: command design
            +-- security.md          <- Advisory: security review
            +-- test.md              <- Cross-cutting: tests
            +-- document.md          <- Cross-cutting: docs
            +-- release.md           <- Cross-cutting: git/CI
```

### Docs Reference

| File | Contents |
|------|----------|
| [`docs/frontmatter-reference.md`](docs/frontmatter-reference.md) | Every frontmatter field explained with examples, common profiles, full agent examples |
| [`docs/github-project-setup.md`](docs/github-project-setup.md) | Step-by-step: create project, add fields, get IDs, use `gh project item-edit` |
| [`docs/workflow-patterns.md`](docs/workflow-patterns.md) | Ticket-driven loop, delegation patterns, inter-agent communication, resumption, error handling |

---

## Real-World Examples

### MaestroVault — 7 Agents

[`examples/maestrovault/`](examples/maestrovault/)

A macOS-first CLI secrets manager with AES-256-GCM encryption, Keychain-backed master key, Bubble Tea TUI, and REST API. Clean separation between a security-sensitive core and a UI layer.

**Agent team:**

| Agent | Type | Owns |
|-------|------|------|
| `engineering-lead` | Primary | GitHub Project, issue delegation |
| `vault-core` | Domain | `cmd/`, `internal/` (crypto, keychain, store, api), `pkg/client/` |
| `tui` | Domain | `internal/tui/` — Bubble Tea UI |
| `security` | Advisory | Encryption correctness, keychain usage, API auth |
| `test` | Cross-cutting | All `*_test.go` files |
| `document` | Cross-cutting | `docs/`, `README.md`, MkDocs site |
| `release` | Cross-cutting | Git operations, GoReleaser, CI/CD |

**What makes this example useful:**
- Shows how to handle security-sensitive domains with a dedicated advisory agent
- Demonstrates the design → security-review → implement → verify pipeline
- Good baseline for any Go project with 1-2 domain agents

---

### DevOpsMaestro — 13 Agents

[`examples/devopsmaestro/`](examples/devopsmaestro/)

A multi-repo DevOps toolkit spanning a core CLI, Neovim integration, theme system, terminal prompts, shared SDK, and a SQLite database layer. Significantly more complex, with multiple advisory agents and cross-cutting domain boundaries.

**Agent team:**

| Agent | Type | Owns |
|-------|------|------|
| `engineering-lead` | Primary | GitHub Project, issue delegation |
| `dvm-core` | Domain | `cmd/`, `models/`, `operators/`, `builders/`, `render/`, `pkg/` |
| `nvim` | Domain | MaestroNvim, `pkg/nvimbridge/`, `cmd/nvp/` |
| `theme` | Domain | MaestroTheme, `pkg/themebridge/`, `pkg/colorbridge/` |
| `terminal` | Domain | MaestroTerminal, `pkg/terminalbridge/`, `cmd/dvt/` |
| `sdk` | Domain | MaestroSDK, MaestroPalette — shared interfaces |
| `database` | Cross-cutting | `db/`, `migrations/sqlite/` |
| `architecture` | Advisory | Design patterns, interfaces, decoupling |
| `cli-architect` | Advisory | kubectl patterns, commands, flags |
| `security` | Advisory | Vulnerabilities, credentials, containers |
| `test` | Cross-cutting | All `*_test.go` files |
| `document` | Cross-cutting | All docs, CHANGELOG, `docs/` site |
| `release` | Cross-cutting | Git, CI/CD, Homebrew tap |

**What makes this example useful:**
- Shows how to scale the pattern to a large, multi-repo ecosystem
- Demonstrates multiple advisory agents for different concerns (architecture, CLI design, security)
- Shows `database` as a cross-cutting domain agent (not advisory, not feature-domain)
- Good reference for projects with 5+ domain agents or complex advisory pipelines

---

## Contributing

This is a template repo. If you build an agent system for a new project type and want to contribute it as an example, open a PR adding it to `examples/` with a `README.md` that describes the project type, agent count, and what patterns it demonstrates.

---

## License

MIT
