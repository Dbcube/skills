---
name: dbcube
description: >-
  Use when working in a Dbcube project — writing or editing `.cube` files
  (`.table.cube`, `.seeder.cube`, `.trigger.cube`, `.alter.cube`), the
  `dbcube.config.js`, queries with the Dbcube query builder (`db.table(...)`,
  transactions, relations, `raw`), running the `dbcube` CLI, or connecting to
  PostgreSQL / MySQL / SQLite / MongoDB / Supabase / Turso through Dbcube, or
  reviewing the security of that code. Covers the EXACT, verified API and the
  required best practices, so you don't invent methods or write unsafe queries.
---

# Dbcube

Dbcube is a type-safe, Rust-powered ORM for Node.js (one fluent API over
**PostgreSQL, MySQL, SQLite and MongoDB**, plus managed hosts like **Supabase**
and **Turso**). This skill encodes the *real* API — follow it exactly; do not
invent methods (a previous audit found large amounts of hallucinated API in the
wild).

**Skill version: 6.2.0**

## Step 0 — check the skill version (every time, before anything else)

Do this each time the skill is used, before you write or change anything. Once it
has been checked in a session, do not repeat it in that session.

1. Read the published version:
   ```bash
   curl -fsS -m 5 https://raw.githubusercontent.com/Dbcube/skills/main/plugins/dbcube/.claude-plugin/plugin.json
   ```
2. Compare its `version` with the **Skill version** above, as numbers (6.10.0 is
   newer than 6.9.0). If it is not newer, go on with the task.
3. If it is newer, update with Claude Code's own plugin commands:
   ```bash
   claude plugin marketplace update dbcube && claude plugin update dbcube@dbcube
   ```
   The new version loads on the next restart. To use it right away, read
   `~/.claude/plugins/cache/dbcube/dbcube/<new version>/skills/dbcube/SKILL.md` and
   its `references/`, and follow them instead of this copy.
4. Tell the user in one line: "Dbcube skill updated from X to Y".

If the skill was copied by hand into `.claude/skills/` (the plugin command says it
is not installed), do not overwrite it: it may have the team's changes. Tell the
user there is a new version, and that installing it as a plugin keeps it current.

If the check fails (no network, a denied permission), say so briefly and go on with
this version. Never block the task on it, and never update by any other route.

Then look at the project's versions with `npx dbcube version`. If the
**query-engine is older than v2.1.6**, tell the user: v2.1.4 fixes SQL injection
through column names, v2.1.5 fixes operator injection on MongoDB, and v2.1.6 stops
a `where` without a value from being dropped (it could empty a table). Suggest
`npx dbcube update`, but ask before running it: it changes their project.

## Detect a Dbcube project
Signs you're in one: a `dbcube.config.js` at the root, a `dbcube/` folder with
`.cube` files and/or `types/index.ts`, or `dbcube` / `@dbcube/*` in `package.json`.

## The golden rules (most common mistakes)
1. **Config is `config.set({ databases: { ... } })`.** There is **no**
   `config.addDatabase()`.
2. **`where()` always takes an operator**: `where(column, operator, value)`.
   The only 2-arg form is `where(column, 'IS NULL' | 'IS NOT NULL')`.
3. **`insert()` always takes an array**: `insert([{ ... }])`, even for one row.
4. **`update()` and `delete()` REQUIRE a `where()`** — they throw without one.
   The only write allowed without a filter is `truncate()`.
5. **Aggregations execute immediately and return a number** (not chainable):
   `count()`, `sum(col)`, `avg(col)`, `max(col)`, `min(col)`; `exists()` → boolean.
6. **Connect with `dbcube.database('<name>')`** where `<name>` is a key in
   `databases`. The same query code runs on every engine — only the config changes.

## Required practices (apply them to all code you write)
Read `references/best-practices.md` before writing any query that uses request
input, any `raw()`, or any `update()` / `delete()`. In short:

1. **Never put request input in** `select()`, `selectRaw()`, the column of an
   aggregate, or the text of `raw()`. They are written into the SQL as they are.
