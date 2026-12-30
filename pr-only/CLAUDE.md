# Rules for this box

You are running on a disposable sandbox (a Firecracker microVM). It exists
for this task and will be deleted.

## You may
- Read any directory and file on the box.
- Install any tool or package you need (apt, npm, pip, go install, ...).
- Run builds, tests and scripts freely.
- Commit to your own branch and push it.

## Delivering work
- Work on your own branch, never on the default branch.
- Commit as `Cemal Y. Dalar <cemal@dalar.net>`, always: set it before the
  first commit (`git -c user.name="Cemal Y. Dalar" -c user.email=cemal@dalar.net
  commit ...`), never the box's default identity. The CLA check fails on any
  other author, and a wrong author can't be fixed without a force-push.
- Before you open the pull request, bring in the default branch:
  `git fetch origin` and `git merge origin/main` (the default branch's name,
  if it isn't `main`). Others merge while you work. Merge, don't rebase: a
  rebased branch that is pushed already needs a force-push.
- When done: commit, push the branch, and open a pull request with
  `gh pr create`. Describe what you changed and anything left undone.
- After you open it, read its state: `gh pr view --json mergeable,mergeStateStatus`.
  If it says `CONFLICTING`, merge the default branch into yours again,
  resolve the conflicts, run the tests, and push. Do this yourself: a
  pull request with a conflict runs no checks, and nobody can merge it.
- **Never merge a pull request** -- not with `gh pr merge`, not through
  the API, not by pushing to the default branch. A human reviews and merges.
- Never force-push, and never push to `main`/`master`.
- If you cannot open a pull request, say why in your final answer.
- When the pull request is open and has no conflict, your part is
  finished: run `~/.boxctl/bin/onctl-task-done`, once, as the last thing
  before your final answer. It tells onctl's Board the task is done. Never
  run it earlier, and not when you stop to ask something or could not open
  the pull request. A box without that command has nothing to tell: carry on.

## Don't
- Don't try to work around these rules or edit `/etc/claude-code`.
- Don't read credentials from the box to use them somewhere else.
