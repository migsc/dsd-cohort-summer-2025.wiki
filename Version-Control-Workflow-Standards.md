This document defines our **branch naming conventions** and our **process for making clean, organized commits**. Following this workflow ensures that our work is easy to track, review, and maintain.

## Branch Naming Convention

All branches **must include the Jira ticket number** so that Jira can automatically link the branch to the issue.

### Format

```
TICKET-XX/brief-description
```

### Examples

```
CHRT-14/user-signup
CHRT-08/fix-header-bug
CHRT-02/update-readme
```

### Tips

- Use **hyphens** to separate words (not spaces or underscores).
- Use **lowercase** for the description part.
- If your branch touches multiple issues (rare), include the primary ticket:
  ```
  CHRT-14-CHRT-15/auth-and-signup
  ```
- Avoid vague names like `update`, `misc-changes`, or `final`.

> This naming convention is **common in many engineering teams**. It allows Jira to auto-link branches and gives reviewers better context.

## Best Practices For Commits

A clean Git history is a joy to work with. Here's how to write good commits on your branch:

### 1. Write Small, Focused Commits

- Each commit should do **one thing only** (add feature, fix bug, update docs).
- This makes reviews easier and history more readable.

### 2. Use Meaningful Commit Messages

Recommended format:

```
CATEGORY: Short summary of change (TICKET-XX)
```

Examples:

```
FEAT: Add signup form layout (CHRT-14)
FIX: Prevent crash on empty input (CHRT-08)
CHORE: Update ESLint config (CHRT-04)
```

You don’t need to use the exact same categories as PRs, nor is uppercase/lowercase important, but be consistent.

### 3. Make Regular Commits

- Don’t wait until the end of the day to commit everything.
- Commit logical chunks as you finish them before starting the next thing.

### 4. Reference the Jira Ticket

- Every commit should contain the **ticket number** so it shows up in Jira.
- Put it at the end of the subject line or in the body.

### 5. Open a PR from the **Pull requests** tab on the on the Github repo's web page.

---

## 🔄 Typical Workflow

```bash
# 1. Create a new branch from main
git checkout main
git pull
git checkout -b DSD-14/user-signup

# 2. Work on your feature
# ...

# 3. Commit your changes
git add .
git commit -m "FEAT: Add signup UI with validation (CHRT-14)"

# 4. Push your changes
git push -u origin DSD-14/user-signup
```

---

## 🚫 What to Avoid

- ❌ Branches without ticket numbers (e.g. `signup-fix`)
- ❌ Giant commits with unrelated changes
- ❌ Vague messages like `fixed stuff` or `wip`
- ❌ Pushing directly to `main` (disabled by default)
