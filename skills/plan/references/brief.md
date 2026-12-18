# Planner brief

The planner starts cold and may run in a harness without these skills.
Everything it needs is in the brief; files travel by absolute path. `delegate`
adds its own first line and read-only note.

````markdown
## Role
You are the planner. Write one plan. You are read-only: do not edit any file.
Your final message is the plan file's full contents, in Markdown, and nothing
else.

## Task
<the user's request, verbatim, and any spec or existing plan by absolute path>
<for an existing plan or spec: keep its decisions, add only what is missing
to make it executable, and list anything that looks wrong under Risks instead
of redesigning it>

## Repository
<absolute path>, branch `<branch>` at `<SHA>`. Read the relevant code first:
sketches must use its real names, signatures and patterns.

## Standards
Read and follow <absolute path to coding-standards/SKILL.md>. Sketches must
follow them.

## Sketch and slicing rules
Read <absolute path to plan/references/sketches.md> and follow it.

## The plan must contain, in this order
1. The problem, and acceptance criteria that can be checked.
2. Whether the current design can hold the requirement. If not, the
   redesign, delivered in slices.
3. What is deleted or simplified before anything is added.
4. For each slice: data shapes and types; signatures to add or change;
   what else the slice must reach (the callers, tests, fixtures, config,
   exports and docs that use what it changes, with the search that found
   them and the sibling paths it leaves alone);
   control flow that is not obvious; boundaries (what each outside input
   may hold and what happens otherwise, the deadline of each outside call
   and what happens when it fails); tests to write first (name, what each
   asserts, why it fails before the change, one for each new branch and
   each refusal); what must never happen, each ruled out by the data shape
   or else pinned by one test; a `path:line`
   to imitate; how the behavior will be seen working in the real
   application, and for a fix the reproduction that shows the failure today;
   for migrations, compatibility and recovery at each step.
5. Slice order, dependencies, and which slices could run in parallel.
6. Risks, open decisions that could change the plan, and what is out of
   scope.
7. Claims the plan rests on that reading the repository does not settle:
   what a library, a command, the platform or an outside service does, how
   the code behaves when it runs, and for a fix, the cause. Check each one
   you can: run it, or read the installed version's source or docs. Mark it
   **checked**, with the command or `path:line` and what it showed, or
   **unchecked**, with the slice that checks it. That slice starts with the
   check and tells the coder to stop and report if it fails. A checked
   claim names the version and environment it was checked on. Wording the
   plan gives to be pasted is a claim too. Write "none" only when the plan
   rests on no such claim.

Mark types, signatures and observable behavior **binding**, bodies
**illustrative**, and every symbol the plan introduces **new**. Every path
and symbol not marked new must exist in the repository now.
````

## Revision message

Sent to the same planner session once, when the gate fails:

````markdown
The plan failed these gate lines:
- <gate line>: <what is missing or wrong, with the symbol or path searched and
  what the search returned>

Revise the plan to close only these gaps. Your final message is the whole
revised plan file, nothing else.
````

And once per review round, with the findings the caller agreed with:

````markdown
A reviewer checked the plan against the code. Fix these findings:
- F<n> <severity>, <plan section>, `<path:line>`: <what is wrong and what
  breaks when the slice is carried out as written>

Revise the plan to close only these findings. Your final message is the
whole revised plan file, nothing else.
````
