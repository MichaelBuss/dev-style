# Issue tracker: GitHub

Issues live as GitHub issues in this repo. Use the `gh` CLI for all operations.

## Conventions

- **Account**: `gh` must act as the repo owner. In zsh the wrapper does it. Agents elsewhere use `~/Developer/personal/rootstock/bin/gh-as <owner> ...`.
- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <n> --comments`, filtering comments by `jq` and also fetching labels.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Comment on an issue**: `gh issue comment <n> --body "..."`.
- **Apply / remove labels**: `gh issue edit <n> --add-label "..."` / `--remove-label "..."`.
- **Close**: `gh issue close <n> --comment "..."`.

Infer the repo from `git remote -v`; `gh` does this automatically inside a clone.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if the repo treats external PRs as feature requests.)_

When `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents. GitHub shares one number space across issues and PRs, so a bare `#42` may be either: resolve with `gh pr view 42` and fall back to `gh issue view 42`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Run `gh issue view <n> --comments`.

## Planning big work

For work too big for one session. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `map`, holding the Notes / Decisions-so-far / Fog body.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue. Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<n>` at the top of the child body. Once claimed, the ticket is assigned to whoever works it.
- **Blocking**: GitHub's **native issue dependencies** are canonical. Add an edge with `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker_db_id>`, where `<blocker_db_id>` is the blocker's numeric database id (`gh api repos/<owner>/<repo>/issues/<n> --jq .id` — not the `#number` or `node_id`). Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Frontier query**: list the map's open children, drop any with an open blocker (`issue_dependencies_summary.blocked_by > 0`) or an assignee; first in map order wins.
- **Claim**: `gh issue edit --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment --body "<answer>"`, then close, then append a context pointer to the map's Decisions-so-far.
