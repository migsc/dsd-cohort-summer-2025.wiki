## Titling Your PRs

All PR titles must follow the format:

```
CATEGORY: Short description of what the PR does (TICKET-XX)
```

Where TICKET-XX is the ticket number of the JIRA ticket you're working on. 

**Examples:**

- `FEAT: Add user signup flow (CHRT-12)`
- `BUG: Fix crash on invalid input (CHRT-17)`
- `CHORE: Update dependencies (CHRT-05)`
- `DOCS: Add README instructions (CHRT-02)`


### Accepted Categories

You’re free to choose whichever labels make sense to you, but be consistent. Here are some common ones:

| Category | Purpose                                        |
|----------|------------------------------------------------|
| `FEAT` / `FEATURE` | Adds a new user-facing feature               |
| `FIX` / `BUG`      | Fixes a bug or error                         |
| `CHORE`            | Maintenance or housekeeping work             |
| `DOCS`             | Documentation updates                        |
| `REFACTOR`         | Code restructuring with no behavior changes  |
| `TEST`             | Adds or updates test coverage                |
| `STYLE`            | Code formatting, spacing, linting only       |

> The ticket number from Jira (e.g., `DSD-14`) is **required** in parentheses at the end of the title.
---

### Git Workflow: Creating a Feature Branch

1. Switch to the develop branch

First, ensure you're on the develop branch as your base:
```bash
git checkout develop
```

2. Pull the latest changes

Sync your local develop branch with the remote repository:
```bash
git checkout origin develop
```
Note: This should pull from develop, not main, to ensure you have the latest development changes.

3. Create and switch to your feature branch

Create a new branch following the naming convention:

Example: 
```bash
git checkout -b CHRT-123-some-feature
```

4. Verify your branch
Confirm you're on the correct branch:
```bash
git branch
```
The current branch will be highlighted with an asterisk (*).

5. Start working
You're now ready to make changes to your code. Remember to commit frequently with descriptive messages:
```bash
git add .
git commit -m "chore: add dependencies for feature"
```