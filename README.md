# Dbcube — Claude Code skill

Make Claude Code **natively understand Dbcube**: `.cube` files
(`.table.cube`, `.seeder.cube`, `.trigger.cube`, `.alter.cube`),
`dbcube.config.js`, the type-safe query builder (transactions, relations,
`raw`), the CLI, and cloud config (Supabase, Turso, PlanetScale, Atlas, RDS).

The skill encodes the **real, verified API** so Claude doesn't invent methods.

## Install (recommended — as a plugin from GitHub)

In Claude Code:

```
/plugin marketplace add Dbcube/skills
/plugin install dbcube@dbcube
```

Then restart Claude Code if prompted. The `dbcube` skill activates automatically
whenever you work in a Dbcube project (a `dbcube.config.js`, a `dbcube/` folder
with `.cube` files, or `dbcube`/`@dbcube/*` in `package.json`).

> `Dbcube/skills` is `https://github.com/Dbcube/skills`. Use your own
> `owner/repo` if you fork it.

## Install (manual — personal or project skill)

Copy the skill folder into one of:

- **Personal** (all your projects): `~/.claude/skills/dbcube/`
- **Project** (committed to a repo, shared with the team): `.claude/skills/dbcube/`

```bash
# personal
mkdir -p ~/.claude/skills
cp -r plugins/dbcube/skills/dbcube ~/.claude/skills/dbcube

# or project-local
mkdir -p .claude/skills
cp -r plugins/dbcube/skills/dbcube .claude/skills/dbcube
```

The skill is the folder containing `SKILL.md` plus its `references/`.

## What's inside

```
skills/
├── .claude-plugin/marketplace.json     # marketplace listing (for /plugin)
└── plugins/dbcube/
    ├── .claude-plugin/plugin.json
    └── skills/dbcube/
        ├── SKILL.md                    # entry point: golden rules + quick API
        └── references/
            ├── config.md               # connection config, pools, cloud/TLS
            ├── query-builder.md        # every read/write/aggregation/relation
            ├── cube-files.md           # .table/.seeder/.alter/.trigger syntax
            ├── cli.md                  # every CLI command + workflows
            ├── ai.md                   # vector columns, semantic search, RAG
            └── best-practices.md       # security, raw(), review checklist
```

## Updates

Each time it is used, the skill checks the version published in this repo. If there
is a newer one, Claude updates the plugin with Claude Code's own commands and tells
you. The only request is a download of `plugin.json` from GitHub; it sends nothing
about your project. To update by hand:

```bash
claude plugin marketplace update dbcube
claude plugin update dbcube@dbcube
```

Versions before 6.1.0 do not check by themselves: update once by hand. A copy made
by hand in `.claude/skills/` is never overwritten; you are only told about the new
version.

**Publishing a version:** change the number in `marketplace.json` (twice),
`plugin.json` and the "Skill version" line of `SKILL.md`. They must match, or the
skill will try to update every time.

## Verify it loaded

Ask Claude Code something like *"how do I write an update query in Dbcube?"* — it
should answer with `db.table(...).where(col, op, val).update({...})` and remind
you that `update()` requires a `where()`.

## License

MIT.
