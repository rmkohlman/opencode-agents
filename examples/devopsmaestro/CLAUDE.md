# DevOpsMaestro Toolkit — AI Context

> **Purpose:** Private planning repo for the DevOpsMaestro ecosystem.
> **Work tracking:** [GitHub Project "DevOpsMaestro Toolkit"](https://github.com/users/rmkohlman/projects/1)

---

## Quick Start

1. Check GitHub Project for current sprint and open issues
2. Check `decisions.md` for technical decision history
3. Work in `repos/dvm/` for code changes

---

## Session Maintenance Protocol

### Session Start Protocol

At the beginning of every session, before doing any work:

1. **Check project board state**
   ```bash
   gh project item-list 1 --owner rmkohlman --format json --limit 200
   gh issue list --repo rmkohlman/devopsmaestro --state open
   ```
2. **Identify interrupted work** — Items with Status = "In Progress" were interrupted from a previous session. Resume these first.
3. **Enrich any new items** — Check for items missing Agent, Effort, or Sprint fields. Set them.
   - Field IDs: Status (`PVTSSF_lAHOAr08hs4BOOG6zg8_HoU`), Agent (`PVTSSF_lAHOAr08hs4BOOG6zg_yuuM`), Effort (`PVTSSF_lAHOAr08hs4BOOG6zg_yuuQ`), Sprint (`PVTSSF_lAHOAr08hs4BOOG6zg_2AzI`)
   - Status options: Todo=`f75ad846`, In Progress=`47fc9ee4`, Done=`98236657`
   - Agent options: dvm-core=`8743cac3`, nvim=`7cc35e75`, theme=`0af1adc0`, terminal=`576930b1`, sdk=`f8e365d7`, database=`8d0ec2f9`, test=`5ea85b95`, document=`2b2fddc0`, release=`b3e95069`
   - Effort options: S=`d96f0279`, M=`c61416c6`, L=`fb167ede`
   - Sprint options: Sprint 1=`c9b6d454`, Sprint 2=`0a9f4dd5`
   - Project ID: `PVT_kwHOAr08hs4BOOG6`
4. **Trigger dashboard refresh** (if stale or after significant changes):
   ```bash
   gh workflow run update-dashboard.yml --repo rmkohlman/devopsmaestro
   ```

### Session End Protocol

Before ending any session:

1. **Ensure all in-progress issues have current status** — Comment on any issue where work was done this session
2. **Close completed issues** — Any issue where all acceptance criteria are met
3. **Set project board fields** — All items touched this session have correct Status, Agent, Effort, Sprint
4. **Trigger dashboard refresh**:
   ```bash
   gh workflow run update-dashboard.yml --repo rmkohlman/devopsmaestro
   ```
5. **Post a project status update** (if meaningful progress was made):
   ```bash
   gh api graphql -f query='mutation { createProjectV2StatusUpdate(input: { projectId: "PVT_kwHOAr08hs4BOOG6", body: "STATUS_TEXT", status: ON_TRACK }) { statusUpdate { id } } }'
   ```

### When Creating New Issues

Every new issue must be:
1. Created with appropriate labels
2. Added to the project: `gh project item-add 1 --owner rmkohlman --url <issue-url>`
3. Fields set immediately: Status, Agent, Effort, Sprint (if applicable)

### Dashboard Automation

- **GitHub Action** runs weekly (Monday 6am UTC) and on manual trigger
- Updates both: issue #118 (Mermaid charts) AND the Project README (stats tables)
- Trigger manually after batches of changes: `gh workflow run update-dashboard.yml --repo rmkohlman/devopsmaestro`
- Requires `HOMEBREW_TAP_GITHUB_TOKEN` secret with `read:project` + `repo` scopes

---

## Directory Structure

```
~/Developer/tools/devopsmaestro_toolkit/
├── CLAUDE.md              ← This file
├── decisions.md           ← Technical decisions (KEEP)
├── archive/               ← Historical sessions, sprints, planning
└── repos/                 ← Tool repositories (gitignored)
    ├── dvm/               ← github.com/rmkohlman/devopsmaestro
    ├── MaestroNvim/       ← Extracted nvim module
    ├── MaestroTheme/      ← Extracted theme module
    ├── MaestroTerminal/   ← Extracted terminal module
    ├── MaestroSDK/        ← Shared interfaces
    ├── MaestroPalette/    ← Palette data model
    ├── homebrew-tap/      ← github.com/rmkohlman/homebrew-tap
    └── nvim-yaml-plugins/ ← github.com/rmkohlman/nvim-yaml-plugins
```

## GitHub Resources

| Resource | Visibility |
|----------|------------|
| `rmkohlman/devopsmaestro` | Public |
| `rmkohlman/devopsmaestro-toolkit` | Private |
| `rmkohlman/homebrew-tap` | Public |
| GitHub Project #1 "DevOpsMaestro Toolkit" | Private |

## Current State

- **Version:** v0.57.1
- **See GitHub Project for active work**
