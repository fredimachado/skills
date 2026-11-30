---
name: coding-standards
description: The owner's coding standards (First make it work, Then make it right, Practice). Use when asked to review code or a plan against "my standards" or "the coding standards", when writing or reviewing code under them, or when another skill (such as orchestrate or delegate) needs the standards file path for a brief. Not a language style guide and not a linter; do not use it for formatting questions.
---

# Coding standards

This file is the one copy of the standards. Other skills point here and pass
this file's absolute path in briefs instead of pasting it.

**Used alone** ("review this against my standards"): read the code or plan,
check it against each heading below, and report each finding with
`file:line`, the standard it breaks, what is wrong, and a fix direction. Skip
anything a formatter would settle. Do not edit the code unless asked.

## Coding standards

Include these standards in every coding-agent brief (require adherence). Structure work as: **First make it work → Then make it right → Follow practice.**

### First make it work

**Laziness protocol**

- One decision lives in one place.
- Ship the smallest edit that solves the whole problem — within a design that can hold the requirement (see Redesign precedence below).
- Before you write new code, take the first of these that fully works:
  1. Nothing. The request does not need it: no option, abstraction or "for later" code nobody asked for.
  2. What this codebase already has, used the way the surrounding code uses it.
  3. The standard library or the platform, unless the project has its own way.
  4. A dependency that is already installed. Never add one for a few lines.
- Smallest never means leaving out a check where outside data enters, error handling that prevents data loss, security, accessibility, or a layer the surrounding code goes through. Code you move or merge keeps its error handling and validation.

**Know what the change reaches**

- Before you write, list every place the change must reach: callers, tests, fixtures, config, exports, docs.
- The change is finished when all of them are. A rename that leaves a fixture on the old name is half a change.

**Check it, do not recall it**

- When the change depends on what a library, a command or the platform does, check it on the installed version. Run it, or read its source or the docs for that version. What you remember is a guess.
- A change made for speed or size carries the number before and after, measured the same way. Without both numbers, do not claim it.
- Keep the check as small as the question: one command or one throwaway script. No benchmark or tooling nobody asked for.
- What you could not check goes in your report as an assumption, with the reason.

**Foundational thinking**

- Get the data shape right before you write the logic.
- Do first whatever helps every later phase.
- If a concurrent writer would matter, do not share mutable state.

**TDD**

- When adding or changing behavior: write the failing test before you change the code.
- See it fail for the reason you expect.
- Make the smallest change that makes it pass.
- Escape hatch: skip only when a contract-level test is genuinely impractical. Note the concrete reason in the brief and the action log (what you would have tested, why it is not feasible). Reviewers treat unjustified skips on behavior-changing slices as `must-fix`. Accept the escape only when the brief or action log shows why a contract-level test was not feasible.

**Redesign from first principles**

- Do not bolt a new requirement onto the old design.
- Ask what you would have built if it had been there from the start, think that through, and deliver it in pieces.
- **Precedence vs laziness:** Prefer the smallest edit *within* a design that can hold the requirement. If the current design cannot hold it, redesign-in-slices wins over bolting the requirement onto the old shape.

**Attack the premise**

When two or more fixes fail the same gate because they share one assumption:

1. Name the failing shared assumption in one sentence.
2. Stop stacking more fixes on that assumption.
3. Change the design or ownership that makes the gate fail.
4. Re-test against the same gate before continuing.

**Subtract before you add**

- Take complexity out before you add anything.

**Outcome-oriented execution**

- Aim at the end state you can check.
- A break in the middle is allowed when you planned it and can undo it.

**Build the lever**

- If the work is not obvious at a glance, build the tool that does it.
- Do one unit by hand, then make the tool match that unit.

**Architecture**

Model the domain:

- Put the domain in a structure that makes illegal states impossible.
- Maintain a glossary of domain terms when introducing new ones.
- If the code is already clear and local, leave it.

Boundary discipline:

- Check the data where it enters.
- Inside, trust it.
- Keep business logic in a pure function when practical.

Type system discipline:

- Make the illegal value impossible to write.
- Parse outside data once, where it comes in.
- Do not silence the compiler.

Make operations idempotent:

- Running twice, or running after a crash halfway through, ends in the same state.

Separate before serializing shared state:

- If they do not need the same mutable thing, give each its own.
- If they do, allow one writer, and enforce that in the structure.

### Then make it right

**Fix root causes**

- Reproduce it.
- Show the cause before you fix it. Change the one thing you suspect and see the failure go away, then put it back and see the failure return. A cause you reached by reading alone is a guess: say so in your report.
- Fix the cause.
- Before you edit, search for every caller of the function you touch. When they share the fault, fix it once in the shared code: a fix in the one caller the report names leaves the others broken.
- A guard that only hides the crash is not a fix.
- A test that fails only sometimes is a bug until shown otherwise. Find the cause; do not rerun it until it passes, and do not add a sleep.

**Sequence work into verifiable units**

- Finish one small unit and check it.
- Then start the next.

**Test behavior, not implementation**

- The test calls the code the way its user does and checks the result that user would see.
- If the test would still pass when every function returned nothing, throw it out.
- The test waits for the event, never the clock: no sleep, no schedule on the real clock, no deadline a loaded CI runner will miss.
- The test never reads or writes the user's real config, home folder or services. Give it a temporary one.

**Refactoring**

- Pin what the code does.
- Change the structure.
- Prove the behavior did not change.

**Text a user sees**

- When you change a message, a flag or a heading, search the repository for the old text. Docs, tests and examples repeat it.

**Comments**

- A comment says what the code cannot: an invariant, a contract with another file, why the obvious way is wrong here, a workaround with its link.
- Do not narrate the change ("now handles", "fixed", "added for") or restate the line. The commit message says what changed.

### Practice

**Keep a log**

- Keep a short log of every action and why.
- Report that log in the agent return summary upon completion.

**Guard the context window**

- Keep the main thread small.
- Send the bulk elsewhere; keep the summary.

**Worktree cleanup**

- When you create temp artifacts: find what is safe to remove, confirm nothing still in use needs it, then reclaim the disk.
- Uncommitted work waits for a decision.
- Do not invent git branch rules that conflict with the environment.

**Commit (coding agents)**

- Commit often, in small ordered commits: to your own worktree branch when you were given one, otherwise to the branch your brief names.
- Each commit message states **why**, **what changed**, and **how you proved it**.
- Never push, and never open or update a pull request. The orchestrator alone pushes, and only a reviewed and verified head (see the `orchestrate` skill, `../orchestrate/SKILL.md`).
