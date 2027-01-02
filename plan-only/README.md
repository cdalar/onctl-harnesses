# plan-only

The agent doesn't carry the task out: it reads the code, works out how the
task should be done, and writes that down as one Markdown document. It
delivers the document as a pull request that contains nothing else, and
never merges it. Use it to get a plan reviewed before anyone builds it, or
to hand the plan to a `pr-only` or `pr-merge` task afterwards.

    onctl board add --harness plan-only "..."
    onctl agent --harness plan-only

The document goes where the repository keeps its plans or design documents,
or to `docs/plans/<short-slug>.md`. It covers the goal, how things work
today, the recommended approach and the rejected ones, the changes step by
step, testing and rollout, risks, and the questions left for a human. Like
`pr-only`, the agent first checks whether the default branch or an open pull
request already does (or plans) what the task asks, and opens nothing if so.

The agent may still run builds, tests and throwaway experiments on the box,
to base the plan on how the code behaves: it just commits none of that.
`/write-plan <task>` does the whole thing in an interactive session.

"The plan and nothing else" is a rule in `CLAUDE.md`, not something the
settings enforce: a permission rule can't tell a plan from code. The deny
rules in `managed-settings.json` are `pr-only`'s (no merge, no force-push,
no push to the default branch), and they match command text, not intent. So
review the pull request's file list, and use branch protection on `main`.