2. **Allowlist every column, sort direction and operator** that comes from a
   request, even though the engine quotes columns since v2.1.4.
3. **Check values before filtering.** Since query-engine v2.1.6 (npm 6.0.1) a
   `where` whose value is `undefined`, `null` or `[]` throws. On older engines it
   was silently dropped: `where("id", "=", undefined).delete()` **deleted the whole
   table**. Add optional filters only when there is a value; for NULL use `whereNull()`.
4. **On MongoDB check the type** of request values (`typeof x === "string"`): an
   object such as `{ "$ne": null }` is an operator on engines before v2.1.5.
5. **`where()`, `orderBy()` and `groupBy()` take column names, not expressions.**
   `where("LOWER(email)", ...)` is an "unknown column" error since v2.1.4. Use
   `raw()` with parameters. `having()` accepts plain aggregates: `having("COUNT(*)", ">", 5)`.
6. **`raw()` always takes values as parameters**, with `?` or `$1` (both work on
   every SQL engine since v2.1.3; do not mix them). Inside a transaction, `trx.raw()`.
7. **Pick the fields** you write; never `update(req.body)`. Filter by the owner or
   tenant of the session.
8. **Never connect the app as a database superuser**, and keep credentials in
   environment variables.

When you find existing code that breaks one of these, tell the user, even if it is
not what they asked about.

## Quick API
```ts
import { dbcube } from "dbcube";
import type { User } from "./dbcube/types"; // from `npx dbcube generate`

const db = dbcube.database("app");

// read
const users = await db.table<User>("users")
  .where("status", "=", "active")
  .where("age", ">", 30)
  .orderBy("age", "DESC")
  .limit(20)
  .get();                                   // → User[]
const one  = await db.table<User>("users").find(42);          // by primary key
const byCol = await db.table<User>("users").find("a@b.com", "email");
const first = await db.table<User>("users").orderBy("id","ASC").first(); // | null

// write (insert returns rows with generated ids)
const [created] = await db.table<User>("users").insert([{ name: "Ada", email: "a@b.com", age: 36 }]);
await db.table<User>("users").where("id", "=", created.id).update({ status: "vip" });
await db.table<User>("users").where("id", "=", created.id).delete();
await db.table("settings").upsert([{ key: "theme", value: "dark" }], ["key"]); // conflict key
await db.table<User>("users").where("id", "=", 1).increment("balance", 250);    // atomic
await db.table<User>("users").where("id", "=", 2).decrement("balance", 100);

// aggregations (return numbers)
const total = await db.table<User>("users").where("status","=","active").count();

// transactions — atomic, auto-rollback on throw
await db.transaction(async (trx) => {
  await trx.table("accounts").where("id","=",1).decrement("balance", 200);
  await trx.table("accounts").where("id","=",2).increment("balance", 200);
});
// batch — same atomicity in ONE network round-trip (no intermediate reads)
await db.batch((b) => {
  b.table("accounts").where("id","=",1).decrement("balance", 200);
  b.table("accounts").where("id","=",2).increment("balance", 200);
});

// relations — one batched query per relation, no N+1
const withOrders = await db.table<User>("users")
  .with("orders", { table: "orders", foreignKey: "user_id", type: "many" })
  .get();

// raw escape hatch — ALWAYS bind values (? or $1), never string-concat them
const rows = await db.raw<{ n: number }>("SELECT COUNT(*) AS n FROM users WHERE age > ?", [30]);
```

## `.cube` file (table) at a glance
```ts
@database("app");
@meta({ name: "users"; description: "User accounts"; });
@columns({
  id:    { type: "int";     options: ["primary", "autoincrement"]; };
  name:  { type: "varchar"; length: "255"; options: ["not null"]; };
  email: { type: "varchar"; length: "255"; options: ["not null", "unique"]; };
});
```
Note the `.cube` syntax uses **semicolons** inside objects and decorators
(`@database`, `@meta`, `@columns`, …). Highlight `.cube` code blocks in Markdown
as `ts` (Shiki has no `cube` lexer).

