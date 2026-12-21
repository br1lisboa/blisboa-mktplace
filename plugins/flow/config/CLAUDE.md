# Workflow rules for the flow skills

`/flow:setup` writes this block into your CLAUDE.md between markers. To do it by hand, paste it into `~/.claude/CLAUDE.md`. The flow skills assume these rules.

## Code style

**Always TDD, test first**: every behavior change, new feature or bug fix starts with a failing test. Red, green, refactor: write the test, run it and watch it fail for the right reason, write the minimum code to pass, then refactor with tests green. Never write production code before its failing test.

## Flow

- Size work to fit one session and one PR. If it does not fit, split it into slices that can each be merged on their own. Work that still crosses sessions ends with a summary of what is done and what is next.
- Before a PR: run `/code-review`, fix what it finds, then run `/simplify` (`/flow:implement` already does both); if the work came from a spec, seal it with `/flow:close`. Never run them in parallel; `/simplify` edits the files `/code-review` reads.
- Specs live in `specs/NN-slug.md`. Never edit a sealed one (last line `> Cerrado:`); edit an open one only with the user's approval. Before relying on a spec marked `Changed by`, read the spec that changes it.

## Repo knowledge layout

Default for repos without their own convention. Create files only when there is content; never scaffold empty ones.

- `.claude/rules/*.md`: imperative rules whose violation causes real damage (domain invariants, PII, layering). Scope each with `paths:` frontmatter, keep it short, no rationale; link the ADR for the why.
- `.claude/docs/`: read on demand. A doc exists only if it says what the code cannot: glossary, business rules with their reason, questions someone outside the repo must decide, cross-service contracts. Never restate endpoints, folder structure or implementation status.
- `CLAUDE.md` keeps a table of each doc and when to read it.
- Update a doc in the same change only when the change makes it wrong.

## Decisions (ADR)

Repo rules override this section. Write an ADR when a decision discarded reasonable alternatives, would look arbitrary to someone who wants to change it without knowing why, or crosses the service boundary (contracts, data, security).

- Location: the repo's existing ADR folder, else `.claude/adrs/`. Template: the repo's, else `~/.claude/templates/adr.md`.
- Name: four-digit sequential number plus English kebab-case (`0007-no-version-in-paths.md`). Language follows the repo's docs.
- Fit one screen, about 30 lines. Every alternative carries the reason it was discarded.
- Immutable: never edit an ADR to change the decision. Write a new one and mark the old one `Superseded by ADR-XXXX`.

## Optional preference

**Never write code comments, in any repo**: no inline, block, JSDoc/docstring. Delete this section if you want comments.
