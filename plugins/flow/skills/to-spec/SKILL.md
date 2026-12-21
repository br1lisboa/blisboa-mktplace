---
name: to-spec
description: Record the decisions of the current conversation (usually right after /flow:grill) as a spec in specs/NN-slug.md that freezes once its work is closed. Invoke with /flow:to-spec.
disable-model-invocation: true
argument-hint: 'optional slug'
---

# /flow:to-spec

Turn what was already decided in this conversation into a spec. A spec is a decision record: it lets a fresh session build the work without the conversation. Do not interview the user and do not make new decisions. Never write code here.

The shape lives in `template.md`, next to this file. Read it before writing.

## Steps

1. List `specs/` at the repo root. The next number is the highest existing one plus one, two digits (`07-`). If there is no folder, start at `01-`. If the conversation changes an earlier spec, read that spec and every spec that already changes it. If that spec is still open, propose editing it instead of writing a new one.
2. Check coverage. If a section of the template needs a decision the conversation never made, do not fill it. Ask only those gaps, each as a question with one to three sentences of context, two to four options with their gains and costs, and your recommendation; or suggest going back to /flow:grill when there are many.
3. Show the whole draft once, in chat, plus the proposed file name. Point the user at the seams and the Out list: a wrong call there is cheapest to catch now. Apply any changes and show it again.
4. On approval, write `specs/NN-slug.md`. Writing it means it is approved.
5. If the spec changes an earlier sealed one, add a single line right under the earlier spec's title: `> Changed by SPEC NN`. That is the only edit a sealed spec ever gets.
6. Stop. Do not offer to implement.

## Writing rules

- One screen, about 30–40 lines. If it does not fit, the work is too big: propose splitting it into specs that can each ship alone.
- Every line traces back to something the user decided or confirmed. A line the user never said is a defect.
- Name modules, interfaces, contracts and domain terms; never file paths. No code, except a short snippet from a prototype that pins a decision better than prose (a type, a schema, a state machine), marked as such.
- Full prose, never compressed or terse: the spec is read cold by people and agents with none of this conversation.
- Language follows the repo's docs, else the conversation.
- No statuses, no TODOs. An open question means the spec is not ready.

## Open, then sealed

- A spec is open while its work runs through `/flow:implement`, which ends with `/code-review` and `/simplify`. Once the user accepts the diff, `/flow:close` seals it with a last line `> Cerrado: YYYY-MM-DD`. An older spec with a Status field counts as sealed.
- An open spec may change, but only through an edit the user approves. A replaced decision stays as a **No** with its reason (`changed during implementation because ...`), so the history is not lost.
- A sealed spec is never edited, except for the `> Changed by SPEC NN` line. A change to its decisions, scope, seams, plan or acceptance criteria needs a new spec carrying `Changes: SPEC XX (...)`, naming exactly what it overrides and containing only that change.
- A detail that touches none of those (an internal name, an order of steps inside one commit) needs no spec change.
