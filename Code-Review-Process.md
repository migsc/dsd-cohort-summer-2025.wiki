Our team uses **code reviews** not just to catch bugs, but to ensure high-quality, consistent, and maintainable code. This is an important skill for working in a professional environment, and we should take it seriously.

## Guidelines for Feedback

Each Pull Request (PR) **must be reviewed by at least two team members** before it can be merged. **Both reviewers** must explicitly approve the PR.

Reviewers should look for the following before approving:

- [ ] Does the code **do what it says it does**?
- [ ] Is it **readable**, with clear variable/function names?
- [ ] Are there **any bugs or possible side effects**?
- [ ] Are edge cases and error conditions handled?
- [ ] Are **comments and documentation** included when appropriate?
- [ ] Is the code **consistent with our project’s style** and structure?

You should treat each code review like it’s a production release at your job. In a real-world scenario, screwing up might mean getting reprimanded or fired from your job. While you won’t actually be fired here, adopting this mindset will help you build habits that matter. Some good rules to follow when giving and receiving feedback:

- It’s better to **ask questions** than to make assumptions.
- You are encouraged to leave **constructive suggestions** or ask for clarification. Always assume **positive intent** when receiving feedback.
- If you need to get on a call with participants, make sure that your takeaways are documented in the comments so that there is a clear paper trail.
- Avoid saying things like "looks good to me" without actually reviewing the code.
- Aim to get your PRs **reviewed within 24–48 hours** and communicate in Discord if you need someone to review.
- Keep PRs **as small and focused as possible**, and write **clear commit messages**.

## Pull Request Titles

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

> ✅ The ticket number from Jira (e.g., `DSD-14`) is **required** in parentheses at the end of the title.

---

## 🌿 Branch Naming Convention

All branches must include the **Jira ticket number** so that Jira can automatically link the branch to the correct issue.

**Format:**

```
TICKET-XX/brief-description
```

**Examples:**

- `DSD-14/user-signup`
- `DSD-08/fix-header-bug`
- `DSD-02/update-readme`

This is a **common practice in many companies**, and it helps:
- Track PRs and commits in Jira
- Automatically show progress in the Jira board
- Keep history searchable and organized

---

## 💡 Tips

- Use **hyphens instead of spaces** in branch names.
- If a branch includes multiple Jira tickets (rare), include the primary one first:  
  `DSD-14-DSD-15/auth-and-signup`
- Avoid long or vague titles like `updates` or `final`
