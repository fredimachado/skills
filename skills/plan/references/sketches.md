# Code sketches and slicing

## Code sketches

Required in every plan slice and every coding brief. Their purpose is that
the coder implements the plan's design instead of inventing one, so the
result behaves as planned and review is a comparison rather than a
discovery. A sketch contains, in the project's language and with its real
identifiers:

- the data shapes and types, first. Where a thing moves through states (an
  operation, a job, a record a later step resumes), the shape has one
  variant per state, and the transitions are the only functions that change
  it, so a combination that must not exist cannot be written
- the signatures of the functions and methods to add or change
- what else the change must reach: the callers, tests, fixtures, config,
  exports and docs that use what it changes. Find them by searching, and
  write the search and its hits in the sketch: every use of a changed
  symbol, and every test or scenario that matches text the change rewords.
  Name the sibling of each path you change (the other backend, the other
  client, a second constructor) and say whether it changes too
- the control flow of anything not obvious
- every boundary. For each input from outside (a response, a command's
  output, a file, a flag): what is accepted, and what happens to a missing,
  null, mistyped, extra or differently cased member and to a status nobody
  expected. For each call that leaves the process: its deadline, and what
  happens when it fails or its cleanup fails
- what must never happen, one line each: a delete or overwrite of
  something the code does not own, a state where only half of a pair is
  set, a way around a new check, two messages competing for one place. For
  each line, change the data shape first so the case cannot be written. A
  test pins only what the shape cannot rule out, and the line says which of
  the two settles it
- a pointer to the existing code to imitate (`path:line`)
- the test cases to write before the implementation: one for each new
  branch and each refusal, and for a fake, what it must reject because the
  real service rejects it

Mark types, signatures and observable behavior **binding**, function bodies
**illustrative**, and symbols the plan introduces **new**. Stop short of a
full implementation: that would be the planner coding, and it leaves the
coder nothing to verify against the real code.

Sketches follow the coding standards: the failing test comes first; the data
shape is settled before the logic; outside data is parsed once at the
boundary; a requirement the current design cannot hold gets a redesign in
slices, not a patch onto the old shape.

**Ask, do not re-derive.** Where the change must agree with how another
program reads something (a compiler, a container engine, a shell, an HTTP
client), the sketch names how the code asks that program: its parser, its
resolved-config or inspect output, its own error type. A sketch that
re-derives the answer by matching text, or with a parser of its own, is
wrong on the inputs nobody listed. If the program cannot be asked, that is
an unchecked claim.

## Claims

A sketch rests on claims that reading the repository does not settle: what
a library, a command, the platform or an outside service does, how the code
behaves when it runs, and for a fix, the cause. Mark each one **checked**,
with the command or `path:line` and what it showed, or **unchecked**, with
its check as the first step of the slice.

- A checked claim names the version and the environment it was checked on.
  If CI or the user's machine runs another one, the claim is unchecked
  there.
- Wording handed over to be pasted (docs, help text, messages, a lesson) is
  a claim. Each statement of fact in it names the `path:line` that makes it
  true.
- This holds for every sketch: in a plan file, in a brief written without
  one, and in a fix message.

## Slicing

Each slice is one verifiable unit: a coder can finish it and run a check,
and a reviewer can review it alone. Default for a non-trivial feature, each
its own coding and review cycle:

1. Core type and API with unit tests: no migration, no call-site churn
   beyond what the tests need.
2. Wiring: pass the new types through call sites, handlers, stores.
3. Migration, collapse or merge.

Do not bundle these into one first slice unless the change is trivial.
Foundations come first: data shapes, shared types, the verification harness.
Say which slices depend on which. Slices that touch the same files run in
order.

**Stateful work** (paths, migration, merge, shared state, crash recovery):
the list of what must never happen also covers each step interrupted or run
twice, and each line is settled in the same slice.

## Verification in the real application

For each behavior the work adds or changes, say how an agent will drive the
application to see it working: which driver or harness, which user actions,
and what the user would observe on success. Look for what exists first: a
project verification skill (often `verify-<app>`), an end-to-end suite, a
driver or harness in the repository, a documented way to launch the app.

For a fix, the first scenario is the reproduction: the user actions that show
the failure today, and what the user sees. It runs twice, before any code
changes and after the fix, and the second run shows the failure gone. A test
that fails without the fix does not replace it.

Where nothing can drive the behavior, plan the means as its own early slice,
with sketches like any other: the harness or driver, how the app is launched
in a controllable state, and one scenario that proves the harness works.
Prefer a reusable harness in the repository over a one-off script.

Some things an agent cannot drive: a production-only service, physical
hardware, an account the session must not use. Name the gap and the reason;
the user checks that part.

The real application does not mean the user's real data. Launch it with a
temporary config, profile and data folder, and say so in the plan.
