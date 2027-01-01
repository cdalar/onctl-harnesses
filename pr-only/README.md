# pr-only

The agent may do anything on the box, but delivers work as a pull request
and never merges it. It first checks whether the default branch or an open
pull request already does what the task asks, and opens nothing if so. A task started from onctl's Board gets it by default.
When the change has a visual part, the pull request includes a screenshot.

    onctl agent --harness pr-only

The deny rules in `managed-settings.json` are a guardrail (the agent is root
on the box), and they match command text, not intent: a bare `git push` from
a checkout of `main` with an upstream set isn't in the list -- `CLAUDE.md`'s
"never work on the default branch" is what covers that. So also use branch
protection on `main`.
