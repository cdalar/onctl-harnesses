---
description: Write the plan for a task as a document and open a pull request with it (no code changes, never merge)
---
Plan this, don't implement it: $ARGUMENTS

If the default branch already does it or already holds a plan for it, open
no pull request and say where it is. Otherwise: read the code the task
touches, then write one Markdown document as "The plan" in the box's rules
says, where the repository keeps its plans (`docs/plans/<short-slug>.md` if
it has no such place). Commit only that document on the current branch
(refuse if it is the default branch), merge the default branch into it
(`git fetch origin`, `git merge origin/main`), check with `git diff --stat
origin/main...HEAD` that nothing else changed, push it with `git push -u
origin HEAD`, and open a pull request with `gh pr create`, titled `Plan:
<what>`. The body needs a "## Summary" of the plan, its "## Open questions",
and a line saying it holds no implementation. If `gh pr view --json
mergeable` says `CONFLICTING`, merge the default branch again, resolve the
conflicts and push. Do not merge it. Once it is open without a conflict, run
`~/.boxctl/bin/onctl-task-done` if the box has it. Print the PR URL and the
document's path.
