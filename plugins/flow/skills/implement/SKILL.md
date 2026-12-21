---
name: implement
description: Build a spec from specs/ (or the plan agreed in this conversation) test-first at its seams, without reopening any decision. Invoke with /flow:implement and the spec number or path.
disable-model-invocation: true
argument-hint: 'spec number or path, or "conversation"'
---

# /flow:implement

Build work that is already decided. Never reopen the plan: no interview, no alternative approach, no redesign while building.

## Start

1. Resolve the input. A number or slug points to `specs/NN-slug.md`; "conversation" means the plan agreed in this thread. If it is ambiguous, ask.
2. Read the spec. If it carries a `Changed by SPEC NN` line, read every spec that changes it; the latest change wins. State the title and objective in one line.
3. Check the branch. If it is the default branch, stop and ask which branch to use.
4. If there are no agreed seams (an older spec or a conversation plan), agree them with the user before writing any code.

## Build

- Follow the plan in order. For each step: write the test at the agreed seam, run it and watch it fail for the right reason, then write only enough code to pass.
- Run the typecheck and single test files often. Run the full suite once, at the end.
- Stay inside the scope. Anything in Out, or not in the spec at all, is not built.

## Departures

When the work needs to depart from the spec's decisions, scope, seams, plan or acceptance criteria, stop. Explain what does not hold and why, and propose the exact edit to the spec. Edit it only after the user approves, keeping a replaced decision as a **No** with its reason. If the spec is sealed (`> Cerrado:` line, or an older spec with a Status field), propose a new spec through `/flow:to-spec` instead. Never keep building on top of an unapproved departure.

## Close

- Walk the acceptance criteria one by one: met or not met, with the evidence (test name, command and its result). Report this in chat; do not tick the boxes in the spec file.
- Do not commit and do not run a review. Stop and leave the diff for the user, whose next steps are `/code-review`, then `/simplify`, then `/flow:close` to seal the spec.
