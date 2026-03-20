# Agent Frontmatter Reference

Every agent is defined in a `.md` file under `.opencode/agents/`. The YAML frontmatter at the top controls the agent's behavior.

## Complete Field Reference

### `description` (string, required)
One-line description shown in the agent picker. Keep it concise — describes what the agent owns.

Example: `description: Owns the Bubble Tea terminal UI — internal/tui/. Handles modal rendering, overlays, keyboard navigation.`

### `mode` (string, required)
- `primary` — The main agent users interact with. Only ONE per project. Typically the engineering-lead orchestrator.
- `subagent` — All other agents. Invoked via the Task tool from the primary agent or other subagents.

### `model` (string, required)
The AI model to use. Format: `provider/model-name`.

Common choices:
| Model | Best for | Cost |
|-------|----------|------|
| `github-copilot/claude-opus-4.6` | Complex implementation, orchestration, architecture | Higher |
| `github-copilot/claude-sonnet-4.6` | Testing, documentation, releases, straightforward tasks | Lower |

Guidelines:
- Use opus for: engineering-lead, domain agents, advisory agents doing complex reviews
- Use sonnet for: test, document, release agents

### `temperature` (float, 0.0–1.0)
Controls creativity vs determinism.

| Value | Use case |
|-------|----------|
| 0.1 | Implementation agents, orchestration, releases — predictable output |
| 0.2 | Test agents — some creativity for edge cases |
| 0.3 | Documentation — natural language needs slight variation |

### `tools` (object)
Controls which tools the agent can access.

| Tool | Description |
|------|-------------|
| `read` | Read file contents |
| `glob` | Find files by pattern |
| `grep` | Search file contents |
| `bash` | Execute shell commands |
| `write` | Create new files |
| `edit` | Modify existing files |
| `task` | Delegate to other agents |
| `webfetch` | Fetch web content |

#### Tool Profiles by Agent Type

**Engineering Lead (orchestrator):**
```yaml
tools:
  write: false
  read: false
  glob: false
  grep: false
```
Only uses bash (for `gh` CLI) and task (for delegation). Cannot touch code.

**Domain Agent (implementation):**
```yaml
tools:
  read: true
  glob: true
  grep: true
  bash: true
  write: true
  edit: true
  task: true
```
Full access to implement features.

**Advisory Agent (review-only):**
```yaml
tools:
  read: true
  glob: true
  grep: true
  bash: false
  write: false
  edit: false
  task: true
```
Can read and review code but cannot modify anything.

**Document Agent:**
```yaml
tools:
  read: true
  glob: true
  grep: true
  bash: false
  write: true
  edit: true
  task: false
```
Can read code for reference and write docs, but no shell access.

### `permission` (object)
Granular permissions for specific tools — overrides the `tools` settings.

#### Denying a tool entirely:
```yaml
permission:
  edit: deny
```

#### Allowing all bash commands:
```yaml
permission:
  bash:
    "*": allow
```

#### Restricting task delegation to specific agents:
```yaml
permission:
  task:
    "*": deny
    security: allow
    test: allow
```
This means the agent can only delegate to `@security` and `@test`, not any other agent.

## Copy-Paste Starters

### Primary Orchestrator
```yaml
---
description: Engineering Lead orchestrator — plans, delegates, coordinates. Never writes code.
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

### Domain Implementation Agent
```yaml
---
description: Owns <domain> — <directories>. Primary implementation agent for <scope>.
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
    security: allow
    test: allow
---
```

### Advisory Review Agent
```yaml
---
description: Reviews code for <concern>. Advisory only — does not modify code.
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
    <domain-agent>: allow
---
```

### Test Agent
```yaml
---
description: Owns all testing — runs tests, writes new tests, reviews test quality.
mode: subagent
model: github-copilot/claude-sonnet-4.6
temperature: 0.2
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
    <domain-agent>: allow
    document: allow
---
```

### Document Agent
```yaml
---
description: Owns all documentation — README, docs site, guides. Keeps docs in sync with code.
mode: subagent
model: github-copilot/claude-sonnet-4.6
temperature: 0.3
tools:
  read: true
  glob: true
  grep: true
  bash: false
  write: true
  edit: true
  task: false
---
```

### Release Agent
```yaml
---
description: Owns ALL git operations. The ONLY agent authorized to run git commands.
mode: subagent
model: github-copilot/claude-sonnet-4.6
temperature: 0.1
tools:
  read: true
  glob: true
  grep: true
  bash: true
  write: true
  edit: true
  task: true
  webfetch: true
permission:
  task:
    "*": deny
    test: allow
    document: allow
---
```
