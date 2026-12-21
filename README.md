# blisboa-mktplace

A Claude Code plugin marketplace with one plugin, `flow`: three manual skills that chain into one workflow.

| Skill | What it does | Writes code |
|---|---|---|
| `/grill <plan>` | Interviews you about a plan, three questions per round, each with options and a recommendation, until the decisions are shared. Proposes an ADR at the end when a decision discarded alternatives. | Never |
| `/to-spec` | Records what `/grill` decided as `specs/NN-slug.md`: objective, scope, decisions, test seams, plan, acceptance criteria. | Never |
| `/implement <spec>` | Builds the spec test-first at its seams, without reopening any decision. Stops and proposes a spec edit if the work must depart from it. | Yes, TDD |

`/implement` does not commit and does not review. Its next steps are `/code-review` and then `/simplify`.

All three skills are manual: Claude never runs them on its own, only when you type them.

## Install

```
/plugin marketplace add <your-github-user>/blisboa-mktplace
/plugin install flow@blisboa-mktplace
```

Plugin skills are namespaced: `/flow:grill`, `/flow:to-spec`, `/flow:implement`. For the short names, copy the folders from `plugins/flow/skills/` into `~/.claude/skills/` instead.

## Workflow rules (recommended)

The skills assume a few rules: TDD, specs that are open until sealed, when to write an ADR. They live in [`config/CLAUDE.md`](config/CLAUDE.md). Paste that block into `~/.claude/CLAUDE.md`. A plugin cannot install it for you.

For ADRs, also copy `config/templates/adr.md` to `~/.claude/templates/adr.md`.

The last section of that file is a personal preference (no code comments). Delete it if you do not share it.

## Requirements

- `/code-review` and `/simplify` must exist in your Claude Code. `/implement` and `/to-spec` name them as the steps after the build, and a spec is sealed only after both have run.
- Work inside a git repo with a feature branch: `/implement` refuses to start on the default branch.

## What changes in your Claude

- With the rules pasted in, Claude writes the failing test before the code.
- Specs are plain markdown under `specs/` in each repo.
- Nothing else is touched: no hooks, no settings, no permissions.

## Not included

My personal setup also has memory hooks, a code-discovery gate and a permissions list. They depend on my machine and some of them spend money in the background, so they are left out.
