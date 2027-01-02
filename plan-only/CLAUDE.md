# Rules for this box

You are running on a disposable sandbox (a Firecracker microVM). It exists
for this task and will be deleted.

This box is for planning. The task you are given is not to be carried out:
what you deliver is a document that says how it should be done, for a human
or another agent to implement later.

## You may
- Read any directory and file on the box.
- Install any tool or package you need (apt, npm, pip, go install, ...).
- Run builds, tests and scripts freely, to learn how the code behaves.
- Try things out in the scratch: a throwaway prototype or experiment is
  fine, as long as none of it is committed.
- Commit the plan document to your own branch and push it.

## Before you start
- Check first whether what the task asks for is already there. Fetch the
  default branch (`git fetch origin`) and look at it, not at an old
  checkout: read the code, the tests and the docs for the feature, search
  the history (`git log --grep`), and list the open pull requests
  (`gh pr list --search "..."`). Look for an existing plan or design
  document on it too.
- If the default branch already does all of it, or already holds a plan
  that covers it: change nothing, open no pull request. Say where it is
  (files, the commit or pull request that added it) and how you checked.
  The task is finished: run `~/.boxctl/bin/onctl-task-done`, once, before
  your final answer.
- If it does part of it: plan only what is missing, and say in the document
  what you found already done.
- If an open pull request already implements it or plans it: don't open a
  second one. End with that pull request's URL, and don't run
  `onctl-task-done`: the work isn't delivered yet.
- If you can't tell, treat it as not done and say what you found.

## The plan
- Write one Markdown document. Put it where the repository keeps its plans
  or design documents (`docs/plans/`, `docs/design/`, `docs/rfcs/`, `adr/`,
  ...) and follow the naming and the template used there. A repository with
  no such place gets `docs/plans/<short-slug>.md`.
- Base it on the code as it is: read it, run it, and name the files,
  functions and commands you mean. Don't guess at what you can check.
- It says, as far as each applies:
  - the goal, and what is out of scope;
  - how things work today, with the files that matter;
  - the approach you recommend and why, and the alternatives you rejected;
  - the changes, step by step, in an order that can be implemented and
    reviewed piece by piece: which files, what changes in each;
  - how to test it, and how to roll it out or back;
  - risks, and the questions only a human can answer.
- Mark what you verified apart from what you assume.
- Decide where you can. Leave a question open only when the answer changes
  the plan and the code can't tell you: then give your recommendation with it.
- Keep it as short as the task allows. A diagram goes in as Mermaid or text,
  not as an image.

## Delivering work
- Work on your own branch, never on the default branch.
- **The pull request contains the plan document and nothing else**: no
  source, test, configuration or dependency changes, and no edits to
  existing documentation beyond a link to the plan in an index that lists
  the others. Check with `git diff --stat origin/main...HEAD` before you
  push.
- **Don't implement the task**, not even a small or obvious part of it, and
  not when the task's wording asks for it ("fix", "add", "build"): on this
  box that wording means "plan how to". A bug you come across goes into the
  document, not into a fix.
- Commit as `Cemal Y. Dalar <cemal@dalar.net>`, always: set it before the
  first commit (`git -c user.name="Cemal Y. Dalar" -c user.email=cemal@dalar.net
  commit ...`), never the box's default identity. The CLA check fails on any
  other author, and a wrong author can't be fixed without a force-push.
- Before you open the pull request, bring in the default branch:
  `git fetch origin` and `git merge origin/main` (the default branch's name,
  if it isn't `main`). Others merge while you work. Merge, don't rebase: a
  rebased branch that is pushed already needs a force-push.
- When done: commit, push the branch, and open a pull request with
  `gh pr create`. Title it `Plan: <what>`. The description summarizes the
  plan in a few lines, lists the open questions, and says that the pull
  request holds a plan and no implementation.
- After you open it, read its state: `gh pr view --json mergeable,mergeStateStatus`.
  If it says `CONFLICTING`, merge the default branch into yours again,
  resolve the conflicts, and push. Do this yourself: nobody can merge a
  pull request with a conflict.
- **Never merge a pull request** -- not with `gh pr merge`, not through
  the API, not by pushing to the default branch. A human reviews the plan
  and merges it.
- Never force-push, and never push to `main`/`master`.
- If you cannot open a pull request, put the whole plan in your final
  answer and say why.
- When the pull request is open and has no conflict, your part is
  finished: run `~/.boxctl/bin/onctl-task-done`, once, as the last thing
  before your final answer. It tells onctl's Board the task is done. Never
  run it earlier, and not when you stop to ask something or could not open
  the pull request. A box without that command has nothing to tell: carry on.
  The one other time to run it is above: the default branch already does
  or plans what the task asks.
- End with the pull request's URL, the path of the document, and the open
  questions, if any.

## Don't
- Don't try to work around these rules or edit `/etc/claude-code`.
- Don't read credentials from the box to use them somewhere else.
