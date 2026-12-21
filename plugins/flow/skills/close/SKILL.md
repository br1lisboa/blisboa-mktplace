---
name: close
description: Seal a spec in specs/ once its work has been implemented, reviewed and simplified, by appending its closing line. Invoke with /flow:close and the spec number or path.
disable-model-invocation: true
argument-hint: 'spec number or path'
---

# /flow:close

Seal a spec so it is never edited again. This is the last step of the flow: `/flow:grill`, `/flow:to-spec`, `/flow:implement` (which ends with `/code-review` and `/simplify`), then `/flow:close`.

## Steps

1. Resolve the input. A number or slug points to `specs/NN-slug.md` at the repo root. If it is ambiguous or missing, ask.
2. Read the spec. If its last line already starts with `> Cerrado:`, or it is an older spec with a Status field, say it is already sealed and stop.
3. Ask the user to confirm that `/flow:implement` finished this spec and that `/code-review` and `/simplify` have run on its work. Stop here until they do. A message that already confirms counts.
4. On confirmation, append one blank line and then `> Cerrado: YYYY-MM-DD` with today's date as the last line. Change nothing else in the file.
5. Report the sealed spec. From now on, a change to its decisions, scope, seams, plan or acceptance criteria goes through a new spec with `/flow:to-spec`.

## Never

- Never seal without the confirmation in step 3.
- Never edit the spec's content, tick its boxes or commit.
