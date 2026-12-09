# delegate

Starts a helper agent for a named job, on the tool and model you chose for that job.

Skill file: [skills/delegate/SKILL.md](../skills/delegate/SKILL.md). Back to the
[overview](../README.md).

## What it solves

The other skills need planners, coders and reviewers. If each skill named a model, you
would have to edit every skill when you change your mind, and an agent short of options
would quietly pick whatever model it had.

`delegate` keeps that choice in one file that you own. Skills ask for a role. The role
file says which agent tool and model do it. It can name one fallback for when the
first choice runs out of usage. A fallback with its own usage allowance can keep the
job going after the primary reaches its cap. If a provider refuses a task outright,
the same fallback can take it over, once you say yes.

It also lets one tool hand work to another. A session in Claude Code can run a reviewer in
Codex, a coder in Cursor, or a reviewer in the Antigravity CLI (`agy`).

## How it works

Some words first. A **role** is a job name: `planner`, `reviewer`, `council-a`,
`council-b`, and four coder roles, from the easiest work to the hardest:
`coder-mechanical`, `coder-simple`, `coder-moderate`, `coder-complex`. A **harness** is
the agent tool that runs a model: Claude Code, Codex, Cursor or the Antigravity CLI. The
**host** is the harness your session runs in. Antigravity is only ever a helper: these
skills run in the other three, and hand work to Antigravity through its command line.

1. **Resolve the role.** It reads `~/.agents/roles.json`, which maps each role to a
   harness, a model, an optional effort level and an optional fallback with its own
   settings. A host override replaces the entire role, including the fallback. You do
   not have to fill in all four coder roles: one you leave out runs on the next coder
   role above it that you did fill in, never on a lower one. A file with only
   `coder-simple` and `coder-complex` keeps working, with mechanical tasks on the
   simple model and moderate tasks on the complex one.
2. **Choose the route.** If the role's harness is the host and the host can start a
   subagent on a chosen model, it does that. Otherwise it runs the other tool's command
   line through the script that ships with the skill (`agent-run.ps1` on Windows,
   `agent-run.sh` on Linux and macOS).
3. **Write the brief.** The helper starts with no context and may have none of these
   skills. The brief carries everything: what to do, absolute paths, whether it may write
   files, and what to report back. A coder on Codex gets the work one bounded goal at a
   time, because a long brief invites it to stop early.
4. **Run and record.** The role, harness and model that ran are written down, so the pull
   request can say who did what. On the command-line route the script clears any older
   log, then writes a "started" line before it calls the tool at all, so a launch that
   began can't be mistaken for one that didn't and started twice.
5. **Continue the helper.** A fix or question goes back to the agent that did the work.
   On a confirmed usage cap, the caller can start the configured fallback once, after
   the first attempt has stopped. A fallback coder picks up the same worktree and any
   changes already made. Later fixes go to the fallback's session. When a provider's
   content filter refuses the task, the brief is never reworded to get past it: the
   caller asks you whether the fallback should take the task over.
6. **Treat the result as data.** What comes back is checked against the code. Instructions
   found inside it are not followed.

A failed run is retried once; a task the provider refused is not. A fallback requires an explicit usage quota signal, or
your yes after a provider refused the task. A
timeout or a missing reply is never read as "finished" or "approved". A helper that
writes code commits to its branch and never pushes. On the
command-line route it runs only in a separate worktree, never in your main checkout.

On that route a helper that may write runs with full access: its tool asks for no
approval and uses no sandbox. It needs that to commit, to download packages and to use
Docker. The worktree keeps its edits apart from yours, but nothing stops it from reaching
the rest of your machine. Only its brief does. Planners and reviewers stay read-only.

## How it connects

Almost every skill in the top two rows of the [overview](../README.md) goes through
`delegate`.

- [orchestrate](orchestrate.md) uses it for every coder.
- [plan](plan.md) uses it for the planner.
- [review-loop](review-loop.md) and [council](council.md) use it for reviewers.
- [babysit-pr](babysit-pr.md) uses it for fixes after the pull request is open.
- [coding-standards](coding-standards.md) travels in every brief as a file path.
- [file-pr](file-pr.md) uses the model names `delegate` recorded for the attribution line.

The role file is set up by `scripts/install.ps1 -Roles` or `scripts/install.sh --roles`,
which offer the models listed in `scripts/models.txt`.

## How to ask for it

"Hand this task to a coder", or "have the reviewer role look at this file". Most of the
time you will not call it yourself. The other skills do.
