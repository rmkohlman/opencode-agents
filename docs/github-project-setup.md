# GitHub Project Setup

## Why You Need a GitHub Project

The agent system uses a GitHub Project V2 as the single source of truth for all work. The project board tracks:
- What work exists (issues)
- Who owns it right now (Agent field)
- What state it's in (Status field)
- How big it is (Effort field)
- When it's planned (Sprint field)

Without this, the engineering-lead has no way to assign work to agents or track progress across sessions.

## Step 1: Create the Project

```bash
# Create a new project (user-owned)
gh project create --owner YOUR_USERNAME --title "Your Project Name"
```

Note the project number from the URL (e.g., `https://github.com/users/YOUR_USERNAME/projects/2` → number is `2`).

## Step 2: Add Custom Fields

You need 4 custom fields. Create them in the GitHub UI (Project → Settings → Custom fields):

### Status (Single select)
Options:
- `Todo`
- `In Progress`
- `Done`

### Agent (Single select)
One option per agent in your team. Examples:
- `vault-core`
- `tui`
- `security`
- `test`
- `document`
- `release`

### Effort (Single select)
Options:
- `S` — Small, less than a session
- `M` — Medium, one session
- `L` — Large, multiple sessions

### Sprint (Single select)
Options:
- `Sprint 1`
- `Sprint 2`
- (add as needed)

## Step 3: Get Field IDs

You need the internal IDs to update fields programmatically with `gh`. Run this GraphQL query:

```bash
gh api graphql -f query='
{
  user(login: "YOUR_USERNAME") {
    projectV2(number: YOUR_PROJECT_NUMBER) {
      id
      fields(first: 20) {
        nodes {
          ... on ProjectV2Field {
            id
            name
          }
          ... on ProjectV2SingleSelectField {
            id
            name
            options {
              id
              name
            }
          }
        }
      }
    }
  }
}'
```

This returns something like:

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
                { "id": "f56726be", "name": "tui" }
              ]
            }
          ]
        }
      }
    }
  }
}
```

## Step 4: Record IDs in CLAUDE.md

Store all field and option IDs in your project's `CLAUDE.md` so the engineering-lead agent can use them:

```markdown
## GitHub Project Field IDs

- Project ID: `PVT_kwHOAr08hs4BSRTi`
- Field IDs:
  - Status: `PVTSSF_...`
  - Agent: `PVTSSF_...`
  - Effort: `PVTSSF_...`
  - Sprint: `PVTSSF_...`
- Status options: Todo=`f75ad846`, In Progress=`47fc9ee4`, Done=`98236657`
- Agent options: vault-core=`5ebb3a65`, tui=`f56726be`, ...
- Effort options: S=`...`, M=`...`, L=`...`
- Sprint options: Sprint 1=`...`
```

## Step 5: Common Operations

### Add an issue to the project
```bash
gh project item-add PROJECT_NUMBER --owner YOUR_USERNAME --url ISSUE_URL
```

### Get the item ID for an issue
```bash
gh project item-list PROJECT_NUMBER --owner YOUR_USERNAME --format json
```

### Update a field on an item
```bash
gh project item-edit \
  --project-id PROJECT_ID \
  --id ITEM_ID \
  --field-id FIELD_ID \
  --single-select-option-id OPTION_ID
```

### Full example: Create issue, add to project, set all fields
```bash
# 1. Create the issue
ISSUE_URL=$(gh issue create --repo OWNER/REPO --title "feat: new feature" --body "spec here" | tail -1)

# 2. Add to project
gh project item-add PROJECT_NUMBER --owner OWNER --url $ISSUE_URL

# 3. Get the item ID
ITEM_ID=$(gh project item-list PROJECT_NUMBER --owner OWNER --format json | \
  python3 -c "import sys,json; items=json.load(sys.stdin)['items']; print(next(i['id'] for i in items if 'new feature' in i.get('title','')))")

# 4. Set fields
gh project item-edit --project-id PROJECT_ID --id $ITEM_ID \
  --field-id STATUS_FIELD_ID --single-select-option-id IN_PROGRESS_OPTION_ID
gh project item-edit --project-id PROJECT_ID --id $ITEM_ID \
  --field-id AGENT_FIELD_ID --single-select-option-id VAULT_CORE_OPTION_ID
gh project item-edit --project-id PROJECT_ID --id $ITEM_ID \
  --field-id EFFORT_FIELD_ID --single-select-option-id MEDIUM_OPTION_ID
```
