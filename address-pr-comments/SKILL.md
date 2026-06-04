---
name: github-pr-comments
description: >-
  Addresses GitHub pull request review comments one at a time using the gh CLI.
  Fetches PR and comment threads, proposes a plan per comment, runs and updates
  tests, implements fixes in separate commits, and tracks progress. Use when
  the user asks to address PR comments, resolve review feedback, work through a
  PR review, or fix comments on a pull request.
---

# GitHub PR comment resolution

Resolve pull request review comments **one comment → one commit**. Use **`gh`** for all GitHub access. Do not use the browser unless `gh` fails and the user approves a fallback.

## Prerequisites

- `gh` installed and authenticated (`gh auth status` must succeed).
- Run git and test commands from the **repository root** of the PR branch.
- Discover project test commands from `README.md`, `AGENTS.md`, `pyproject.toml`, `package.json`, or `Makefile` before the first commit.

## Phase 1 — Resolve which PR

### If the user gave a PR number or URL

Parse owner/repo/number from input (e.g. `https://github.com/org/repo/pull/42` or `org/repo#42`).

### If no PR was provided

Run in parallel:

```bash
git branch --show-current
gh pr list --head "$(git branch --show-current)" --json number,title,url,state --limit 5
```

| Outcome | Action |
|---------|--------|
| Exactly one open PR for this branch | Show number, title, URL. **Ask for confirmation** before continuing. |
| Multiple PRs | List them; ask which to use. |
| No PR | Ask for the PR link or number. **Stop** until provided. |

After confirmation, set `PR_NUMBER`. Resolve repo with:

```bash
gh repo view --json nameWithOwner -q .nameWithOwner
```

## Phase 2 — Load comments and codebase context

### Fetch PR metadata and diff scope

```bash
gh pr view "$PR_NUMBER" --json title,url,baseRefName,headRefName,files,commits
gh pr diff "$PR_NUMBER"
```

Read only fields needed to act; do not dump full JSON into the conversation.

### Fetch review comments

Prefer unresolved review threads via GraphQL:

```bash
OWNER=$(gh repo view --json owner -q .owner.login)
REPO=$(gh repo view --json name -q .name)
gh api graphql -f query='
  query($owner: String!, $repo: String!, $pr: Int!) {
    repository(owner: $owner, name: $repo) {
      pullRequest(number: $pr) {
        reviewThreads(first: 100) {
          nodes {
            isResolved
            comments(first: 50) {
              nodes {
                id
                databaseId
                body
                path
                line
                author { login }
                createdAt
              }
            }
          }
        }
      }
    }
  }' -f owner="$OWNER" -f repo="$REPO" -F pr="$PR_NUMBER"
```

Fallback for inline review comments:

```bash
gh api "repos/$OWNER/$REPO/pulls/$PR_NUMBER/comments" --paginate
```

Also fetch general PR conversation comments if the review used top-level discussion:

```bash
gh pr view "$PR_NUMBER" --comments
```

**Filter**: skip resolved threads unless the user asks to include them.

### Build a comment queue

For each **unresolved** item, record:

| Field | Source |
|-------|--------|
| `id` | thread or comment id |
| `file` / `line` | path + line (if inline) |
| `author` | reviewer login |
| `body` | comment text |
| `status` | `pending` → `in_progress` → `done` / `skipped` |

Present a **numbered checklist** before starting fixes.

### Analyze codebase

For each pending comment:

1. Read cited file(s) and surrounding context.
2. Grep for related symbols, callers, and existing tests.
3. Decide: **fix**, **reply only** (no code change), or **ask user** if ambiguous.

Do not batch unrelated comments into one change set.

## Phase 3 — Per-comment loop (strict order)

Process comments **sequentially**. Do not start comment N+1 until comment N is committed (or explicitly **skipped** with user approval).

For the **current** comment only:

### Step A — Plan summary (required before edits)

Post this plan and wait for user approval if they asked to review plans; otherwise proceed after showing it:

```markdown
## Comment [N/total] — @author on `path:line`

**Reviewer said:** (one-line summary)

**Proposed change:**
- `path/to/file.py`: …
- `path/to/other.py`: …

**Tests to add/update:**
- `tests/test_foo.py`: new case for …
- (or) existing test `test_bar` — adjust expectation because …

**Test command:** `<project-specific command>`

**Commit message (draft):** `fix(scope): …`
```

### Step B — Implement

- Minimal diff that addresses **this** comment only.
- Match project conventions; read `AGENTS.md`, `.cursor/rules`, and folder-scoped guides if present.
- **Update or add tests** so the change is covered. Prefer extending existing test files and patterns over new frameworks.
- No drive-by refactors.

### Step C — Run tests (required before commit)

Run the project's test suite (or the narrowest relevant subset plus a quick smoke run if the full suite is slow). Examples:

```bash
# Python (poetry) — adjust flags to match repo pre-commit / CI
poetry run pytest tests/ -q --tb=short

# Node
npm test

# Go
go test ./...
```

| Result | Action |
|--------|--------|
| Fail | Fix code or tests; re-run until pass. **Do not commit.** |
| Pass | Proceed to commit. |

If no test command exists, note that in the plan and ask the user before committing.

### Step D — Commit (one comment = one commit)

```bash
git add <scoped files only — include test files>
git commit -m "$(cat <<'EOF'
fix(scope): address review — <short summary>

Refs: PR #<PR_NUMBER> comment on <path>:<line>
EOF
)"
```

Use a clear message consistent with recent commits in the repo (`git log -5 --oneline`).

### Step E — Mark progress

- Update the checklist: comment `done` or `skipped`.
- Show commit hash and one-line summary.
- Optionally draft a GitHub reply (post only if user wants):

```bash
gh api -X POST "repos/$OWNER/$REPO/pulls/$PR_NUMBER/comments" \
  -f body="Addressed in <sha>: …" -F in_reply_to=<comment_database_id>
```

Repeat until all comments are `done` or `skipped`.

## Phase 4 — Wrap-up

```bash
gh pr view "$PR_NUMBER" --json statusCheckRollup,mergeable,url
git log --oneline -n 20
```

Summarize:

- Comments addressed vs skipped (with reason)
- Commits created (one per comment)
- Tests run (command used)
- CI status on the PR
- Offer **`git push`** only when the user asks — never push by default

## Rules

| Rule | Detail |
|------|--------|
| One comment, one commit | Never combine two review threads in one commit |
| Tests before commit | Run tests after changes; commit only on green |
| Tests cover changes | Add or update tests for every behavioral fix |
| `gh` first | PR data, comments, diff, checks via CLI |
| Confirm PR when inferred | Branch-matched PR requires user OK |
| Plan before code | Always show the plan summary for the current comment |
| Scope | Fix only what the comment requires |
| Secrets | Never commit `.env`, tokens, PAT files, or credentials |
| Push | Do not push unless the user explicitly requests it |
| Read minimal GH output | Comment bodies and locations only — not full API dumps |

## Skip / disagree

If a comment is wrong or out of scope:

1. Explain why in the plan summary.
2. Mark `skipped` only after user agrees.
3. Optional: draft a `gh` reply for the user to post.

## Example invocation

User: "Address PR comments on this branch"

Agent: finds PR #123 → user confirms → lists 4 unresolved threads → for comment 1: plan → implement + tests → pytest green → commit → repeat → summary + offer to push.
