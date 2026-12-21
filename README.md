# blisboa-mktplace

A Claude Code plugin marketplace with one plugin, `flow`: manual skills that chain into one workflow, plus a setup skill.

| Skill | What it does | Writes code |
|---|---|---|
| `/grill <plan>` | Interviews you about a plan, three questions per round, each with options and a recommendation, until the decisions are shared. Proposes an ADR at the end when a decision discarded alternatives. | Never |
| `/to-spec` | Records what `/grill` decided as `specs/NN-slug.md`: objective, scope, decisions, test seams, plan, acceptance criteria. | Never |
| `/implement <spec>` | Builds the spec test-first at its seams, without reopening any decision. Then runs `/code-review` at medium (two rounds at most), always runs `/simplify`, and reruns the suite. Stops and proposes a spec edit if the work must depart from it. | Yes, TDD |
| `/close <spec>` | Seals the spec once its work is reviewed and simplified, so later changes go through a new spec. | No |
| `/setup` | Writes the workflow rules these skills assume into your global `CLAUDE.md`, between markers, after you confirm. Run it again after an update to refresh the block. | No |

The full flow: `/grill` → `/to-spec` → `/implement` (build, review, simplify) → `/close`. `/implement` does not commit and does not seal the spec. `/simplify` launches four agents in parallel, so `/implement` costs noticeably more than the build alone.

All five skills are manual: Claude never runs them on its own, only when you type them.

## Install

```
/plugin marketplace add br1lisboa/blisboa-mktplace
/plugin install flow@blisboa-mktplace
```

Plugin skills are namespaced, so you type `/flow:grill`, `/flow:to-spec`, `/flow:implement`, `/flow:close` and `/flow:setup`; this README drops the prefix for brevity. The prefix keeps them from clashing with skills of the same name you may already have.

## Workflow rules

The skills assume a few rules: TDD, specs that are open until sealed, when to write an ADR. After installing, run:

```
/flow:setup
```

It shows you the block, asks you to confirm, and only then writes it into `~/.claude/CLAUDE.md` (or `$CLAUDE_CONFIG_DIR/CLAUDE.md`), between `<!-- flow:start -->` and `<!-- flow:end -->`. Everything outside those markers is left as it is. It also copies the ADR template to `templates/adr.md` next to that file. Pass a path to update another file: `/flow:setup path/to/CLAUDE.md`.

Run it again after updating the plugin: it replaces only the marked block. Delete the block to remove the rules.

It asks whether to include the last section, a personal preference (no code comments).

A plugin has no post-install hook, so nothing is written until you run it.

## Requirements

- `/code-review` and `/simplify` must exist in your Claude Code. `/implement` invokes them itself; if one is missing it skips it and says so.
- Work inside a git repo with a feature branch: `/implement` refuses to start on the default branch.

## What changes in your Claude

- With the rules in your `CLAUDE.md`, Claude writes the failing test before the code.
- Specs are plain markdown under `specs/` in each repo.
- Nothing else is touched: no hooks, no settings, no permissions. `/flow:setup` edits only its marked block.

## Not included

My personal setup also has memory hooks, a code-discovery gate and a permissions list. They depend on my machine and some of them spend money in the background, so they are left out.
