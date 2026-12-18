# Coder brief

Coders start cold: none of your conversation, your reading, or the user's
words, and maybe none of these skills. Everything they need is in the brief,
and files travel by absolute path. Use this shape:

````markdown
You are a delegate. Do the work below directly. Do not orchestrate, start
subagents, push, or open, update or watch a pull request.

## Goal
<what this task achieves and why it matters to the larger change>

## Standards
Read and follow <absolute path to coding-standards/SKILL.md>. They are required.

## Plan
<absolute path to the plan file and the section for this task, or "none">

## Scope
- Files to create/change: <paths>
- Out of scope, do not touch: <paths / areas>
- A bug next door, a stale comment or a tempting refactor goes in your
  report, not in your diff.
- The fault you are fixing is not next door when other callers reach it
  through the same function. Fix it once in that function, so every caller
  is covered, and list those callers in your report. If the function lies
  in an out-of-scope path, stop and report instead.
- What your change breaks is part of the task: a caller, a test or a fixture
  that used the old name or shape. Search for them, fix them, and list them
  in your report. If one lies in an out-of-scope path, stop and report
  instead.
- Before you add a helper, a type or a fixture, look for one that already
  does the job. Read one neighbouring file that does something similar, and
  match its naming, error handling and test layout.

## Where to work
<absolute repository or worktree path>, branch `<branch>`.
Commit your work to this branch in small commits. Each message states why,
what changed, and how you proved it. Subjects follow the repository's style:
<what the last ten subjects on the default branch show: a prefix such as
`fix(scope):`, or a plain imperative>. Never push.

## Code sketches
<see below>

## Must never happen
- <what must never happen> — ruled out by: <the type or shape> | test: <test name that pins it>

## Tests to write first
<test names, what each asserts, where they live, and why each fails before the change.
For each test, the regression it catches and the mutation that must make it fail:
see "Tests and mutations" below>
Run each named mutation and report the failing output; you may add your own.

## Verify
<exact commands for build, tests, lint, and what passing looks like; environment quirks>
An assertion that matches screen or log text is checked against real output captured
from the application (a test artifact or an earlier run), never written from memory.
Already failing before this work, not yours to fix: <each check from the task
file's Baseline with its error, or "none">. If another check was failing
before you changed anything, say so in your report instead of fixing it.
<how to launch and drive the real application for this task: the driver or harness, the
user actions to perform, and what should be observed. Do this before reporting, and
report what you saw. If a scenario cannot be driven, say so instead of skipping it.>

## If the sketch does not fit reality
Small deviations: make them and list them in your report with the reason.
A deviation that changes a data shape, a public signature, or the behavior described here: stop and report instead of improvising.
A check the plan puts at the start of this slice comes before any code. If it fails, stop and report what you ran and what it showed instead of building on the claim.

## Report back
Summary · commit SHAs · files changed · tests run and their results · scenarios driven in
the real application and what you observed · anything you could not verify and why ·
deviations from the sketch · any TDD escape with its concrete reason · problems you
noticed and left alone · open questions · your action log.
````

## Tests and mutations

You name the mutation for each test the brief asks for: the smallest change to
the code under test that brings back the bug the test is there for, such as a
dropped refresh, a filter cleared on a toggle or a key that stays disabled.
A coder who picks its own mutation tends to pick one its test already
catches, so a test that proves less than its name passes review. Where the
regression is a behavior over data, also say what the fixture must contain so
that losing the behavior changes the result: a row that sorts first, a
second page, an app with a similar name.

## Code sketches

Required in every coding brief: take them from the plan's slice, or write
them yourself when there is no plan file. What a sketch contains and how it
is marked (binding, illustrative, new) is in `../../plan/references/sketches.md`,
the one copy of those rules.

A sketch you write yourself, in a brief or in a fix message, has passed no
gate and no review. Before you send it, mark what it claims about a library,
the platform or the running code as checked or unchecked
(`../../plan/references/sketches.md`, "Claims"), and check wording you give
the coder to paste against the code.

## Fix message

Sent to the same coder (`delegate`, "Follow-ups go to the same delegate"). It
lists each finding by id with severity, `file:line`, what is wrong and what
correct looks like, and says: fix these and nothing else, commit, and report
the new head SHA and how each fix was proved.

Say for each finding whether it is one case of a class: the same mistake at
other sites, the same assumption in other tests. If it is, the fix is the
class. The coder searches for every case, fixes them through one function or
helper, and adds a test or guard that fails on the next one. A fix for the
named site alone brings the finding back in the next round under a new line
number.
