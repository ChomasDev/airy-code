# airy-code

An agent skill for writing code that is small, clean and easy to read at a glance, in any language.

It teaches a coding agent three things:

1. **What to write**: the smallest complete change. Reuse before writing, no abstractions or options
   nobody asked for, but never cut validation, security or error handling.
2. **How to shape it**: clean code. Early return, names that say what, small single-purpose
   functions, minimal state, modules as black boxes with a small public surface (without going
   extreme).
3. **How it looks**: an airy layout. Blank lines between logical blocks and between consecutive
   `if`s, `throw` inside braces, long objects split one item per line.

The full rules and a before/after example are in [`skills/airy-code/SKILL.md`](skills/airy-code/SKILL.md).

## Install

**Claude Code** (all your projects):

```sh
mkdir -p ~/.claude/skills/airy-code
curl -fsSL https://raw.githubusercontent.com/ChomasDev/airy-code/main/skills/airy-code/SKILL.md \
  -o ~/.claude/skills/airy-code/SKILL.md
```

For a single project, use `.claude/skills/airy-code/` inside the repo instead.

**Other agents** that read skills from `~/.agents/skills` (for example Codex): same command, with
`~/.agents/skills/airy-code` as the folder.

Then ask for it by name (`/airy-code`), or just write code: the agent loads it when you write,
refactor or review code, or say things like "clean code", "early return" or "more readable".

## Update

Run the install command again.

## License

[MIT](LICENSE)
