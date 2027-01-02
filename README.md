# onctl harnesses

A harness is what the coding agent on an [onctl](https://github.com/cdalar/onctl)
box works under: its instructions, the settings it cannot change, and its
skills and commands. Each top-level directory here is one harness, named by
the directory:

    onctl harness ls                        # the harnesses you can name
    onctl agent --harness <name>            # this repository's main branch
    onctl agent --harness <name>@<ref>      # a branch, tag or commit
    onctl board add --harness <name> "..."  # for one task on the Board

A harness directory holds any of:

| File                        | Goes to on the box                                  |
|-----------------------------|-----------------------------------------------------|
| `CLAUDE.md`                 | `/etc/claude-code/CLAUDE.md` (managed memory)       |
| `managed-settings.json`     | `/etc/claude-code/managed-settings.json`            |
| `agents/ skills/ commands/` | `~/.claude`, on top of your own configuration       |
| `model.json`                | read by onctl: `{"model": "...", "effort": "..."}`  |
| `harness.json`              | read by onctl: `{"label": "...", "description": "..."}` for `onctl harness ls` |

`README.md` is ignored. onctl downloads a harness once per commit and keeps
it under `~/.onctl/harness-cache`. A directory of the same name under
`~/.onctl/harness` wins over this repository's.

## Harnesses

- [`pr-only`](pr-only/) -- pull request, never merge. The default for a
  task started from the Board.
- [`pr-merge`](pr-merge/) -- `pr-only`, except that the agent merges its own
  pull request once the checks pass.
- [`plan-only`](plan-only/) -- no implementation: the agent writes a plan
  for the task as a document and opens a pull request with only that, never
  merged.
