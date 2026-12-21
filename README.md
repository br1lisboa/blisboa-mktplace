# blisboa-mktplace

A Claude Code plugin marketplace with one plugin, `flow`: three manual skills that chain into one workflow, plus a setup skill.

| Skill | What it does | Writes code |
|---|---|---|
| `/grill <plan>` | Interviews you about a plan, three questions per round, each with options and a recommendation, until the decisions are shared. Proposes an ADR at the end when a decision discarded alternatives. | Never |
| `/to-spec` | Records what `/grill` decided as `specs/NN-slug.md`: objective, scope, decisions, test seams, plan, acceptance criteria. | Never |
| `/implement <spec>` | Builds the spec test-first at its seams, without reopening any decision. Stops and proposes a spec edit if the work must depart from it. | Yes, TDD |
| `/setup` | Writes the workflow rules these skills assume into your global `CLAUDE.md`, between markers, after you confirm. Run it again after an update to refresh the block. | No |

`/implement` does not commit and does not review. Its next steps are `/code-review` and then `/simplify`.

All four skills are manual: Claude never runs them on its own, only when you type them.

## Install

```
/plugin marketplace add <your-github-user>/blisboa-mktplace
/plugin install flow@blisboa-mktplace
```

Plugin skills are namespaced: `/flow:grill`, `/flow:to-spec`, `/flow:implement`, `/flow:setup`. For the short names, copy the folders from `plugins/flow/skills/` into `~/.claude/skills/` instead.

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

- `/code-review` and `/simplify` must exist in your Claude Code. `/implement` and `/to-spec` name them as the steps after the build, and a spec is sealed only after both have run.
- Work inside a git repo with a feature branch: `/implement` refuses to start on the default branch.

## What changes in your Claude

- With the rules in your `CLAUDE.md`, Claude writes the failing test before the code.
- Specs are plain markdown under `specs/` in each repo.
- Nothing else is touched: no hooks, no settings, no permissions. `/flow:setup` edits only its marked block.

## Not included

My personal setup also has memory hooks, a code-discovery gate and a permissions list. They depend on my machine and some of them spend money in the background, so they are left out.
