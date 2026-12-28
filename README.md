# reap

Finds git worktrees that are safe to remove and measures the build output they're holding. Written in [Blood](https://github.com/anomalyco/blood).

It's read only: it prints the removal commands and never runs them.

```sh
reap              # every repo under ~/Projects
reap ~/code ~/work
```

```
1.2G    REMOVE PR merged at this commit
         feature/example
         /home/me/code/app-example

4 worktrees, 9.8G of build output, 1.2G of it in worktrees marked REMOVE
```

## Handoff prompt

Paste this into your coding agent:

```text
Set up reap for me.

1. Clone https://github.com/pat-eason/reap into a new directory and read README.md.
2. Get Blood 0.0.25. If `blood` is already installed, run `blood toolchain install 0.0.25`.
   If not, download https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh,
   read it, run `sh install.sh --version 0.0.25` and add ~/.blood/bin to PATH.
3. In the clone, run `blood test`, then `blood build reap.main -o bin/reap`. Stop and report any failure.
4. Check `gh auth status`, then run `./bin/reap <folder holding my repos>` and summarize the result.

Rules: reap only reports. Do not run any command it prints, or delete any build folder, until
I say which ones. Ask before putting it on PATH.
To change the code, read https://github.com/anomalyco/blood/blob/v0.0.25/skills/blood/SKILL.md first,
add a test, and work on a branch.
```

## Build

You'll need Blood 0.0.25 (pre-alpha), Clang 16+, `git`, `gh` (signed in), `lsof`, `du` and `find`; I've only built and tried it on macOS arm64.

```sh
blood test
blood build reap.main -o bin/reap
```

## What it looks at

It searches each folder you pass (up to three levels down) for repos with worktrees. Each linked worktree gets one verdict, checked in this order:

| Verdict | Meaning |
|---|---|
| PRUNE | The folder is gone |
| KEEP, locked | `git worktree lock` |
| KEEP, in use | A process has its working folder or program file in it |
| KEEP, uncommitted | Modified or untracked files, or status could not be read |
| REMOVE | A merged GitHub PR has this exact commit as its head |
| CHECK | Already contained in the default branch, with no such PR: new or merged another way |
| KEEP, not merged | Everything else |

Build output means folders named `node_modules`, `target`, `dist`, `.next` and `.turbo`.

## Before you delete

- `git worktree remove` also deletes ignored files; `reap` names ignored `.env` files but nothing else (a local database, for example)
- The report is a point in time: a process that starts afterwards isn't seen
- "In use" only sees processes `lsof` can show you, normally your own
- Sizes come from `du`, which can count shared APFS blocks more than once
- The branch stays in git after a worktree is removed
