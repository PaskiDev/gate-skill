# gate-skill

Claude / Cursor / Copilot Skill for authoring **Gate** (`.gate`) workflow files
in the Torii / Gitorii ecosystem.

Gate is a domain-specific language for version control automation: saves, syncs,
mirrors, releases, multi-platform pushes — with first-class concurrency and error
handling. This skill teaches an LLM to write `.gate` files that match the
[gate-spec v0.1](https://gitlab.com/paskidev/gate/-/blob/main/gate-spec.md)
exactly: no semicolons, native Torii functions only, mandatory `on_error` for
network ops, mandatory `timeout` for `await`.

## Install

Copy `SKILL.md` into your skill directory:

- **Claude Code**: `~/.claude/skills/gate-skill/SKILL.md`
- **Cursor**: `.cursor/rules/gate-skill.md`
- **Other**: any system that loads markdown skills / rules / agents.

## Triggers

The skill auto-activates when:

- Editing or creating any `.gate` file
- User mentions "gate workflow", "gate file", "deploy.gate", etc.
- User asks to automate a torii operation declaratively
- User invokes `/gate`

## License

Apache 2.0. See `LICENSE`.

## Status

Gate is currently archived upstream. The spec frozen here is `gate-spec v0.1`.
The pivot is `gate-rs` (parser, future Apache) + `gate-runtime` (proprietary
interpreter). The skill stays useful for authoring; runtime execution awaits
those projects.
