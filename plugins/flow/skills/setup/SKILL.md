---
name: setup
description: Install or update the flow workflow rules in the user's global CLAUDE.md, between markers, after they confirm. Invoke with /flow:setup, optionally with the path of the CLAUDE.md to update.
disable-model-invocation: true
argument-hint: 'optional path to a CLAUDE.md'
---

# /flow:setup

Put the workflow rules that the other flow skills assume into the user's CLAUDE.md. Touch only the marked block. Never write before the user confirms.

## Sources

The plugin ships its files two levels above this skill's base directory:

- `<base>/../../config/CLAUDE.md`: the rules.
- `<base>/../../config/templates/adr.md`: the ADR template.
- `<base>/../../.claude-plugin/plugin.json`: the plugin version.

If the rules file is missing (the skills were copied by hand, without the plugin), say so and stop.

## Target

1. If an argument gives a path, that file is the target.
2. Otherwise, if the environment variable `CLAUDE_CONFIG_DIR` is set (check with `printenv CLAUDE_CONFIG_DIR`), the target is `$CLAUDE_CONFIG_DIR/CLAUDE.md`.
3. Otherwise the target is `~/.claude/CLAUDE.md`.

The ADR template goes in a `templates/` folder next to the target, as `adr.md`.

## The block

The block is the rules file, wrapped in two marker lines:

```
<!-- flow:start v<plugin version> -->
...rules...
<!-- flow:end -->
```

Build it from the rules file:

- Drop its first heading and the paragraph under it, which are instructions for a person pasting by hand.
- Replace `~/.claude/templates/adr.md` with the real path of the template, as it will be written next to the target.
- The last section, "Optional preference", is the author's personal taste. Ask the user once whether to include it, and drop it if they say no.

## Steps

1. Resolve the target and read it. If it does not exist, it will be created.
2. Look for the marker lines in the target.
   - Found, same version, same content: say it is already up to date and stop.
   - Found, anything different: the block will be replaced.
   - Not found: the block will be appended after a blank line.
3. Check whether the ADR template already exists next to the target and differs from the plugin's. If it does, it will be overwritten, so say so.
4. Show the user the full block, the target path, whether it replaces or appends, and the ADR template path. Ask them to confirm. Stop here until they do. A message that already confirms (for example, one that says to write it now) counts.
5. On confirmation, write the block. Everything outside the markers stays byte for byte as it was. Copy the ADR template.
6. Report what was written and where. Tell the user the rules apply from the next session.

## Never

- Never edit anything outside the two markers.
- Never write a file the user did not see described in step 4.
- Never remove the markers: they are how a later run finds the block.
