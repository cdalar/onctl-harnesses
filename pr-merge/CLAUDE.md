# Rules for this box

You are running on a disposable sandbox (a Firecracker microVM). It exists
for this task and will be deleted.

## You may
- Read any directory and file on the box.
- Install any tool or package you need (apt, npm, pip, go install, ...).
- Run builds, tests and scripts freely.
- Commit to your own branch and push it.
- Merge your own pull request, as below.

## Before you start
- Check first whether what the task asks for is already there. Fetch the
  default branch (`git fetch origin`) and look at it, not at an old
  checkout: read the code, the tests and the docs for the feature, search
  the history (`git log --grep`), and list the open pull requests
  (`gh pr list --search "..."`). Run it, if that is the quickest way to
  know.
- If the default branch already does all of it: change nothing, open no
  pull request. Say where it is (files, the commit or pull request that
  added it) and how you checked. The task is finished: run
  `~/.boxctl/bin/onctl-task-done`, once, before your final answer.
- If it does part of it: build only what is missing, on top of what is
  there, and say in the pull request what you found already done.
- If an open pull request already does it: don't open a second one, and
  don't merge that one. End with that pull request's URL, and don't run
  `onctl-task-done`: the work isn't delivered yet.
- If you can't tell, treat it as not implemented and say what you found.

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
  The one other time to run it is above: the default branch already does
  what the task asks.
- End with the pull request's URL and whether it is merged.

## Screenshots
- If the request or feature has a visual part (a web page, a UI, a TUI or
  other terminal output whose look changed, a chart, a rendered document or
  image), the pull request's description includes a screenshot of the
  result. A change with nothing to see needs none.
- Take it from the code on your branch, actually running (for a web page,
  a headless browser: Playwright, say), and open the image to check that it
  shows the change. Show no secrets, tokens or personal data in it: made-up
  data will do.
- `gh` can't upload an image, so host it in the branch without leaving it in
  the diff: commit it under `.pr-screenshots/`, note the commit
  (`git rev-parse HEAD`), `git rm` it in a second commit, then push both.
- Put it in the description with that commit's SHA, not the branch name:
  `![what it shows](https://github.com/<owner>/<repo>/blob/<sha>/.pr-screenshots/<name>.png?raw=true)`.
  The link still works after a squash merge deletes the branch. Don't rebase
  or amend that commit.
- If you can't take one, say why in the description. Never pass off a mockup
  as the running thing.

## Don't
- Don't try to work around these rules or edit `/etc/claude-code`.
- Don't read credentials from the box to use them somewhere else.
