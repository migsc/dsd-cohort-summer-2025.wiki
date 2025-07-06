Writing clear, actionable tickets is one of the most important skills you can build in collaborative software development. Good tickets help your teammates understand the task, reduce back-and-forth, and keep the team moving efficiently.

Use this guide when creating new Jira tickets, especially during planning sessions or while grooming the backlog.

---

## 🎯 What Every Ticket Should Contain

| Field              | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| **Title**          | A short, specific summary of the task                                       |
| **Description**    | What is this ticket about? Why is it needed? What’s in and out of scope?   |
| **Acceptance Criteria** | A checklist of what needs to be true for the task to be considered "done" |
| **Ticket Type**    | Choose `Story`, `Task`, or `Bug`                                            |
| **Assignee**       | Who is responsible for this work?                                           |
| **Related Links**  | Designs, docs, Discord threads, GitHub issues, etc.                          |

---

## Title Guidelines

Your title should answer: **"What will be done?"**

✅ Good examples:
- `FEAT: Add signup form to login page`
- `FIX: Prevent crash when clicking submit twice`
- `CHORE: Set up GitHub Actions for CI`

❌ Avoid:
- `Final updates`
- `Stuff for sprint`
- `WIP`

---

## Description Format

### 1. **Context / Why**

Briefly explain the background or motivation.

> “Users currently have no way to reset their password. This feature adds a UI and hooks it up to the existing API.”

### 2. **Scope / What to Build**

Be specific. Include technical or functional expectations.

```markdown
- Add "Forgot Password?" link to login screen
- Display email form on click
- Submit request to `/api/reset-password`
- Show confirmation message on success
```

### 3. **Out of Scope** (optional)

Helps reduce assumptions.

> “No styling work is required in this story. No backend changes needed.”

---

## Acceptance Criteria

Define what "done" looks like. Use checkboxes.

```markdown
- [ ] Link is visible on login page
- [ ] Form accepts email input
- [ ] Form submits to API and handles errors
- [ ] Confirmation message appears
```

---

## 🐞 Bug Tickets

Use this format:

```markdown
**Expected:** Clicking submit shows a success message  
**Actual:** Clicking submit does nothing  

**Steps to reproduce:**
1. Go to login page
2. Enter credentials
3. Click submit
```

Include screenshots, console errors, or logs if helpful.

---

## Related Work

Link to:
- Figma files
- GitHub PRs
- Parent epics
- Other tickets this one blocks or is blocked by. Pro-tip: Use Jira's [linked work items](https://support.atlassian.com/jira-software-cloud/docs/link-issues/) feature.

---

## Tips

- Don’t assume people will remember what you said in a meeting — write it down.
- If you don’t know something, add a comment:  
  > “Unclear whether this will require new backend logic — will update after discussion.”
- Keep it simple and structured. This helps others pick up the work if you’re out.

---

## Jira Ticket Types (When to Use)

| Type   | Use When...                                                |
|--------|-------------------------------------------------------------|
| `Story` | You’re building a user-facing feature                     |
| `Task`  | You’re doing non-user work like setup, config, or cleanup |
| `Bug`   | Something is broken or behaving incorrectly                |
| `Chore` | (Optional) Minor dev tasks, like linting or dependency updates |

---

