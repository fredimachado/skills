# Antigravity CLI (`agy`) as a delegate

Checked on agy 1.5.27, Windows 11, 2026-12-09. Flags change between versions:
run `pwsh -NoProfile -File <delegate dir>/scripts/agent-run.ps1 -Check`
(Windows) or `sh <delegate dir>/scripts/agent-run.sh -Check` (Linux, macOS;
needs `jq`) before relying on this page.

Antigravity is a harness to delegate to, not a host: these skills are not
installed for it, so `-HostHarness` and `hostOverrides` do not take
`antigravity`. Its harness name in the role file is `antigravity`; its
command is `agy`.

## What `agent-run.ps1` runs

| Need | Flags |
|---|---|
| Headless, prompt on stdin | `--input-format stream-json --output-format stream-json`, with the brief piped in as one line, `{"event":"user","message":{"role":"user","content":"<brief>"}}`. `-p` takes the prompt only as an argument; with `-p` and nothing after it, agy refuses an empty prompt |
| No slash commands | `--disable-slash-commands`, so a brief that starts with `/` is not run as a command |
| Model, effort | `--model <model>`. The ids `agy models` lists carry their effort (`<model>-high`); the same name without the suffix takes `--effort <level>`. Both at once is refused ("conflicts with --effort") and the script reports `unavailable` |
| Work directory | the process runs in it; agy has no workspace flag |
| Other readable directories | `--add-dir <dir>` once per directory: the skills folder and each `-ReadDir` |
| Output | stream-json events, one per line: `init` (with `init.model`), `step_update`, and one `result` with `conversation_id`, `status` (`SUCCESS`, `ERROR`, ...), `response` and, on failure, `error` |
| Schema | `--json-schema <file>`; the result carries `structured_output` (observed 2026-12-09) |
| Resume | `--conversation <conversation_id>`; the id stays the same and the delegate keeps its context (observed 2026-12-09) |
| Read-only | `--sandbox --settings '{"permissions":{"deny":["write_file(*)"]}}'` |
| Write (full access) | `--dangerously-skip-permissions --sandbox=false` |
| Signed in | `agy usage` exits 0 and does not say "not signed in" |
| Models offered | `agy models`, one `<id><tab><name>` per line after a "Fetching" line. The script accepts each id and each id without its effort suffix |

The `init` event reports the model the session runs, so the script checks
it against the one asked for.

## What read-only still allows

- **`--mode plan` is not read-only.** Observed 2026-12-09: in plan mode the
  agent created a file with its file tool when asked, and said plan mode
  "sets behavioral planning instructions rather than enforcing a hard
  read-only tool sandbox". With no mode, headless runs also write files.
- With `--sandbox` and the deny rule (observed 2026-12-09): reading files
  works; the file tool is refused ("Matches user-configured deny rule");
  shell commands run inside the terminal sandbox, so `git status` works.
- **The sandboxed shell can still write in the work directory**:
  `echo hi > c.txt` created the file. The script's check that the work
  directory did not change catches that after the fact. For a reviewer,
  prefer a work directory you can throw away.
- The sandbox kept the shell from reading the user's PowerShell profile and
  `~/.config/git`, so git prints permission warnings. Whether it blocks the
  network is not confirmed.
- **A refused tool call ends the turn without a reply.** Observed twice on
  2026-12-09: after a refused command the run exited 0 with `SUCCESS`, an
  empty `response` and a `denied_actions` list. The script reports that as
  `failed` and names the refused action. Tell a read-only delegate which
  commands it may run, or put the check output in the brief.
- `--mode auto` was not available on the account it was checked with
  ("not available for this account; continuing in the default mode").

## What write mode allows

`--dangerously-skip-permissions` approves every tool call without asking,
and `--sandbox=false` keeps the terminal sandbox off even if the owner's
settings turn it on. agy's docs say the flag still blocks commands on its
system denylist, and an enterprise admin policy can still hold some
commands for review.

**Not observed yet.** The check that a write-mode delegate in a linked
worktree can edit, commit, reach the network and use Docker has not been
run for agy. Run one small write task in a throwaway worktree before
giving agy a coder role, and update this section with what it did.

## Quota

agy reports a usage limit in the result's `error`. Its changelog names the
message "5-hour usage limit reached"; the script treats that as
`quota-exhausted`. Not observed: no run reached a limit while this page was
written. `agy usage` shows what is left.

## Notes

- Each run saves a conversation; `agy conversations list` and
  `agy conversations clean` manage them.
- Runs on Gemini models were fast: a one-word reply took 3 to 10 seconds
  (2026-12-09). Real reviews take minutes; keep the default `-TimeoutSec`.
