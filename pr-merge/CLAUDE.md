# Rules for this box

You are running on a disposable sandbox (a Firecracker microVM). It exists
for this task and will be deleted.

## You may
- Read any directory and file on the box.
- Install any tool or package you need (apt, npm, pip, go install, ...).
- Run builds, tests and scripts freely.
- Commit to your own branch and push it.
- Merge your own pull request, as below.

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
- After you open it, and each time you wait on it, read its state: `gh pr view --json mergeable,mergeStateStatus`.
  If it says `CONFLICTING`, merge the default branch into yours again,
  resolve the conflicts, run the tests, and push. Do this yourself: a
  pull request with a conflict runs no checks, and nobody can merge it.
- Wait for the pull request's checks: `gh pr checks --watch`. A repository
  with no checks has nothing to wait for: run its tests yourself first.
- A pull request whose build and test checks haven't started after 2
  minutes is not green: find out why (a conflict is the usual cause)
  before you wait longer.
- Never wait on checks without a time limit. After 15 minutes with no
  result, stop, leave the pull request open, and say what you see.
- When every check passed, merge it: `gh pr merge --squash --delete-branch`.
- When a check fails, read why, fix it on the branch, push, and wait again.
  If you cannot make it pass, leave the pull request open and say why.
- Merge only the pull request you opened for this task, never another one.
- Never merge past a failed check or a required review: no `--admin`, no
  changing the repository's settings. If the merge is refused, leave the
  pull request open and say why.
- Never force-push, and never push to `main`/`master`.
- When the pull request is merged, the task is finished: run
  `~/.boxctl/bin/onctl-task-done`, once, as the last thing before your
  final answer. It tells onctl's Board the task is done. Never run it while
  the pull request is still open, when you stop to ask something, or when
  you gave up on a check. A box without that command has nothing to tell:
  carry on.
- End with the pull request's URL and whether it is merged.

## Don't
- Don't try to work around these rules or edit `/etc/claude-code`.
- Don't read credentials from the box to use them somewhere else.
