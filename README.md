# agentic-design-tools

A curated library of [Claude Code](https://claude.com/claude-code) skills for UI/UX design workflows —
design-system audits, accessibility review, and design-to-dev handoff specs — built from 17+ years of
running enterprise design systems, now encoded as reusable agent instructions.

## What's here

| Skill | Use it when |
|---|---|
| [`design-system-audit`](./skills/design-system-audit/SKILL.md) | Checking a codebase for token drift, duplicate primitives, or inconsistent component APIs |
| [`a11y-review`](./skills/a11y-review/SKILL.md) | Reviewing a component or page against WCAG 2.2 AA before it ships |
| [`handoff-spec`](./skills/handoff-spec/SKILL.md) | Turning a design into a structured, dev-ready handoff spec |

## Installing a skill

Claude Code loads skills from `.claude/skills/<name>/SKILL.md` in a project, or `~/.claude/skills/<name>/SKILL.md`
for every project on your machine.

**Project-level** (recommended for design-system-audit, since it needs repo context):

```bash
mkdir -p .claude/skills
cp -r path/to/agentic-design-tools/skills/design-system-audit .claude/skills/
```

**User-level** (available in every project):

```bash
cp -r path/to/agentic-design-tools/skills/a11y-review ~/.claude/skills/
```

Claude Code picks the skill up automatically based on its `description` frontmatter — no manual invocation
needed, though you can also call it explicitly (e.g. `/a11y-review`) depending on your Claude Code version.

## Adding a new skill

1. `skills/<name>/SKILL.md` with YAML frontmatter (`name`, `description`) followed by instructions.
2. Write the `description` to include concrete trigger phrases — that's what Claude Code matches against to
   decide when to load it.
3. Keep instructions procedural (what to check, in what order, how to report) rather than explaining design
   theory the model already knows.
4. Add a row to the table above.

## License

MIT — see [LICENSE](./LICENSE).
