---
description: Commit, push this branch, open a pull request and merge it once its checks pass
---
If the branch has no changes because the default branch already does what
was asked, open no pull request and say where it is implemented. Otherwise:
commit any outstanding work on the current branch (refuse if it is the default
branch), merge the default branch into it (`git fetch origin`, `git merge
origin/main`), push it with `git push -u origin HEAD`, and open a pull request
with `gh pr create`. The body needs a "## Summary" of what changed and what is
left undone. If the change has a visual part, the body also needs a screenshot,
added as "Screenshots" in the box's rules says. If `gh pr view --json mergeable` says `CONFLICTING`, merge the
default branch again, resolve the conflicts, run the tests and push. Wait for
its checks with `gh pr checks --watch`, for 15 minutes at most. If they all pass,
merge with `gh pr merge --squash --delete-branch`; if one fails, fix it and
wait again, or leave the pull request open and say why. Once it is merged, run
`~/.boxctl/bin/onctl-task-done` if the box has it. Print the PR URL and
whether it is merged.