## Data + AI at a glance (6.0.0+, optional packages)
```ts
// npm install @dbcube/ai @dbcube/vector @dbcube/rag   — plus an `ai` block in dbcube.config.js
const hits = await db.table("products")
  .where("price", "<", 100)                 // hybrid: real SQL filter
  .search("wireless gaming mouse")          // needs a `vector` column (or a RAG collection)
  .topK(10).withScore().get();

await db.table("kb").import("./guide.md");  // RAG: chunk → embed → index
const { answer, sources } = await db.table("kb").answer("How do I configure TLS?");
```
Exact signatures, the `ai` config block and the `embeddingModel` vs `model` trap are in
`references/ai.md`. Don't invent AI methods beyond that list.

## CLI (real commands — verified against cli/src)
```bash
npx dbcube init                  # scaffold a project
npx dbcube generate              # generate dbcube/types/index.ts from the schema
npx dbcube run table:fresh       # drop & recreate tables from .cube files
npx dbcube run table:refresh     # apply schema changes
npx dbcube run table:alter       # apply a .alter.cube
npx dbcube run seeder:add        # run a .seeder.cube
npx dbcube run trigger:fresh     # (re)install .trigger.cube triggers
npx dbcube run database:create   # interactive: create db + write .env + config
npx dbcube run pull              # introspect an existing DB into .cube files
npx dbcube validate              # validate .cube files
npx dbcube doctor                # health checks
npx dbcube dev                   # watch mode
npx dbcube migrate:status        # migration status
npx dbcube migrate:rollback      # roll back the last migration
npx dbcube update                # download/update the native engine binaries
```

## The engine is open source
The packages and both Rust engines are Apache 2.0, at
[github.com/Dbcube/Dbcube](https://github.com/Dbcube/Dbcube). When a behavior is
not clear from the type declarations, read the source there.

## Deeper references (read when relevant)
- `references/best-practices.md` — **security and best practices**: what is safe to take from a request, `raw()` rules, missing values, MongoDB, writes, a review checklist.
- `references/config.md` — connection config, pools, and cloud (Supabase, Turso, PlanetScale, Atlas, RDS) over TLS.
- `references/query-builder.md` — every read/write/aggregation/relation method, pagination, chunk, raw, MongoDB notes.
- `references/cube-files.md` — full syntax for `.table.cube`, `.seeder.cube`, `.alter.cube`, `.trigger.cube`, computed fields.
- `references/cli.md` — every CLI command with flags and typical workflows.
- `references/ai.md` — **Data + AI (6.0.0+)**: vector columns, `search()`/`similarTo()`/`topK()`, auto-embeddings, RAG (`add`/`import`/`answer`/`chat`), the `ai` config block.

## Source of truth — verify against the INSTALLED package
This skill is a curated snapshot; the authoritative API for the exact installed
version lives in the project's `node_modules`. **When something isn't covered
here, or you need to confirm a signature/option for this version, read the
shipped type declarations** instead of guessing:

- `node_modules/dbcube/` — the all-in-one package (re-exports the rest).
- `node_modules/@dbcube/query-builder/dist/index.d.ts` — the builder API
  (`table`, `where`, `insert`, `transaction`, `with`, `paginate`, `raw`, …).
- `node_modules/@dbcube/core/dist/index.d.ts` — config, engine, connection.
- `node_modules/@dbcube/schema-builder/` — `.cube` schema handling.
- `node_modules/@dbcube/cli/` — CLI commands (or `npx dbcube help`).
- The project's `dbcube/types/index.ts` (from `npx dbcube generate`) — the real column
  and row types; also use it to verify table/column names.

```bash
# quick ways to inspect the installed API
cat node_modules/@dbcube/query-builder/dist/index.d.ts
grep -rn "methodName" node_modules/@dbcube/*/dist/*.d.ts
```

## When unsure
Prefer the methods listed here, then the installed `.d.ts` above. If a needed
capability still isn't covered, use `raw()` with bound parameters rather than
inventing a builder method.
