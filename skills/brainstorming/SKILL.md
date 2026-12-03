---
name: brainstorming
description: Use when new behavior needs design decisions before implementation
---

# From Request to Design

Establish the intended behavior, constraints, and acceptance criteria. Scale the
process to the decisions the task needs, using the existing code and conversation.

## Choose the smallest sufficient path

| Request | Path |
|---|---|
| Feasibility question or disposable experiment | Investigate a bounded probe and report evidence; label disposable code |
| Clear change to existing behavior | Inspect relevant code and write a small spec |
| New subsystem or material interface or architecture change | Compare viable approaches, resolve consequential choices, and write a spec |

Reassess when new evidence changes scope. Complexity can increase or decrease.
An existing approved design or explicit instruction to plan and execute supplies
authorization for that scope; do not require another yes for the same work.

Ask before choosing between materially different user outcomes, expanding scope,
or taking an action that requires new authorization. Resolve routine implementation
details from project conventions. While an answer is pending, continue independent work.

## Gather and resolve context

Read the relevant implementation, project guidance, and prior decisions. Treat
IDE selection as a pointer; verify it against the working copy before editing.
Ask only questions whose answers change the result and cannot be inferred.

Use `AskUserQuestion` for choices. Group related questions and lead with a
recommended option and its trade-off. Use prose for open-ended questions.
For a visual choice, show a preview or an `Artifact` instead of describing layout
at length. Conceptual questions do not require a visual artifact.

For architectural work, present viable alternatives when there is a real trade-off.
State the recommended approach, boundaries, interfaces, data flow, error handling,
and verification. Follow existing patterns and exclude unrelated improvements.
Get a decision on unresolved consequential choices before dependent implementation.
Do not require separate approval for every section of an already approved design.

## Record and hand off

Write a spec before implementation, except for a disposable probe or when the user
says to skip it. The user reads the spec to approve the scope, the goal, the steps,
and the code that the work touches. Save it to
`docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`, unless the user chose another
location. Use `superpowers:writing-clearly-and-concisely` for its prose.

Write the spec as bullets under these headings. Keep each paragraph to three
sentences or fewer.

- **Problem and goal:** the current behavior, the observable outcome, and the
  decision that the reader approves.
- **Scope:** what changes. Add a **Does not change** list: callers, defaults, old
  data, and behavior that must survive.
- **Steps and code areas:** ten ordered bullets or fewer. Name the subsystem, file,
  or symbol, and how its responsibility changes. Do not use line numbers.
- **Decisions and contracts:** each consequential choice with a one-line reason.
  Give exact defaults, units, identities, formats, and failure behavior where
  parts meet.
- **Known traps:** each plausible wrong implementation in one line, for example a
  rule applied one level too high, or an early return that drops a setting.
- **Verification:** the observable result, one counterexample for each serious
  failure mode, and compatibility checks. For an experiment, give the arms,
  controls, exposure check, and decision rule.

Leave out routine code, test bodies, library tutorials, rules that project guidance
already states, experiment results, and revision history. Use code only as a short
contract literal. Aim for about 400–800 words for a small change, 800–1,500 for a
medium change, and 1,500–3,000 for a large change. Go over only when the reader
would otherwise approve an unknown behavior.

Check for contradictions, missing requirements, and unresolved placeholders. Check
each expected outcome against one concrete example.

Use `superpowers:cross-reviewing-with-codex` when requested or when consequential
uncertainty warrants another review. Confirm findings before changing the spec.
Present the spec and any unresolved choices. Wait for the user to read it before
implementation, unless they said to proceed without a review. For a change with one
atomic outcome, the spec's steps are the plan. Use `superpowers:writing-plans` only
when the work has several independently testable outcomes, ordered dependencies,
or a staged migration or experiment.
