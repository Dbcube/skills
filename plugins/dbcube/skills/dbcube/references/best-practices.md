# Best practices and security

Follow these in every query you write or review. Each behavior below was checked
against the released engines. Versions are **query-engine** versions, which are
separate from the npm version: see them with `npx dbcube version`.

## 1. What is safe, and what is not

| What you pass | SQL engines | What to do with request input |
|---|---|---|
| Values in `where`, `insert`, `update`, `upsert` | Sent as bind parameters | Safe from SQL injection. Still validate type and presence (section 3) |
| Column in `where`, `orderBy`, `groupBy`, `having`, `join` | Quoted since **v2.1.4**. Older engines copied names with `(` or a space into the SQL | Allowlist it (section 2) |
| Operator in `where` | Fixed list; an unknown one matches no rows | Allowlist it |
| Operator in `join` | Fixed list since v2.1.4 | Never take it from a request |
| `select([...])`, `selectRaw([...])` | **Written into the SQL as is** | Never. Only literals or allowlisted names |
| Column in `count/sum/avg/max/min(col)` | **Written into the SQL as is** | Never. Only literals or allowlisted names |
| Text of `raw(sql)` | **Written as is** | Never. Values go in the parameters array |

Quoting stops injection, not snooping: a quoted column from a request can still
filter or sort by `password_hash`. That is why the allowlist is always needed.

## 2. Columns and sort order from a request: allowlist

```ts
const SORTABLE = { name: "name", created: "created_at" } as const;

const key = String(req.query.sort);
const column = Object.hasOwn(SORTABLE, key) ? SORTABLE[key as keyof typeof SORTABLE] : "created_at";
const direction = req.query.dir === "asc" ? "ASC" : "DESC";

await db.table<User>("users").orderBy(column, direction).limit(20).get();
```

Never pass `req.query.sort`, `filter.name` or similar to a Dbcube method, even on
a patched engine.

## 3. Missing values: validate before the query

Since **query-engine v2.1.6** (npm 6.0.1), a condition whose value is `undefined`,
`null` or an empty list **throws**, and an `update()` / `delete()` whose WHERE ends
up empty throws too. On older engines, SQL databases **silently dropped** it and
the query ran without that filter. Validate anyway, so users get a clear 400
instead of a database error:

```ts
// ❌ before v2.1.6 this DELETED EVERY ROW when id was missing; now it throws
await db.table("users").where("id", "=", req.body.id).delete();

// ❌ before v2.1.6 whereIn with [] was skipped: it deleted every row of the tenant
await db.table("items").where("tenant", "=", t).whereIn("id", ids).delete();

// ✅
const id = Number(req.body.id);
if (!Number.isInteger(id)) throw new Error("id is required");
await db.table("users").where("id", "=", id).delete();

if (ids.length === 0) return;
await db.table("items").where("tenant", "=", t).whereIn("id", ids).delete();
```

- Old engines dropped it in reads too: a missing tenant or owner id returned everyone's rows.
- Optional filters: add the condition only when there is a value:
  `let q = db.table("orders"); if (status) q = q.where("status", "=", status);`
- To match NULL, use `whereNull(col)` / `whereNotNull(col)`. On MongoDB,
  `where(col, "=", null)` is allowed and matches null or missing fields.
- Before any `update()` or `delete()`, make sure every value is defined and every list is non-empty.

## 4. MongoDB: check types, not only presence

A request can send an object where you expect a string. On engines **before
v2.1.5**, `{ "$ne": null }` acted as an operator and `$where` ran as JavaScript:

```ts
// ❌ body.token = { "$ne": null } matched any user on old engines
await db.table("users").where("token", "=", body.token).first();

// ✅
if (typeof body.token !== "string") throw new Error("invalid token");
```

v2.1.5 rejects operators in values and in column names. It still accepts the typed
values the engine returns, so `where("_id", "=", row._id)` works. npm 6.0.1 also
compares the conflict keys of `upsert()` literally. Keep the type check anyway, above
all for `raw()`: its command document is sent as it is.

## 5. `raw()`: when and how

Use the builder first. Use `raw()` when the builder has no way to say it:
functions in a filter, `OR` across joined tables, CTEs, window functions, table
aliases, DDL.

```ts
// A function around a column: not possible in where() since v2.1.4
await db.raw("SELECT * FROM users WHERE LOWER(email) = LOWER(?)", [email]);
```

- **Placeholders:** `?` and `$1, $2…` both work on PostgreSQL, MySQL and SQLite
  since **v2.1.3**. Use one style per query, never both. On older engines use
  `$n` for PostgreSQL and `?` for MySQL and SQLite.
- **PostgreSQL jsonb operators** `?`, `?|`, `?&`: use `$n` placeholders in that query.
- **Never** build the SQL with template literals or `+` from variables. A column or
  table name cannot be a parameter: choose it from an allowlist of literals.
- **`IN` lists:** one placeholder per element:
  `ids.map(() => "?").join(", ")` with `ids` as the parameters. Check the list is not empty.
- **LIKE:** `["%" + q + "%"]` as a parameter is safe, but `%` and `_` inside `q` act as wildcards.
- **Inside a transaction use `trx.raw()`.** `db.raw()` runs outside it.
- **MongoDB:** `raw()` takes a JSON command document, with no placeholders. Build it
  with `JSON.stringify` from values whose type you checked.

## 6. Writes

- **Pick the fields.** `update(req.body)` lets the caller set `role` or `balance`:
  ```ts
  const { name, phone } = schema.parse(req.body);
  await db.table("users").where("id", "=", session.userId).update({ name, phone });
  ```
- **Always filter by owner or tenant** from the session, not from the request.
- Use `increment()` / `decrement()` for counters, not read-then-write.
- Use `transaction()` or `batch()` when several writes must succeed together, and
  `trx`, not `db`, inside the callback. Keep network calls out of transactions.
- `table:fresh` drops tables and `truncate()` empties them. Ask the user before
  running either on a database that may hold real data.

## 7. Performance

- Select only the columns you need and always put a `limit()` or `paginate()` on lists.
- Use `with()` for relations instead of a query per row.
- Insert many rows with one `insert([...])`, and walk large tables with `chunk()`.
- Add indexes for the columns you filter, join and sort by.
- Create the `dbcube.database(...)` handle once and share it, not one per request.

## 8. Connection and credentials

- Credentials go in environment variables. Never in `dbcube.config.js`, never in git.
- The application's database user must **not** be a superuser or own the server: give
  it only `SELECT, INSERT, UPDATE, DELETE` on its tables, and a separate user for
  migrations. With a superuser, one injection can become command execution.
- Keep `replicas × maxConnections` below the database limit.
- Do not return database error messages to the client: they can carry data.

## 9. Review checklist

1. Does any string from a request reach `select`, `selectRaw`, an aggregate, or the text of `raw()`?
2. Is every column, direction and operator from a request allowlisted?
3. Can any `where` value be `undefined`, `null` or `[]`?
4. On MongoDB, is every value from a request checked by type?
5. Does every query on user data filter by owner or tenant?
6. Does `update()` / `insert()` receive chosen fields instead of the whole body?
7. Is the query-engine v2.1.6 or newer, and npm 6.0.1 or newer?
