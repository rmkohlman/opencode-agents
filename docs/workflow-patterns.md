# Workflow Patterns

Common patterns for agent-driven development.

## Delegation Patterns

### How the Engineering Lead Routes Work

The engineering-lead never implements — it creates tickets and delegates:

1. User requests a feature
2. Engineering-lead creates a GitHub Issue with acceptance criteria
3. Adds issue to project board, sets Agent field to the target agent
4. Delegates via Task tool, passing the issue number
5. Agent reads its ticket, does the work, comments on the ticket with results
6. Engineering-lead reviews, reassigns Agent field to next agent in pipeline

### The Agent Self-Service Model

Agents are NOT passive — they actively manage their own tickets:
- **Read their ticket** for context and acceptance criteria
- **Comment on their ticket** with progress, findings, decisions
- **Create new issues** when they discover bugs during their work
- **Return a summary** to the engineering-lead when done

This means the engineering-lead does NOT play telephone between agents. Each agent's output persists as issue comments for the next agent to read.

## Inter-Agent Communication

Agents communicate via GitHub Issue comments. This creates a persistent knowledge chain:

```
Issue #42: "Add dark mode toggle"

Comment 1 (by @security):
  "Reviewed theme storage approach. No concerns — theme preference 
   is not sensitive data. Approved."

Comment 2 (by @test):
  "Wrote 8 tests for ThemeProvider. All currently failing (TDD Phase 2).
   Tests cover: toggle, persistence, system preference detection."

Comment 3 (by @tui):
  "Implemented dark mode toggle. All 8 tests passing. Files changed:
   internal/tui/theme.go, internal/tui/settings.go, styles.go"

Comment 4 (by @document):
  "Updated docs/tui.md with dark mode section. Updated README."
```

Each agent reads ALL previous comments before starting its work.

## Session Continuity

### Resuming Interrupted Work

Sessions can be interrupted at any time. The system is designed for this:

1. **Check project board** for items with Status = "In Progress"
2. **Read issue comments** for the last agent's progress notes
3. **Resume from where it left off** — the comments contain everything needed

This is why commenting on tickets is mandatory, not optional.

### Session Start Protocol
```bash
# 1. Get all project items
gh project item-list PROJECT_NUMBER --owner OWNER --format json

# 2. Check for open issues
gh issue list --repo OWNER/REPO --state open
```

### Session End Protocol
1. Comment on any issue where work was done
2. Close completed issues
3. Update project board fields

## Common Pipelines

### Feature Pipeline (Full)
```
PHASE 1: DESIGN    → @security or @architecture reviews the approach
PHASE 2: TESTS     → @test writes failing tests (TDD)
PHASE 3: IMPLEMENT → @domain-agent implements (tests guide the work)
PHASE 4: VERIFY    → @test runs tests, @document updates docs
PHASE 5: SHIP      → @release commits, tags, pushes
```

### Bug Fix Pipeline (Short)
```
PHASE 1: IMPLEMENT → @domain-agent fixes the bug
PHASE 2: VERIFY    → @test adds regression test
PHASE 3: SHIP      → @release commits
```

### Documentation-Only Pipeline
```
PHASE 1: UPDATE    → @document writes/updates docs
PHASE 2: SHIP      → @release commits
```

### Security Review Pipeline
```
PHASE 1: REVIEW    → @security reviews code, comments findings
PHASE 2: FIX       → @domain-agent addresses findings
PHASE 3: VERIFY    → @security re-reviews
```

## Bug Discovery Flow

When any agent discovers a bug during their work:

1. Agent creates a new GitHub Issue:
   ```bash
   gh issue create --repo OWNER/REPO \
     --title "Bug: description" \
     --label "type: bug" \
     --body "Steps to reproduce, expected vs actual"
   ```
2. Agent comments on their current ticket noting the bug
3. Agent continues with their current task
4. Engineering-lead triages the new bug issue separately

This keeps the current work moving while capturing issues for later.

## TDD Workflow

The test agent plays a special role in TDD:

### Phase 2: Write Failing Tests
1. Engineering-lead assigns issue to @test
2. @test reads the spec, writes tests that define the expected behavior
3. All tests FAIL (nothing implemented yet)
4. @test comments on ticket: "8 tests written, all failing as expected"

### Phase 3: Implementation
1. Engineering-lead reassigns to @domain-agent
2. Domain agent reads the tests (they ARE the spec)
3. Implements until all tests pass
4. Comments: "All 8 tests passing. Implementation complete."

### Phase 4: Verify
1. Engineering-lead reassigns back to @test
2. @test runs full test suite with race detector
3. Checks coverage, edge cases
4. Comments: "All tests pass, coverage at 85%"

## When to Add More Agents

### Signs you need to split a domain agent:
- The agent's domain boundaries span 10+ directories
- Changes in one part of its domain rarely affect another part
- The agent's instructions are getting too long to be effective

### When advisory agents are worth it:
- Your project handles sensitive data (→ security agent)
- Your project has a complex CLI with many commands (→ cli-architect agent)
- Your project has multiple modules that need decoupling (→ architecture agent)

### Scaling from small to large:
| Project Size | Typical Agents |
|-------------|---------------|
| Small (1 binary, < 10 packages) | 4-5: lead, core, test, document, release |
| Medium (1 binary, 10-30 packages) | 6-8: lead, 2 domain, security, test, document, release |
| Large (multi-repo, 30+ packages) | 10+: lead, 4+ domain, 2+ advisory, test, document, release |

## Anti-Patterns

### ❌ Ad-hoc work without tickets
Never do work that isn't tracked in a GitHub Issue. The project board is the single source of truth.

### ❌ Engineering-lead writing code
The orchestrator delegates — it never implements. If it could write code, it would bypass the entire agent system.

### ❌ Agents delegating to themselves
An agent should never use the Task tool to call itself. If the work is in its domain, just do it.

### ❌ Skipping the comment step
Every agent MUST comment on its ticket. Without comments, the next agent in the pipeline has no context.

### ❌ One giant agent that does everything
If an agent owns too much, it can't focus. Split by domain boundaries.
