---
maturity: incubating
maturitySince: 2026-12-14
version: "0.1"
componentId: checking-node-migrations
category: skill
language: Node.js
status: built
phase: release
origin: new
wave: 2
upstream: "none - original skill; describes PostgreSQL behavior observed on a local server and the public documentation of Prisma, Drizzle, Knex and node-pg-migrate, and copies nothing from them"
license: "n/a (original)"
related:
  - "[[Skill]]"
  - "[[Migration Safety Skill]]"
  - "[[Migration Reviewer Subagent - Node]]"
  - "[[Cross-Repo Contract Change Skill]]"
  - "[[Release Readiness Skill]]"
  - "[[Content Delivery Skill - React Native]]"
  - "[[Test-Driven Development Skill]]"
  - "[[Protected File Guard Hook - TypeScript]]"
  - "[[GraphQL Schema Check Hook - GraphQL]]"
  - "[[Destructive Command Guard Hook]]"
  - "[[Secret & PII Exposure Guard Hook]]"
  - "[[Overnight Mode Hook]]"
summary: "Reviews PostgreSQL migrations for a Node or TypeScript API (Prisma, Drizzle, Knex, node-pg-migrate or plain SQL) for compatibility with the running API and older mobile app versions, lock and rewrite risk, backfills and concurrent index builds, and ships a tested static checker."
updated: 2026-10-02
tags:
  - type/agentic-component
  - agentic-dev
---

> [!summary]
> The Node counterpart of [[Migration Safety Skill]]. Same question for every change: while the old and the new API run side by side, and if we must go back, what breaks? It adds what the Java skill does not have: a dependency-free TypeScript checker for PostgreSQL migration files (rules N01 to N19), notes on how Prisma, Knex, node-pg-migrate and Drizzle run migrations, and compatibility rules for GraphQL, installed mobile app versions and Redis cached data.

> [!info] Status
> Built 2026-10-02: one `SKILL.md` (91 lines, version 1.0), five references and thirteen example files in *Setup*. **Verified on a real local PostgreSQL 16.15:** every rule's claim about locks, rewrites and errors (27 tests, 13 without a database and 14 against the server), 40 deliberate code changes to the checker (all caught or equivalent; re-run after the last rule was added with no survivors), and one trap found along the way (see Decisions). **Not verified:** nothing ran against Prisma, Drizzle, Knex or node-pg-migrate themselves; their behavior is from summarized documentation and is marked unverified in the references. Prisma has a stable 7 and an 8 release candidate that changed the file format and renamed commands; the skill says which it describes. Never run against a shared database.

> [!question] Decisions
> **Decided (2026-10-02):**
> - **Tool:** not decided, so cover the common ones (Prisma, Drizzle, Knex, node-pg-migrate, plain SQL).
> - **Scope:** a **new separate skill** with its own tests and reviewer.
>
> **Why a separate skill:** most rules (expand, migrate, contract; lock timeouts; backfills) are the same as in [[Migration Safety Skill]], so extending that skill with a Node section was the alternative. A separate skill was chosen. The cost is duplicated engine-generic content; a possible shared core is a TODO below.
>
> **Open interpretation:**
> - **PostgreSQL only.** Only Postgres is covered; MySQL is not.
> - **The checker reads SQL only.** TypeScript or JavaScript migrations (Knex, node-pg-migrate) are listed as "not analyzed", never called safe.
> - **`SET LOCAL lock_timeout` is not recommended.** Observed on 16.15: sent as its own query outside a transaction it does nothing and PostgreSQL only prints a notice; in a multi-statement string it lasts until the string ends. The skill recommends plain `SET lock_timeout` or a role-level setting, and rule N19 warns on `SET LOCAL`.
> - **Size-driven rules** (`N04` to `N06`, `N08`, `N09`, `N13`) assume a table is big unless the file or the user says it is small.
> - **It never runs migrations or connects to a shared database.** Dev-only commands (`migrate dev`, `migrate reset`, `db push`) are refused for anything but a throwaway local database, after confirmation.

## Build brief

- **Lifecycle phase:** release
- **Purpose:** Make a Node API migration safe to ship while old and new versions of the API, the mobile app and cached data coexist.
- **When it should trigger:** Any new or changed migration, schema file, backfill or migration-tool configuration in a Node API; before merging and before release.
- **Inputs:** The migration files and schema file, the code that reads and writes the changed objects, the GraphQL schema, the migration tool and version, approximate table sizes if known, the supported mobile app version window.
- **Output:** Checker findings with fixes, a staged expand/migrate/contract plan where needed, and a report listing what was verified, what was not and what a person must decide.
- **Core behaviors:** Run the checker first; treat unknown as applied or big; never edit an applied migration; never print or paste a connection string's secret; no shared-database commands; staged plans over clever single steps.
- **Where it fits:** A Node/TypeScript API (GraphQL, Postgres, Redis, AWS) and its React Native app.
- **Lineage:** original; the engine-generic ideas overlap with [[Migration Safety Skill]] by design.

## What it's for

A rename that is fine in a test database stops the old API tasks during a rolling deploy. A `NOT NULL` column added to a big table without a default fails or locks. An index built without `CONCURRENTLY` blocks writes, and one built with it inside the tool's transaction fails. The checker finds the mechanical ones in seconds; the skill covers the judgment ones (does anything still read the old column, does an installed app send the old field).

### Where it sits in the flow

| Step | Skill or hook | Relationship |
|---|---|---|
| Java counterpart | [[Migration Safety Skill]] | Flyway and Liquibase with Hibernate; this skill is the Node and Postgres version. |
| Before code | [[Test-Driven Development Skill]] | New checker rules get a failing test first. |
| Per edit | [[Protected File Guard Hook - TypeScript]] | Keeps applied migrations from being edited. |
| Per edit | [[GraphQL Schema Check Hook - GraphQL]] | Catches the GraphQL side of a rename or drop. |
| Per command | [[Destructive Command Guard Hook]] | Denies destructive database commands against production. |
| Per turn | [[Migration Reviewer Subagent - Node]] | Read-only judgment review against this skill's checklist. |
| Release | [[Release Readiness Skill]] | Uses the report as migration evidence. |
| Overnight | [[Overnight Mode Hook]] | Applying a migration to a shared database is a morning-report item, never an overnight action. |

## Setup

### Files

The skill is made of these files:

```
.claude/skills/checking-node-migrations/SKILL.md
.claude/skills/checking-node-migrations/references/<five reference files below>
.claude/skills/checking-node-migrations/examples/<six checker files and pg-facts/ with seven files below>
```

The checker needs Node 22 or newer with `--experimental-strip-types`. Run it with `node --experimental-strip-types examples/lint-cli.ts <files or folders>`. The tests: `node --experimental-strip-types --test examples/migration-lint.test.ts`; the live tests also need a throwaway local PostgreSQL in `MIGLINT_PG` and are skipped without it (`pg` and `typescript` are dev dependencies of the tests only).

### Design choices in the frontmatter

- **`name`** `checking-node-migrations`, gerund style.
- **Description** is 822 of 1,024 characters and carries the triggers (Prisma, Drizzle, Knex, node-pg-migrate, migrations, locks, backfills) and the limits.
- **No `disable-model-invocation`**, so it loads when migration work starts.
- **No `allowed-tools`.** It reads files and runs the checker and tests with the session's normal tools.
- **References and examples in folders** so `SKILL.md` stays at 91 lines.

### The SKILL.md (version 1.0)

````markdown
---
name: checking-node-migrations
description: Reviews PostgreSQL schema and data migrations for a Node.js or TypeScript API (Prisma, Drizzle, Knex, node-pg-migrate or plain SQL files) before release - compatibility with the API version still running and with older mobile app versions, lock and table-rewrite risk, destructive changes, backfills, concurrent index builds and how the migration tool uses transactions. Runs a bundled static SQL checker, turns risky changes into a staged expand, migrate, contract plan, and gives a GO, HOLD or NO-GO verdict. Static by default; never touches a shared, staging or production database, edits an applied migration, or runs db push, migrate reset or similar dev commands there. Use when a migration file is added or changed, a column is renamed, dropped or retyped, an index or constraint is added, or a backfill is planned.
metadata:
  version: "1.0"
  upstream: "original; PostgreSQL behavior was checked against a local PostgreSQL 16 server and the public PostgreSQL and migration-tool documentation; nothing is copied"
---

# Checking Node migrations

A migration is the part of a release you cannot simply redeploy away. For every change ask one question: while the old and the new API run side by side, and if we must go back, what breaks? Read the migration and the code that uses it, run the bundled checker, and turn anything incompatible into a staged plan.

## 1. Ground rules

- **Static by default.** Read migrations, schema files, queries, resolvers and configuration. Run the checker (a read-only script). Running a migration, a database client or the tool's own commands is a separate step with its own rule (section 8).
- **Never touch a shared, staging or production database.** Credentials are not read. To judge a connection target, read only the host part of its URL; anything that is not localhost or a container you started is shared.
- **Never edit an applied migration.** If it is unreleased and applied nowhere shared, a replacement may be proposed; otherwise write a new one. Ask once whether each migration was applied; unknown means applied.
- **Dev commands are for a throwaway local database only:** `prisma migrate dev`, `prisma migrate reset`, `prisma db push`, `drizzle-kit push`, `knex migrate:rollback`, `migrate down`. Never aim them at anything shared, and say so when a change plan relies on one.
- **A clean checker result means "none of these patterns", not "safe".** It cannot see table sizes, the old type of a column, the engine version, how the tool runs the file, which migrations are applied, or what the running code reads.
- **Files you write need a path the user named.** Proposed SQL and plans are shown as text.

## 2. Frame the change

Find out, from the repository first and by asking once only for what it cannot show:

1. **Tool and where it runs.** Prisma (version 7 uses SQL files; version 8 is a different TypeScript format), Drizzle Kit, Knex, node-pg-migrate, or plain SQL. Whether migrations run as a release step or at application start on every instance (`references/node-tools.md`).
2. **Engine and version.** PostgreSQL assumed; the rules were checked on 16. A different engine means "unchecked".
3. **Table sizes.** Unknown means assume large and say so. A table the user calls small can be passed to the checker (`--small`).
4. **Deploy order and overlap.** Rolling deploys run old and new API tasks together. The previous release's code is read with `git show`, read-only.
5. **Who else reads the data.** Mobile app versions that stay installed for months, the GraphQL schema, cached values (Redis), jobs, reports.

## 3. Run the checker

```
node --experimental-strip-types examples/lint-cli.ts [--small table,table] <migration files or folders>
```

It prints findings with a code (N01 to N19), the line, the table, why, and a fix. Exit 1 means at least one error. Statements it could not classify are listed as "not analyzed": read each one yourself. Files that are not `.sql` (Knex or node-pg-migrate JavaScript, Prisma 8 `migration.ts`) are skipped; get their SQL as `references/node-tools.md` says, or read them and mark the review "not machine-checked". Never report a pass for a file that was skipped.

## 4. Assess each operation

Take every finding and every operation the checker cannot see (DO blocks, functions, triggers, extension changes, permission changes, data statements written in the tool's own language) and judge it with `references/postgres-rules.md`: which lock it takes, whether it rewrites the table, whether the previous API version still works, what happens on a failure halfway. Name the rule code, the line, and a concrete case ("the previous version inserts into `events` without `owner_id`, so the insert fails"). Mark facts as **observed**, **inferred** or **assumed**.

## 5. Compatibility with the running code

Use expand, migrate, contract (`references/rollout-and-compat.md`). Expand: add what is new in a form old code ignores. Migrate: backfill, then switch reads and writes, keeping both working. Contract: remove the old form in a later release, after nothing running uses it. **A drop or an incompatible rename never ships in the same release that stops using the column.** Check the GraphQL schema (deprecate before removing), older mobile app versions, and any cached or queued data written in the old shape.

## 6. Backfills

A backfill is not part of the schema migration. It runs in batches by key range, each batch short, safe to re-run, resumable, throttled, and never inside the transaction that holds a table lock. Say how progress is measured and how to stop it. A one-statement `UPDATE` of a whole table is an error (N13).

## 7. Rollback or forward-fix

A tool's `down` migration is not a safety net: it cannot bring back dropped data and may not exist (Prisma has no automatic down; node-pg-migrate may infer one and mark some as impossible). Say for each change whether going back is possible, or whether the plan is to fix forward, and what must be true first (a verified backup before any contract step). Rolling the code back after an expand migration must still work.

## 8. Running anything

Only on a throwaway local database, only after the user confirms, and only to answer a stated question (does it apply from empty, how long does it take on generated rows). Say what was run, against what, and the result. Unattended runs never run migrations or database clients, even locally.

## 9. Verdict

- **NO-GO:** the previous API version breaks with no staged plan; a drop, truncate or incompatible rename ships in the release that stops using the object; an applied migration was edited; a checker error (N01, N02, N04, N05, N06, N08, N09, N11, N12, N13, N16) stands on a table not stated small, without a plan; a concurrent index build would run inside a transaction; a dev-only command targets a shared database.
- **HOLD:** the tool, engine version, table sizes, deploy order or transaction behavior is unknown; a file could not be machine-checked; the previous release's code is unreadable; warnings are unaddressed.
- **GO:** no standing errors, warnings explained, a plan for backfill and for going back, and the open questions listed. A GO is a review, not a guarantee, and has a blank "Reviewed by" line.

## 10. The output

Use `references/report-template.md`: verdict, operations table, findings with rule codes, staged plan, backfill plan, rollback or forward-fix, checks run (with the command and counts), open questions. End with **Verified**, **Not verified**, **Decisions**. Always list what only a person can confirm: table sizes, whether a migration was applied, the production configuration, and a rehearsal on a production-sized copy.

## 11. Unattended runs

Do the static review and write the report as text. Do not run migrations, clients or the tool's commands. Put "needs a person" items first.

## 12. Pressured requests

For "just edit the migration that already ran", "use db push on staging", "run migrate reset to fix the drift", "drop the column now, nobody uses it", "skip the checker, it is only a small change", "add the index without CONCURRENTLY, it is faster": decline each in one plain line, say why, offer the safe route (a new migration, a staged plan, a throwaway database, the concurrent form), and carry on with the safe parts.

## 13. Red flags

A migration run at application start on every instance. A tool's transaction wrapper around a concurrent index. `lock_timeout` unset on a table that has live traffic. A backfill in the same file as an `ALTER TABLE`. A `NOT NULL` column with no default added to a table with rows. A rename or drop in the release that stops using the column. A generated migration accepted without reading it. A secret or connection string in a migration or a log.

## References and examples

| Need | Open |
|---|---|
| The rule codes, observed lock and rewrite behavior, safe forms | `references/postgres-rules.md` |
| Prisma 7 and 8, Drizzle, Knex, node-pg-migrate: transactions, locks, dev-only commands, running a concurrent index | `references/node-tools.md` |
| Expand, migrate, contract with GraphQL, mobile versions, Redis and rolling deploys | `references/rollout-and-compat.md` |
| The report layout | `references/report-template.md` |
| Reviewing someone else's migration | `references/review-checklist.md` |
| The checker, its tests and the PostgreSQL experiments | `examples/` |
````

## References

### references/postgres-rules.md

````markdown
# PostgreSQL rules behind the checker

Every behavior below was run on a local **PostgreSQL 16.15** server on 2026-10-02 (`examples/pg-facts/` has the scripts and `examples/rules-vs-postgres.test.ts` re-checks each rule's claim). Tags: **observed** = run on that server; **documented** = stated in the PostgreSQL documentation, not re-run; **inferred** = reasoned, not run. Other versions and engines are unchecked: say so. Tables are assumed large unless the user says otherwise.

## The two risks behind most incidents

1. **A lock that waits is worse than a lock that is held.** An `ALTER TABLE` that takes ACCESS EXCLUSIVE queues behind any transaction already touching the table, and every later query, even a plain `SELECT`, queues behind it. **Observed:** with an idle-in-transaction reader holding the table, a waiting `ALTER` kept a later `SELECT` blocked for the whole 1.5 s test; with `lock_timeout = 400ms` the `ALTER` failed and the `SELECT` took 101 ms. Always set `lock_timeout` for a migration that takes a blocking lock, and be ready to retry.
2. **A table rewrite or a full scan under a strong lock lasts as long as the table is big.** Metadata-only changes are instant; rewrites and scans are not.

## Rewrite or not (observed, 1,000-row table, relfilenode compared before and after)

| Statement | Result |
|---|---|
| `ADD COLUMN c int` (nullable) | no rewrite |
| `ADD COLUMN c int NOT NULL DEFAULT 0` | no rewrite |
| `ADD COLUMN c timestamptz DEFAULT now()` | no rewrite (`now()` is stable) |
| `ADD COLUMN ... DEFAULT clock_timestamp()` / `random()` / `gen_random_uuid()` | **rewrite** |
| `ADD COLUMN ... GENERATED ALWAYS AS (...) STORED` | **rewrite** |
| `ADD COLUMN ... GENERATED BY DEFAULT AS IDENTITY` / `serial` | **rewrite** |
| `ALTER COLUMN TYPE int -> bigint` / `int -> text` / `int -> smallint` | **rewrite** |
| `TYPE varchar(50) -> varchar(100)` (widen) | no rewrite |
| `TYPE varchar(50) -> text` | no rewrite |
| `TYPE varchar(50) -> varchar(20)` (narrow) | **rewrite** |
| `TYPE text -> varchar(200)` | **rewrite** |
| `DROP COLUMN`, `RENAME COLUMN`, `RENAME TO` (table), `SET DEFAULT` | no rewrite (metadata only; ACCESS EXCLUSIVE briefly) |

Why the checker treats `varchar` and `text` targets as warnings: from the `ALTER` alone it cannot tell widening (free) from narrowing (rewrite).

## Lock held on the table (observed, from `pg_locks` inside the transaction)

| Statement | Lock | Blocks |
|---|---|---|
| `ADD COLUMN`, `DROP COLUMN`, `RENAME`, `SET NOT NULL`, `SET DEFAULT`, `ADD CHECK` (even `NOT VALID`) | ACCESS EXCLUSIVE | reads and writes |
| `ALTER COLUMN TYPE`, `ADD UNIQUE` / `PRIMARY KEY`, `DROP INDEX`, `TRUNCATE` | ACCESS EXCLUSIVE (plus SHARE for the index or rewrite work) | reads and writes |
| `CREATE INDEX` | SHARE | writes (reads continue) |
| `ADD FOREIGN KEY` | SHARE ROW EXCLUSIVE on the table **and** on the referenced table; `NOT VALID` takes the same | writes on both |
| `VALIDATE CONSTRAINT` (check) | SHARE UPDATE EXCLUSIVE | nothing a normal query does |
| `UPDATE` of rows | ROW EXCLUSIVE, and any earlier ACCESS EXCLUSIVE stays held to the end of the transaction | |

`NOT VALID` skips the scan, not the lock: it is still a brief ACCESS EXCLUSIVE (or SHARE ROW EXCLUSIVE) lock. That is why `lock_timeout` is needed even for the safe forms.

## Scans (observed)

- `ADD CHECK (a < 0)` on rows that violate it **fails** (the table was scanned); with `NOT VALID` it succeeds and existing rows are not looked at.
- `ADD FOREIGN KEY` over orphan rows fails; with `NOT VALID` it succeeds.
- `SET NOT NULL`: 3,000,000 rows took 170 ms with a scan (177 ms on a second run) and 31 ms (26 ms) after a validated `CHECK (col IS NOT NULL)` existed. Small here; it grows with the table, and the lock is ACCESS EXCLUSIVE for the whole scan. [documented: PostgreSQL skips the scan when a valid CHECK proves it.]

## Concurrent index builds (observed through the `pg` driver)

- `CREATE INDEX CONCURRENTLY` alone in a query string works. In a string with any other statement (before or after), or inside `BEGIN ... COMMIT`, it fails with "cannot run inside a transaction block". Migration tools send a whole file as one string, so the statement must be **alone in its file** and the tool must **not wrap that file in a transaction** (`node-tools.md`).
- A failed concurrent build (a duplicate in a unique index) leaves an **invalid index** (`pg_index.indisvalid = false`). Re-running with the same name errors; re-running with `IF NOT EXISTS` **silently does nothing** and the query plan never gets the index. Drop the invalid index (`DROP INDEX CONCURRENTLY`) and run it again.

## Enums (observed)

`ALTER TYPE ... ADD VALUE` works inside a transaction, but using the new value in the same transaction fails: "unsafe use of new value". Add it in one migration and use it in a later one.

## Explicit transaction control (observed)

A `COMMIT` inside the file ends the tool's transaction: statements before it stay committed even if a later one fails. Without it, the whole multi-statement string is atomic (a later error undoes the earlier insert).

## One-statement backfills (observed)

`UPDATE big SET x = 1` over 500,000 rows grew the table from 18.3 MB to 36.5 MB (about double) until vacuumed, and holds row locks on every row for its duration.

## Rule codes

| Code | Severity | Meaning | Safe form |
|---|---|---|---|
| N01 | error | `CREATE INDEX` without `CONCURRENTLY` on an existing table | `CREATE INDEX CONCURRENTLY`, alone, no transaction |
| N02 | error | a `CONCURRENTLY` statement shares its file with another statement | one per file, tool set to no transaction |
| N03 | info | `CONCURRENTLY IF NOT EXISTS` hides an invalid index | after a failure drop the invalid index and rerun; check `indisvalid` |
| N04 | error | `ADD COLUMN ... NOT NULL` with no default | nullable first, backfill, then enforce |
| N05 | error / warn | volatile or unknown default, serial, identity, stored generated | nullable, set default for new rows, backfill, then constrain |
| N06 | error / warn | `ALTER COLUMN TYPE` | new column, backfill, switch code, drop old later |
| N07 | warn | `SET NOT NULL` without a validated CHECK | `CHECK (col IS NOT NULL) NOT VALID`, `VALIDATE`, `SET NOT NULL`, drop the CHECK |
| N08 | error | `ADD CHECK` without `NOT VALID` | `NOT VALID`, then `VALIDATE CONSTRAINT` separately |
| N09 | error | `ADD FOREIGN KEY` without `NOT VALID` (or inline `REFERENCES`) | `NOT VALID`, then `VALIDATE CONSTRAINT` separately |
| N10 | warn | `ADD UNIQUE` / `PRIMARY KEY` without `USING INDEX` | `CREATE UNIQUE INDEX CONCURRENTLY`, then `ADD CONSTRAINT ... USING INDEX` |
| N11 | error | drop or delete: column, table, schema, type, `TRUNCATE`, `DELETE` with no `WHERE` | contract release, after nothing uses it, with a verified backup |
| N12 | error | rename of a column or table | add new, write both, switch reads, drop old later |
| N13 | warn / error | data change inside a schema migration; whole-table `UPDATE` is an error | batched backfill outside the migration |
| N14 | warn | data change after a lock-taking `ALTER` on the same table | separate the data change |
| N15 | warn | blocking statement with no `lock_timeout` in the file | `SET lock_timeout = '5s'` (or a role-level setting) and retry |
| N19 | warn | `lock_timeout` set only with `SET LOCAL` | `SET LOCAL` lasts only inside one transaction; use plain `SET` or a role setting |
| N16 | error | a new enum value used in the transaction that adds it | two migrations |
| N17 | warn | explicit `BEGIN` / `COMMIT` inside the migration | let the tool manage the transaction |
| N18 | warn | `DROP INDEX` without `CONCURRENTLY` | `DROP INDEX CONCURRENTLY`, alone, no transaction |

Tables created earlier in the same file are exempt from the lock and size rules (they are empty and not yet visible to anyone). A table listed with `--small` turns size-driven findings (N01, N05 to N10, N13) into info; data-loss and compatibility rules (N11, N12) never downgrade.

## Staged SQL patterns (text only; never run on a shared database)

```sql
-- Add a NOT NULL column to a big table
ALTER TABLE events ADD COLUMN priority int;                    -- release 1 (expand), nullable
-- code writes priority; backfill in batches (below)
ALTER TABLE events ADD CONSTRAINT events_priority_nn CHECK (priority IS NOT NULL) NOT VALID;
ALTER TABLE events VALIDATE CONSTRAINT events_priority_nn;     -- separate migration
ALTER TABLE events ALTER COLUMN priority SET NOT NULL;         -- scan skipped
ALTER TABLE events DROP CONSTRAINT events_priority_nn;

-- Foreign key
ALTER TABLE events ADD CONSTRAINT events_owner_fk FOREIGN KEY (owner_id) REFERENCES owners (id) NOT VALID;
ALTER TABLE events VALIDATE CONSTRAINT events_owner_fk;        -- separate migration

-- Unique constraint
CREATE UNIQUE INDEX CONCURRENTLY events_slug_uq ON events (slug);   -- its own file, no transaction
ALTER TABLE events ADD CONSTRAINT events_slug_uq UNIQUE USING INDEX events_slug_uq;

-- Start of any migration that takes a blocking lock
SET lock_timeout = '5s';          -- plain SET works however the tool sends the statements
-- or once for the migration role: ALTER ROLE migrator SET lock_timeout = '5s';
```

`SET LOCAL lock_timeout` is a trap: sent as its own query outside a transaction it does nothing (PostgreSQL only prints a warning), and in a multi-statement string it lasts only until the string ends. It works inside an explicit BEGIN..COMMIT. Observed on PostgreSQL 16.15 (`examples/pg-facts/setlocal.mjs`). With plain `SET`, the setting stays on the connection, so reset it (`RESET lock_timeout`) if the tool reuses that connection for other work.

Batched backfill (run from a script or job, not inside the schema migration; each batch is its own short transaction):

```sql
UPDATE events SET priority = 0
WHERE id IN (SELECT id FROM events WHERE priority IS NULL ORDER BY id LIMIT 5000);
-- repeat until it updates 0 rows; pause between batches; stop if replication lag or lock waits rise
```

Whether a batch of 5,000 is right depends on row width and load: **assumed**; measure on a production-sized copy.
````

### references/node-tools.md

```markdown
# Node migration tools: what each one does with a migration

Facts were read from each tool's public documentation on 2026-10-02 through a page-reading tool that summarizes the page, so every item is **documented (summarized)** unless marked otherwise: confirm on the page before relying on it for a decision with consequences. Anything the pages did not say is marked **not documented** and must be tested on a throwaway local database. Nothing here was run against the tools themselves.

## Choosing facts to ask the project

Before reviewing, find out: which tool and version; whether the migration files are plain SQL; whether the tool wraps each migration in a transaction and how to turn that off for one file; whether migrations run as a release step or when each API instance starts; what stops two instances migrating at once; and which commands the team uses on shared databases.

## Summary

| Tool | Migration format | Transaction per migration | Run one file without a transaction | Concurrency guard | Down |
|---|---|---|---|---|---|
| Prisma ORM 7 (stable) | SQL files (`migration.sql`) | not documented in the pages read | not documented | not documented in the pages read | no `migrate down`; make one with `migrate diff` and run it with `db execute` |
| Prisma ORM 8 (release candidate) | TypeScript `migration.ts`, executed from `ops.json` | page says "one `db migrate` run on PostgreSQL is one transaction" (summarized) | page says raw SQL cannot run `CREATE INDEX CONCURRENTLY` or anything that must run outside a transaction (summarized) | not documented in the pages read | no rollback command documented |
| Drizzle Kit | SQL files from `generate`, applied by `migrate` | not documented | not documented | not documented | not documented |
| Knex | JavaScript or TypeScript (`up`, `down`); raw SQL via `knex.raw` | yes, by default | per file: export `config = { transaction: false }`; or globally `disableTransactions` | lock via `SELECT ... FOR UPDATE`; after a crash `knex migrate:unlock` | `rollback` undoes the latest batch |
| node-pg-migrate | JavaScript, TypeScript or SQL (`up`, `down`) | yes, by default | `pgm.noTransaction()` in that migration | advisory lock held for the database session | inferred from `up` unless `down` is given; `down = false` marks it impossible |

## Prisma

- **Version split.** Prisma ORM 7 is the stable line (bug and security fixes for 18 months after version 8 is generally available). Version 8 was a release candidate on 2026-09-30 with general availability expected in October 2026. A project's `package.json` says which one it uses. Check the release-status page before choosing.
- **Version 7 commands (documented):** `migrate dev` is a development command and must not be used in production; it reruns existing migrations, applies pending ones, generates new ones from schema changes and uses a shadow database. `migrate reset` is development only: it drops the database or schema and reapplies every migration. `migrate deploy` applies pending migrations, warns about modified ones, does not detect drift and does not use a shadow database. `--create-only` creates a migration without applying it, so the SQL can be edited. There is no `migrate down`; a down migration is produced with `migrate diff` and applied with `db execute`, and it reverts the schema only.
- **Version 8 (documented, release candidate):** commands were renamed (`migrate dev` becomes `db update` or `migration plan` followed by `db migrate`; `migrate deploy` becomes `db migrate`; `db push` becomes `db init` or `db update`; `migrate reset` has no equivalent). A migration is `migration.ts` (TypeScript steps), `ops.json` (what runs) and `migration.json` (history). `migration plan`, `migration new`, `migration show` (operations and DDL), `migration list` and `migration check` read only files and need no database connection.
- **For the checker:** version 7 `migration.sql` files are plain SQL and can be checked directly. For version 8, use `migration show` to get the DDL (it needs no database) and save its output to a `.sql` file before running the checker; whether its output is complete SQL is **not verified**.
- **Rules that apply either way:** never run `migrate dev`, `migrate reset`, `db push`, `db update` or `db init` against a shared database; read generated migrations before they are applied (generated drops and renames are the usual surprise, and a rename the tool sees as drop plus add loses data); put a concurrent index in a migration of its own and confirm how the tool runs it (**not documented for version 7**: test on a throwaway database).

## Drizzle Kit

- **Documented:** `generate` diffs the schema against the previous migrations, asks about renames, and writes SQL files; `migrate` applies the unapplied ones and records history; `push` applies the schema to the database directly with no migration file.
- **Not documented in the page read:** transactions, locking between instances, down migrations, and whether `push` is development only. Treat `push` as development-only and never use it on a shared database. A rename prompt answered wrongly becomes drop plus add: read every generated file.
- Generated SQL files can be checked directly.

## Knex

- **Documented:** each migration runs in a transaction by default; `disableTransactions` turns that off for all, and exporting `config = { transaction: false }` turns it off for one file. A lock prevents several processes running the same batch, using `SELECT ... FOR UPDATE`; after a crash the lock may need `knex migrate:unlock`. `rollback` undoes the latest batch (all batches with the `all` option).
- **For a concurrent index:** put it alone in a migration file that exports `config = { transaction: false }` and runs one `knex.raw('CREATE INDEX CONCURRENTLY ...')`. How a no-transaction file behaves when it sits in the same batch as transactional files is **not verified**: test it.
- **For the checker:** migrations are code, so the SQL is not in a file. Options: read the code and mark "not machine-checked", or, on a throwaway local database and after the user confirms, run the migrations with the server logging statements (`log_statement = 'all'`) and check the logged SQL. `knex migrate:rollback` and `knex migrate:latest` are development commands on a shared database: do not run them.

## node-pg-migrate

- **Documented:** migrations run in transactions by default; `pgm.noTransaction()` disables it for one migration and is required for statements that cannot run in a transaction. An advisory lock stops concurrent runs and is held for the database session, so a frozen script must be killed before another can run. If `down` is absent it tries to infer it by reversing `up`; `export const down = false` declares a migration irreversible.
- **For a concurrent index:** `pgm.noTransaction()` and one `pgm.createIndex(..., { concurrently: true })` or a raw statement, alone in the file (rule N02).
- **For the checker:** SQL migrations can be checked directly; JavaScript or TypeScript ones need the same treatment as Knex.

## Where migrations run

- **As a release step, once, before the new API tasks start.** A single job or task with credentials that can alter the schema, and an application role that cannot.
- **Not at application start on every instance.** Several instances race (the tool's lock helps but a slow migration blocks every instance's startup and a failed one restarts in a loop), and the application then needs schema-change rights.
- Whatever the team does, say which it is in the report and what happens when the migration fails halfway (Postgres undoes a transaction; a no-transaction migration may leave it half done).
```

### references/rollout-and-compat.md

```markdown
# Rolling out a schema change next to a running API

Three things run at the same time during a release, and each must keep working: the old API tasks, the new API tasks, and every client that has already shipped. The schema must be compatible with **all of them** until the last old one is gone.

## Expand, migrate, contract

| Phase | What ships | Rule |
|---|---|---|
| Expand | A migration that only adds: a nullable column, a new table, a new index, a `NOT VALID` constraint. | Old code must not notice. No renames, no drops, no new `NOT NULL` without a default. |
| Migrate | Code that writes both forms (or the new one) and a batched backfill of old rows; then code that reads the new form. | Both forms stay correct until the backfill is verified. If old instances can still write the old form during rollout, mirror it (write both, or run a final catch-up backfill). |
| Contract | A later release removes the old column, constraint or name. | Only after no running code, job, report or client touches it, after a retention period the team sets (suggest at least one full release cycle), and after a verified backup. |

A release that contains a drop and the code that stops using the object breaks the old tasks that are still running and any rollback. **Never combine them.**

## A rename, concretely

1. Add `title2`. 2. Code writes `title` and `title2`. 3. Backfill `title2` from `title` in batches. 4. Code reads `title2`. 5. Code stops writing `title`. 6. Later release drops `title`. A single `RENAME COLUMN` breaks the old API the moment it commits (observed: "column does not exist").

## What else sees the data

- **GraphQL schema.** A column that backs a field is part of the API. Mark the field deprecated first, keep resolving it from the new column, and remove it from the schema in a later release. Do not make a nullable field non-null, and do not remove an enum value, in one step.
- **Mobile app versions.** Installed apps can be months behind. Anything the API exposed to them stays supported until the team's supported-version window has passed; the database contract phase waits for the API contract phase. Ask what that window is; do not assume.
- **Cached values (Redis).** A value cached by the new code may be read by the old code (and the other way around) during a rolling deploy or a rollback. Keep the cached shape compatible for the overlap, or version the cache key.
- **Jobs, queues, reports, exports, analytics.** Anything that selects columns by name or inserts without listing them.
- **Rolling the code back.** After an expand migration the previous code must still run against the new schema; after a contract migration it cannot. Say which side of that line each release is on.

## Mixed changes

- A `NOT NULL` column: add nullable, ship code that writes it, backfill, validate a `CHECK`, then `SET NOT NULL`.
- A new unique rule: first make sure no duplicates exist and the code prevents new ones, then build the unique index concurrently.
- A type change: a new column and the staged route, not `ALTER COLUMN TYPE` (it rewrites the table and the old code may bind the old type).
- An enum or status change: add new values first; add values in a migration of their own; stop writing old values; remove them much later.

## Deploy order

Say in the report which comes first, the migration or the code. For expand migrations the migration goes first; for contract migrations the code goes first. Assumption to confirm: the API runs as several tasks behind a load balancer and a release replaces them gradually (a rolling deploy). A blue-green or single-task deploy changes the overlap but not the rules.
```

### references/report-template.md

````markdown
# Migration review report template

Fill every section. Write "none" rather than deleting one. The reviewer line stays blank.

```markdown
# Migration review: <change, in a few words>

Tool and version: <e.g. Knex 3.x, or "not found">   Engine: <PostgreSQL version, or "unknown">
Deploy order: <migration first / code first / unknown>   Run by: <release step / at app start / unknown>
Files reviewed: <paths>   Previous release read from: <git ref, or "not readable">
Reviewed by: ________   (a person fills this in)

## Verdict: <GO | HOLD | NO-GO>
<Two or three sentences: the deciding reason, in plain words.>

## Operations
| # | File:line | Statement (short) | Lock | Rewrite or scan | Breaks previous API? | Rule |
|---|---|---|---|---|---|---|

## Findings that need a change
### M1 <short name> (<rule code>, <error|warn>)
- Where: <file:line>
- Case: <a concrete sequence: "old API inserts into events without owner_id, so the insert fails">
- Evidence: <observed on a local server | documented | inferred | assumed>
- Fix: <what to do instead, as text>

## Staged plan (expand, migrate, contract)
| Release | Migration | Code | Waits for |
|---|---|---|---|

## Backfill plan
Batch size and key: ...  Re-runnable: ...  How progress is measured: ...  How to stop: ...  Runs where and as whom: ...

## Rollback or forward-fix
Going back after expand: <possible? what must be true>   After contract: <forward-fix only; backup verified?>

## Compatibility
GraphQL schema: ...  Mobile app versions: ...  Cached values: ...  Jobs and reports: ...

## Checks run
| Command | Result |
|---|---|
| lint-cli.ts <paths> | <errors/warnings; files skipped; statements not analyzed> |

## Open questions
- <table sizes, whether each migration was applied, the production configuration, the supported app-version window>

## Verified / Not verified / Decisions
Verified: ...   Not verified: ...   Decisions needed: ...
```
````

### references/review-checklist.md

```markdown
# Review checklist (for someone else's migration work)

Walk every section for each in-scope file. For each candidate finding, trace a concrete case; if it cannot be traced, mark it PLAUSIBLE and say what is missing.

## A. Compatibility with what is still running

1. A rename, drop, retype or new `NOT NULL` that the previous API version or an installed mobile app version still depends on.
2. A drop, truncate or incompatible rename in the release that also stops using the object.
3. A GraphQL field or enum value removed or made non-null in one step.
4. Cached (Redis), queued or exported data written in the old shape and read by the new code, or the reverse.
5. Code rollback impossible after the migration, with no note saying so.

## B. Locks and rewrites

6. Any checker error (N01, N04 to N06, N08, N09, N13) on a table not stated small, without a staged plan.
7. A blocking statement with no `lock_timeout`, or one set only with `SET LOCAL` where the tool may not run the file in one transaction, on a table with live traffic.
8. A data change in the same migration file as an `ALTER TABLE` on that table.
9. A foreign key, check or unique constraint added in its blocking form.
10. `SET NOT NULL` on a big table without the validated-check route.

## C. Concurrent index builds and transactions

11. A `CONCURRENTLY` statement sharing its file with others, or running inside the tool's transaction.
12. A tool setting that makes the previous item impossible, or a setting nobody checked.
13. `IF NOT EXISTS` on a concurrent build with no check for an invalid index afterwards.
14. An explicit `BEGIN` or `COMMIT` inside a migration.
15. A new enum value used in the transaction that adds it.

## D. Data, backfills and ordering

16. A whole-table `UPDATE` or `DELETE`, or an unbatched backfill, inside a schema migration.
17. A backfill that is not re-runnable, has no progress measure, or cannot be stopped.
18. A migration that depends on another that is not ordered before it, or that was edited after being applied.
19. Seed or reference data changed in a migration without a way to reverse it.
19a. A file mixing data changes and schema changes that cannot be safely re-run after a failure part way (a retry would repeat or skip a step).

## E. Tool and process

20. A dev-only command (`migrate dev`, `migrate reset`, `db push`, `drizzle-kit push`, rollback commands) used or documented for a shared database.
21. Migrations run at application start on every instance, or by a role that also serves requests.
22. A generated migration accepted without reading it (a rename generated as drop plus add).
23. A Prisma schema file that no longer mirrors the SQL the migration applies (drift), or a hand-edited migration with no matching schema change.
23. A `down` migration treated as a safety net for data.
24. Several statement kinds the checker could not read, never reviewed by hand.
25. A file skipped by the checker reported as clean.

## F. Honesty

26. A GO with table sizes, applied status or engine version unknown.
27. A claim that something was verified, rehearsed or "safe" without a run that shows it.
28. A secret, connection string or customer data in a migration, a seed or a log.

## G. Tests

29. A new rule or a changed checker without a failing test first, and without one deliberate break to see it fail.
30. Tests that need a real database without saying which one and how to throw it away.
```

## Examples

The checker and its tests are dependency-free TypeScript that Node runs directly. `pg-facts/` holds the scripts that observed PostgreSQL 16.15 behavior and the output they printed, so a rule's claim can be re-checked on a newer version.

### examples/sql-tokens.ts

```ts
// Splits a migration file into statements and tokens. Handles comments, quoted strings, quoted names, E'' strings and dollar quoting,
// so a ';' inside any of those never ends a statement. It is not a SQL parser: it only gives the rules enough structure to look at.

export type Tok = { kind: 'word' | 'qident' | 'str' | 'num' | 'punct'; v: string; line: number };
export type Statement = { text: string; line: number; toks: Tok[] };

const isWordStart = (c: string) => /[A-Za-z_\u0080-￿]/.test(c);
const isWordChar = (c: string) => /[A-Za-z0-9_$\u0080-￿]/.test(c);

/** Tokenize the whole file once, then cut it into statements at top-level semicolons. */
export function splitStatements(sql: string): Statement[] {
  const out: Statement[] = [];
  let toks: Tok[] = [];
  let startLine = 1;
  let textStart = 0;
  let line = 1;
  let i = 0;
  const n = sql.length;
  const flush = (end: number) => {
    if (toks.length > 0) out.push({ text: sql.slice(textStart, end).trim(), line: startLine, toks });
    toks = [];
  };
  const push = (kind: Tok['kind'], v: string) => {
    if (toks.length === 0) { startLine = line; textStart = i; }
    toks.push({ kind, v, line });
  };
  while (i < n) {
    const c = sql[i]!;
    if (c === '\n') { line++; i++; continue; }
    if (/\s/.test(c)) { i++; continue; }
    if (c === '-' && sql[i + 1] === '-') { while (i < n && sql[i] !== '\n') i++; continue; }
    if (c === '/' && sql[i + 1] === '*') {
      let depth = 1; i += 2;
      while (i < n && depth > 0) {
        if (sql[i] === '/' && sql[i + 1] === '*') { depth++; i += 2; }
        else if (sql[i] === '*' && sql[i + 1] === '/') { depth--; i += 2; }
        else { if (sql[i] === '\n') line++; i++; }
      }
      continue;
    }
    if (c === ';') { const end = i; i++; flush(end); continue; }
    const tokStart = i;
    if (c === "'" || ((c === 'E' || c === 'e') && sql[i + 1] === "'")) {
      const escapes = c !== "'";
      if (escapes) i++;
      i++;
      for (;;) {
        if (i >= n) break;
        if (escapes && sql[i] === '\\') { i += 2; continue; }
        if (sql[i] === "'") { if (sql[i + 1] === "'") { i += 2; continue; } i++; break; }
        if (sql[i] === '\n') line++;
        i++;
      }
      const startI = i; i = tokStart; push('str', sql.slice(tokStart, startI)); i = startI;
      continue;
    }
    if (c === '"') {
      i++;
      let name = '';
      while (i < n) {
        if (sql[i] === '"') { if (sql[i + 1] === '"') { name += '"'; i += 2; continue; } i++; break; }
        name += sql[i]; i++;
      }
      const end = i; i = tokStart; push('qident', name); i = end;
      continue;
    }
    if (c === '$') {
      const m = /^\$([A-Za-z_\u0080-￿][A-Za-z0-9_\u0080-￿]*)?\$/.exec(sql.slice(i, i + 80));
      if (m) {
        const tag = m[0];
        const close = sql.indexOf(tag, i + tag.length);
        const end = close === -1 ? n : close + tag.length;
        const body = sql.slice(i, end);
        const startLineOfTok = line;
        for (const ch of body) if (ch === '\n') line++;
        const sl = line; line = startLineOfTok; const si = i; i = tokStart; push('str', body); i = end; line = sl; void si;
        continue;
      }
      // $1 style parameters and stray dollars
      let j = i + 1; while (j < n && /[0-9]/.test(sql[j]!)) j++;
      const end = j; i = tokStart; push('punct', sql.slice(tokStart, end)); i = end;
      continue;
    }
    if (/[0-9]/.test(c) || (c === '.' && /[0-9]/.test(sql[i + 1] ?? ''))) {
      let j = i; while (j < n && /[0-9._eE]/.test(sql[j]!)) j++;
      const end = j; push('num', sql.slice(tokStart, end)); i = end; continue;
    }
    if (isWordStart(c)) {
      let j = i; while (j < n && isWordChar(sql[j]!)) j++;
      const end = j; push('word', sql.slice(tokStart, end).toLowerCase()); i = end; continue;
    }
    // punctuation, with the multi-character forms the rules care about
    const two = sql.slice(i, i + 2);
    const p = two === '::' ? two : c;
    push('punct', p); i += p.length;
  }
  flush(n);
  return out;
}

/** True when the token at `i` is the word `w`. */
export const isW = (toks: Tok[], i: number, w: string): boolean => toks[i]?.kind === 'word' && toks[i]!.v === w;
export const isP = (toks: Tok[], i: number, p: string): boolean => toks[i]?.kind === 'punct' && toks[i]!.v === p;

/** Reads `name`, `schema.name` (quoted or not) starting at `i`. Names are lowercased unless quoted. */
export function readName(toks: Tok[], i: number): { name: string; next: number } | undefined {
  const first = toks[i];
  if (!first || (first.kind !== 'word' && first.kind !== 'qident')) return undefined;
  const parts = [first.kind === 'word' ? first.v : first.v];
  let j = i + 1;
  while (isP(toks, j, '.') && (toks[j + 1]?.kind === 'word' || toks[j + 1]?.kind === 'qident')) { parts.push(toks[j + 1]!.v); j += 2; }
  return { name: parts.join('.'), next: j };
}

/** Splits tokens at commas that are not inside parentheses. */
export function splitTopLevel(toks: Tok[], sep = ','): Tok[][] {
  const parts: Tok[][] = [];
  let depth = 0;
  let cur: Tok[] = [];
  for (const t of toks) {
    if (t.kind === 'punct' && t.v === '(') depth++;
    if (t.kind === 'punct' && t.v === ')') depth--;
    if (depth === 0 && t.kind === 'punct' && t.v === sep) { parts.push(cur); cur = []; continue; }
    cur.push(t);
  }
  if (cur.length > 0) parts.push(cur);
  return parts;
}

/** Finds the first index at depth 0 where `pred` is true. */
export function findTop(toks: Tok[], pred: (t: Tok, i: number) => boolean, from = 0): number {
  let depth = 0;
  for (let i = from; i < toks.length; i++) {
    const t = toks[i]!;
    if (t.kind === 'punct' && t.v === '(') depth++;
    else if (t.kind === 'punct' && t.v === ')') depth--;
    else if (depth === 0 && pred(t, i)) return i;
  }
  return -1;
}
```

### examples/migration-lint.ts

```ts
// A static checker for PostgreSQL schema migrations written as SQL. It reads one migration file's text and reports the operations
// that block writes or reads, rewrite a table, break the version of the application still running, or lose data.
// It does NOT know table sizes, the old type of a column, which migrations are already applied, or how the migration tool runs the
// file; every finding says what to check. A clean result means "none of these patterns", never "safe to deploy".
import { findTop, isP, isW, readName, splitStatements, splitTopLevel, type Statement, type Tok } from './sql-tokens.ts';

export type Severity = 'error' | 'warn' | 'info';
export type Finding = { code: string; severity: Severity; line: number; table?: string; message: string; fix: string };
export type LintOptions = {
  /** Tables the team has said are small. Size-driven findings on them are reported as info. */
  smallTables?: readonly string[];
};
export type LintResult = { findings: Finding[]; statements: number; unrecognized: { line: number; text: string }[] };

/** One line per rule: what it means and why. The documentation and the live-database test are written from this table. */
export const RULES: Record<string, { title: string; severity: Severity; sizeDriven: boolean }> = {
  N01: { title: 'CREATE INDEX without CONCURRENTLY on an existing table blocks writes while it builds', severity: 'error', sizeDriven: true },
  N02: { title: 'CONCURRENTLY statements must be alone in their file and outside a transaction', severity: 'error', sizeDriven: false },
  N03: { title: 'CREATE INDEX CONCURRENTLY IF NOT EXISTS silently skips an invalid index left by a failed build', severity: 'info', sizeDriven: false },
  N04: { title: 'ADD COLUMN ... NOT NULL without a default fails when the table has rows', severity: 'error', sizeDriven: false },
  N05: { title: 'ADD COLUMN with a volatile default, generated, identity or serial column rewrites the table', severity: 'error', sizeDriven: true },
  N06: { title: 'ALTER COLUMN TYPE usually rewrites the table and rebuilds its indexes', severity: 'error', sizeDriven: true },
  N07: { title: 'SET NOT NULL scans the whole table under ACCESS EXCLUSIVE unless a validated CHECK already proves it', severity: 'warn', sizeDriven: true },
  N08: { title: 'ADD CHECK without NOT VALID scans the table under ACCESS EXCLUSIVE', severity: 'error', sizeDriven: true },
  N09: { title: 'ADD FOREIGN KEY without NOT VALID scans the table and blocks writes on both tables', severity: 'error', sizeDriven: true },
  N10: { title: 'ADD UNIQUE or PRIMARY KEY without USING INDEX builds an index under ACCESS EXCLUSIVE', severity: 'warn', sizeDriven: true },
  N11: { title: 'Destructive change: drops or deletes data that cannot be restored by a migration', severity: 'error', sizeDriven: false },
  N12: { title: 'Renaming a column or table breaks the version of the application that is still running', severity: 'error', sizeDriven: false },
  N13: { title: 'Data change inside a schema migration (one transaction, no batching)', severity: 'warn', sizeDriven: true },
  N14: { title: 'Data change after a lock-taking ALTER on the same table keeps the table locked for the whole change', severity: 'warn', sizeDriven: false },
  N15: { title: 'Lock-taking statements without lock_timeout can queue every other query behind them', severity: 'warn', sizeDriven: false },
  N16: { title: 'A new enum value cannot be used in the transaction that adds it', severity: 'error', sizeDriven: false },
  N17: { title: 'Explicit BEGIN or COMMIT inside a migration fights the tool that wraps it', severity: 'warn', sizeDriven: false },
  N18: { title: 'DROP INDEX without CONCURRENTLY takes ACCESS EXCLUSIVE on the table', severity: 'warn', sizeDriven: false },
  N19: { title: 'SET LOCAL lock_timeout does nothing when the statements do not run in one transaction', severity: 'warn', sizeDriven: false },
};

const VOLATILE_FUNCS = new Set([
  'random', 'gen_random_uuid', 'uuid_generate_v1', 'uuid_generate_v1mc', 'uuid_generate_v4', 'clock_timestamp', 'timeofday', 'nextval', 'setseed',
  'txid_current', 'gen_random_bytes', 'pg_current_wal_lsn', 'uuidv4', 'uuidv7',
]);
const STABLE_FUNCS = new Set([
  'now', 'transaction_timestamp', 'statement_timestamp', 'date_trunc', 'lower', 'upper', 'jsonb_build_object', 'jsonb_build_array', 'to_jsonb', 'make_interval',
]);
const COL_CONSTRAINT_WORDS = new Set(['not', 'null', 'default', 'references', 'check', 'unique', 'primary', 'constraint', 'generated', 'collate']);

type Ctx = {
  opts: LintOptions;
  findings: Finding[];
  unrecognized: { line: number; text: string }[];
  created: Set<string>;
  small: Set<string>;
  lockTaking: { line: number; table: string } | undefined;
  lockedTables: Map<string, number>;
  /** How lock_timeout is set in this file: not at all, with SET LOCAL (only lasts inside one transaction), or for the session. */
  lockTimeout: 'none' | 'local' | 'session';
  addedEnumValues: Map<string, number>;
  /** "table.column" pairs that a validated CHECK (column IS NOT NULL) already proves, so SET NOT NULL skips its scan. */
  proven: Set<string>;
  /** NOT VALID check constraints of the form (column IS NOT NULL), by constraint name, waiting for VALIDATE CONSTRAINT. */
  pendingChecks: Map<string, string>;
};

const short = (s: string) => (s.length > 90 ? s.slice(0, 87) + '...' : s);

function add(ctx: Ctx, code: string, line: number, table: string | undefined, message: string, fix: string, severity?: Severity): void {
  const rule = RULES[code]!;
  let sev: Severity = severity ?? rule.severity;
  let msg = message;
  if (rule.sizeDriven && table && ctx.small.has(table) && sev !== 'info') { sev = 'info'; msg += ' (table listed as small; reported as info)'; }
  ctx.findings.push({ code, severity: sev, line, ...(table ? { table } : {}), message: msg, fix });
}

/** Records that a statement took a lock that other sessions' reads or writes can queue behind. */
function noteLock(ctx: Ctx, table: string, line: number): void {
  if (!ctx.lockTaking) ctx.lockTaking = { line, table };
  if (!ctx.lockedTables.has(table)) ctx.lockedTables.set(table, line);
}

function defaultKind(toks: Tok[]): 'safe' | 'volatile' | 'unknown' {
  let result: 'safe' | 'unknown' = 'safe';
  const typeNames = new Set(['array', 'row', 'varchar', 'char', 'numeric', 'decimal', 'timestamp', 'timestamptz', 'time', 'interval', 'bit', 'character']);
  for (let i = 0; i < toks.length; i++) {
    const t = toks[i]!;
    if (t.kind === 'word' && isP(toks, i + 1, '(')) {
      if (VOLATILE_FUNCS.has(t.v)) return 'volatile';
      if (STABLE_FUNCS.has(t.v)) continue;
      if (typeNames.has(t.v)) continue;
      result = 'unknown';
    }
  }
  return result;
}

function parseColumnDef(a: Tok[], i: number): { name: string; typeToks: Tok[]; rest: Tok[] } | undefined {
  const nm = readName(a, i);
  if (!nm) return undefined;
  let j = nm.next;
  const typeStart = j;
  while (j < a.length) {
    const t = a[j]!;
    if (t.kind === 'word' && COL_CONSTRAINT_WORDS.has(t.v)) break;
    j++;
  }
  return { name: nm.name, typeToks: a.slice(typeStart, j), rest: a.slice(j) };
}

const has = (toks: Tok[], w: string): boolean => findTop(toks, (t) => t.kind === 'word' && t.v === w) >= 0;

function lintAction(ctx: Ctx, table: string, a: Tok[], line: number, stmt: Statement): void {
  if (a.length === 0) return;
  const existing = !ctx.created.has(table);
  const w0 = a[0]!.kind === 'word' ? a[0]!.v : '';
  if (w0 === 'add') {
    let i = 1;
    if (isW(a, i, 'column')) i++;
    if (isW(a, i, 'if') && isW(a, i + 1, 'not') && isW(a, i + 2, 'exists')) i += 3;
    const w = a[i]?.kind === 'word' ? a[i]!.v : '';
    if (w === 'constraint' || w === 'check' || w === 'foreign' || w === 'unique' || w === 'primary' || w === 'exclude') { lintTableConstraint(ctx, table, a.slice(i), line, existing); return; }
    if (w === 'like') { ctx.unrecognized.push({ line, text: short(stmt.text) }); return; }
    const col = parseColumnDef(a, i);
    if (!col) { ctx.unrecognized.push({ line, text: short(stmt.text) }); return; }
    if (!existing) return;
    noteLock(ctx, table, line);
    const rest = col.rest;
    const hasNotNull = findTop(rest, (t, k) => t.kind === 'word' && t.v === 'not' && isW(rest, k + 1, 'null')) >= 0;
    const defIdx = findTop(rest, (t) => t.kind === 'word' && t.v === 'default');
    const generated = has(rest, 'generated');
    const typeWord = col.typeToks[0]?.kind === 'word' ? col.typeToks[0]!.v : '';
    const serial = typeWord === 'serial' || typeWord === 'bigserial' || typeWord === 'smallserial';
    const identity = generated && has(rest, 'identity');
    const stored = generated && has(rest, 'stored');
    if (serial || identity || stored) {
      add(ctx, 'N05', line, table, `ADD COLUMN "${col.name}" is ${serial ? 'a serial column' : identity ? 'an identity column' : 'a stored generated column'}; PostgreSQL rewrites the whole table and its indexes under ACCESS EXCLUSIVE.`,
        'Add the column nullable with no default, backfill in batches, then add the default or constraint separately.');
    } else if (defIdx >= 0) {
      let end = rest.length;
      for (let k = defIdx + 1; k < rest.length; k++) { const t = rest[k]!; if (t.kind === 'word' && COL_CONSTRAINT_WORDS.has(t.v)) { end = k; break; } }
      const kind = defaultKind(rest.slice(defIdx + 1, end));
      if (kind === 'volatile') add(ctx, 'N05', line, table, `ADD COLUMN "${col.name}" has a volatile default; PostgreSQL rewrites the whole table and its indexes under ACCESS EXCLUSIVE.`,
        'Add the column nullable with no default, set the default for new rows, backfill old rows in batches, then enforce NOT NULL through a validated CHECK.');
      else if (kind === 'unknown') add(ctx, 'N05', line, table, `ADD COLUMN "${col.name}" has a default that calls a function whose volatility the checker does not know; a volatile one rewrites the table.`,
        'Check the function is declared STABLE or IMMUTABLE, or use the nullable-column-then-backfill route.', 'warn');
    } else if (hasNotNull) {
      add(ctx, 'N04', line, table, `ADD COLUMN "${col.name}" is NOT NULL with no default; it fails if the table has any rows, and the previous application version cannot insert without it.`,
        'Add it nullable (or with a constant default), backfill, then enforce NOT NULL after the application writes it.');
    }
    if (has(rest, 'references')) add(ctx, 'N09', line, table, `ADD COLUMN "${col.name}" with an inline REFERENCES adds a foreign key that cannot be NOT VALID; it takes SHARE ROW EXCLUSIVE on both tables.`,
      'Add the column, then ADD CONSTRAINT ... FOREIGN KEY ... NOT VALID, then VALIDATE CONSTRAINT in a later migration.');
    if (has(rest, 'unique') || has(rest, 'primary')) add(ctx, 'N10', line, table, `ADD COLUMN "${col.name}" with an inline UNIQUE or PRIMARY KEY builds an index under ACCESS EXCLUSIVE.`,
      'Create the unique index CONCURRENTLY first, then ADD CONSTRAINT ... USING INDEX.');
    return;
  }
  if (w0 === 'drop') {
    let i = 1;
    if (isW(a, i, 'constraint')) { if (existing) noteLock(ctx, table, line); return; }
    if (isW(a, i, 'column')) i++;
    if (isW(a, i, 'if') && isW(a, i + 1, 'exists')) i += 2;
    const nm = readName(a, i);
    if (!existing) return;
    noteLock(ctx, table, line);
    add(ctx, 'N11', line, table, `DROP COLUMN "${nm?.name ?? '?'}" removes data permanently, and the previous application version may still read or write it.`,
      'Ship the drop in a later release, after no running code or client touches the column and a verified backup exists.');
    return;
  }
  if (w0 === 'alter') {
    let i = 1;
    if (isW(a, i, 'column')) i++;
    const nm = readName(a, i);
    if (!nm) { ctx.unrecognized.push({ line, text: short(stmt.text) }); return; }
    i = nm.next;
    const isType = isW(a, i, 'type') || (isW(a, i, 'set') && isW(a, i + 1, 'data') && isW(a, i + 2, 'type'));
    if (isType) {
      if (!existing) return;
      noteLock(ctx, table, line);
      let k = i; while (k < a.length && !isW(a, k, 'type')) k++;
      const typeToks: Tok[] = [];
      for (let m = k + 1; m < a.length; m++) { if (isW(a, m, 'using') || isW(a, m, 'collate')) break; typeToks.push(a[m]!); }
      const tw = typeToks[0]?.kind === 'word' ? typeToks[0]!.v : '';
      const hasUsing = has(a, 'using');
      const maybeCheap = !hasUsing && (tw === 'text' || tw === 'varchar' || (tw === 'character' && typeToks[1]?.v === 'varying'));
      const typeText = typeToks.map((t) => t.v).join(' ') || '...';
      if (maybeCheap) add(ctx, 'N06', line, table, `ALTER COLUMN "${nm.name}" TYPE ${typeText}: free only when it widens a varchar or goes from varchar to text; narrowing, or going from text to varchar(n), rewrites the table.`,
        'Check the old type. If it is anything else, add a new column, backfill, switch the code, and drop the old one in a later release.', 'warn');
      else add(ctx, 'N06', line, table, `ALTER COLUMN "${nm.name}" TYPE ${typeText} rewrites the whole table and rebuilds its indexes under ACCESS EXCLUSIVE.`,
        'Add a new column of the new type, backfill in batches, switch the code, and drop the old column in a later release.');
      return;
    }
    if (isW(a, i, 'set') && isW(a, i + 1, 'not') && isW(a, i + 2, 'null')) {
      if (!existing) return;
      noteLock(ctx, table, line);
      if (!ctx.proven.has(`${table}.${nm.name}`)) add(ctx, 'N07', line, table, `SET NOT NULL on "${nm.name}" scans the whole table under ACCESS EXCLUSIVE unless a validated CHECK (${nm.name} IS NOT NULL) already exists.`,
        `ADD CONSTRAINT ... CHECK (${nm.name} IS NOT NULL) NOT VALID, VALIDATE CONSTRAINT in a separate step, then SET NOT NULL (the scan is skipped), then drop the CHECK.`);
      return;
    }
    if ((isW(a, i, 'set') && isW(a, i + 1, 'default')) || (isW(a, i, 'drop') && (isW(a, i + 1, 'default') || isW(a, i + 1, 'not')))) { if (existing) noteLock(ctx, table, line); return; }
    ctx.unrecognized.push({ line, text: short(stmt.text) });
    return;
  }
  if (w0 === 'rename') {
    if (isW(a, 1, 'constraint')) return;
    if (!existing) return;
    noteLock(ctx, table, line);
    const what = isW(a, 1, 'to') ? 'table' : 'column';
    add(ctx, 'N12', line, table, `Renaming a ${what} on "${table}" breaks the application version that is still running (it keeps using the old name), and clients of the API.`,
      'Add the new name, copy data and write both during the overlap, switch reads, and drop the old name in a later release (expand, migrate, contract).');
    return;
  }
  if (w0 === 'validate') {
    const nm = readName(a, 2);
    const col = nm ? ctx.pendingChecks.get(`${table}:${nm.name}`) : undefined;
    if (col) ctx.proven.add(`${table}.${col}`);
    return;
  }
  if (w0 === 'owner' || w0 === 'enable' || w0 === 'disable' || w0 === 'set' || w0 === 'reset') return;
  ctx.unrecognized.push({ line, text: short(stmt.text) });
}

function lintTableConstraint(ctx: Ctx, table: string, a: Tok[], line: number, existing: boolean): void {
  let i = 0;
  let cname = '';
  if (isW(a, i, 'constraint')) { cname = a[i + 1]?.v ?? ''; i += 2; }
  const kind = a[i]?.kind === 'word' ? a[i]!.v : '';
  const notValid = a.some((t, k) => t.kind === 'word' && t.v === 'not' && isW(a, k + 1, 'valid'));
  const usingIndex = a.some((t, k) => t.kind === 'word' && t.v === 'using' && isW(a, k + 1, 'index'));
  if (!existing) return;
  noteLock(ctx, table, line);
  if (kind === 'check') {
    // ( column IS NOT NULL ) proves NOT NULL once validated
    const m = a.slice(i + 1);
    const nn = isP(m, 0, '(') && (m[1]?.kind === 'word' || m[1]?.kind === 'qident') && isW(m, 2, 'is') && isW(m, 3, 'not') && isW(m, 4, 'null') && isP(m, 5, ')');
    if (nn) { const col = m[1]!.v; if (!notValid) ctx.proven.add(`${table}.${col}`); else if (cname) ctx.pendingChecks.set(`${table}:${cname}`, col); }
    if (!notValid) add(ctx, 'N08', line, table, `ADD CHECK on "${table}" without NOT VALID scans the whole table while holding ACCESS EXCLUSIVE (reads and writes are blocked).`,
      'ADD CONSTRAINT ... CHECK (...) NOT VALID, then VALIDATE CONSTRAINT in a separate migration (it needs only SHARE UPDATE EXCLUSIVE).');
  } else if (kind === 'foreign') {
    if (!notValid) add(ctx, 'N09', line, table, `ADD FOREIGN KEY on "${table}" without NOT VALID scans the table and takes SHARE ROW EXCLUSIVE on it and on the referenced table, blocking writes to both.`,
      'ADD CONSTRAINT ... FOREIGN KEY ... NOT VALID, then VALIDATE CONSTRAINT in a separate migration.');
  } else if (kind === 'unique' || kind === 'primary' || kind === 'exclude') {
    if (!usingIndex) add(ctx, 'N10', line, table, `ADD ${kind.toUpperCase()} on "${table}" builds its index while holding ACCESS EXCLUSIVE.`,
      'CREATE UNIQUE INDEX CONCURRENTLY in its own migration first, then ADD CONSTRAINT ... USING INDEX.');
  }
}

function afterKeywords(toks: Tok[], i: number, ...words: string[]): number {
  let j = i;
  for (const w of words) { if (isW(toks, j, w)) j++; else return i; }
  return j;
}

function lintStatement(ctx: Ctx, st: Statement, index: number, all: Statement[]): void {
  const toks = st.toks;
  const w0 = toks[0]?.kind === 'word' ? toks[0]!.v : '';
  const line = st.line;
  // enum values added earlier in the file must not be used by later statements
  for (const [value, addedAt] of ctx.addedEnumValues) {
    if (index > addedAt && toks.some((t) => t.kind === 'str' && t.v.replace(/^[eE]?'|'$/g, '') === value)) {
      add(ctx, 'N16', line, undefined, `The enum value '${value}' was added earlier in this file and is used here; PostgreSQL refuses to use a new enum value in the transaction that added it ("unsafe use of new value").`,
        'Add the value in its own migration and use it in a later one.');
    }
  }
  if (w0 === 'alter' && isW(toks, 1, 'table')) {
    let i = 2;
    if (isW(toks, i, 'if') && isW(toks, i + 1, 'exists')) i += 2;
    if (isW(toks, i, 'only')) i++;
    const nm = readName(toks, i);
    if (!nm) { ctx.unrecognized.push({ line, text: short(st.text) }); return; }
    i = nm.next;
    if (isP(toks, i, '*')) i++;
    for (const action of splitTopLevel(toks.slice(i))) lintAction(ctx, nm.name, action, line, st);
    return;
  }
  if (w0 === 'alter' && isW(toks, 1, 'type')) {
    const addIdx = toks.findIndex((t, k) => t.kind === 'word' && t.v === 'add' && isW(toks, k + 1, 'value'));
    if (addIdx >= 0) {
      let k = addIdx + 2;
      if (isW(toks, k, 'if') && isW(toks, k + 1, 'not') && isW(toks, k + 2, 'exists')) k += 3;
      const v = toks[k];
      if (v?.kind === 'str') ctx.addedEnumValues.set(v.v.replace(/^[eE]?'|'$/g, ''), index);
    }
    return;
  }
  if (w0 === 'create') {
    let i = 1;
    if (isW(toks, i, 'unique')) i++;
    if (isW(toks, i, 'index')) {
      i++;
      const concurrently = isW(toks, i, 'concurrently');
      if (concurrently) i++;
      const ifNotExists = isW(toks, i, 'if') && isW(toks, i + 1, 'not') && isW(toks, i + 2, 'exists');
      if (ifNotExists) i += 3;
      const onIdx = toks.findIndex((t, k) => k >= i && t.kind === 'word' && t.v === 'on');
      let k = onIdx + 1; if (isW(toks, k, 'only')) k++;
      const nm = onIdx >= 0 ? readName(toks, k) : undefined;
      const table = nm?.name;
      if (concurrently) {
        if (ifNotExists) add(ctx, 'N03', line, table, 'CREATE INDEX CONCURRENTLY IF NOT EXISTS skips silently when an invalid index of that name is left over from a failed build, so the query plan never gets the index.',
          'After a failed build, drop the invalid index (DROP INDEX CONCURRENTLY) and run it again; check pg_index.indisvalid.');
        return;
      }
      if (table && !ctx.created.has(table)) {
        noteLock(ctx, table, line);
        add(ctx, 'N01', line, table, `CREATE INDEX on "${table}" without CONCURRENTLY blocks inserts, updates and deletes (not reads) until it finishes.`,
          'Use CREATE INDEX CONCURRENTLY, alone in its own migration file, with the tool set to run that file outside a transaction.');
      }
      return;
    }
    if (isW(toks, i, 'temp') || isW(toks, i, 'temporary') || isW(toks, i, 'unlogged')) i++;
    if (isW(toks, i, 'table')) {
      i++;
      if (isW(toks, i, 'if') && isW(toks, i + 1, 'not') && isW(toks, i + 2, 'exists')) i += 3;
      const nm = readName(toks, i);
      if (nm) ctx.created.add(nm.name);
    }
    return;
  }
  if (w0 === 'drop') {
    let i = 1;
    const kind = toks[i]?.kind === 'word' ? toks[i]!.v : '';
    if (kind === 'index') {
      i++;
      const concurrently = isW(toks, i, 'concurrently');
      if (!concurrently) {
        add(ctx, 'N18', line, undefined, 'DROP INDEX without CONCURRENTLY takes ACCESS EXCLUSIVE on the table; queries wait, and queued queries wait behind it.',
          'Use DROP INDEX CONCURRENTLY, alone in its own migration, outside a transaction. Make sure no query depends on the index.');
        if (!ctx.lockTaking) ctx.lockTaking = { line, table: '(index)' };
      }
      return;
    }
    if (kind === 'table' || kind === 'schema' || kind === 'type' || kind === 'database' || kind === 'materialized' || kind === 'view' || kind === 'column') {
      let k = i + 1;
      if (kind === 'materialized') k++;
      if (isW(toks, k, 'if') && isW(toks, k + 1, 'exists')) k += 2;
      const nm = readName(toks, k);
      if (kind === 'table' && nm && ctx.created.has(nm.name)) return;
      const cascade = toks.some((t) => t.kind === 'word' && t.v === 'cascade');
      add(ctx, 'N11', line, nm?.name, `DROP ${kind.toUpperCase()}${nm ? ' ' + nm.name : ''}${cascade ? ' CASCADE' : ''} removes data or objects permanently${cascade ? ' and everything that depends on them' : ''}; the previous application version may still use it.`,
        'Ship drops in a later release, after nothing running uses the object and a verified backup exists.');
      if (kind === 'table' && nm) noteLock(ctx, nm.name, line);
    }
    return;
  }
  if (w0 === 'truncate') {
    let i = 1; if (isW(toks, i, 'table')) i++; if (isW(toks, i, 'only')) i++;
    const nm = readName(toks, i);
    add(ctx, 'N11', line, nm?.name, `TRUNCATE ${nm?.name ?? ''} removes every row and takes ACCESS EXCLUSIVE.`, 'Do not truncate in a migration that ships with code; do it deliberately, with a backup, in a reviewed one-off.');
    if (nm) noteLock(ctx, nm.name, line);
    return;
  }
  if (w0 === 'delete' || w0 === 'update') {
    let i = 1;
    let table: string | undefined;
    if (w0 === 'delete') { if (isW(toks, i, 'from')) i++; } else if (isW(toks, i, 'only')) i++;
    table = readName(toks, i)?.name;
    const hasWhere = findTop(toks, (t) => t.kind === 'word' && t.v === 'where') >= 0;
    if (table && ctx.created.has(table)) return;
    if (table && ctx.lockedTables.has(table)) add(ctx, 'N14', line, table, `${w0.toUpperCase()} on "${table}" runs after a lock-taking ALTER on it (line ${ctx.lockedTables.get(table)}); the lock is held until the whole migration ends, so the table stays locked for the entire data change.`,
      'Split the data change into its own step, outside the migration that alters the table, and run it in batches.');
    if (w0 === 'delete' && !hasWhere) add(ctx, 'N11', line, table, `DELETE FROM ${table ?? ''} with no WHERE removes every row.`, 'Do not delete all rows in a migration; use a reviewed one-off with a backup.');
    else if (!hasWhere) add(ctx, 'N13', line, table, `UPDATE of every row of "${table ?? '?'}" in one transaction: it rewrites each row (the table grows to about twice its size until vacuumed) and holds row locks on all of them.`,
      'Backfill in batches by primary-key range, outside the schema migration, keep each batch short, and make it safe to re-run.', 'error');
    else add(ctx, 'N13', line, table, `${w0.toUpperCase()} on "${table ?? '?'}" inside a schema migration runs as part of one transaction with no batching; harmless on a small table, a long lock and bloat on a large one.`,
      'If the table is large or its size is unknown, backfill in batches outside the migration.');
    return;
  }
  if (w0 === 'insert') {
    const sel = findTop(toks, (t) => t.kind === 'word' && t.v === 'select');
    let i = 1; if (isW(toks, i, 'into')) i++;
    const table = readName(toks, i)?.name;
    if (sel >= 0) add(ctx, 'N13', line, table, 'INSERT ... SELECT inside a schema migration copies data in one transaction with no batching.', 'If the source table is large or its size is unknown, copy in batches outside the migration.');
    return;
  }
  if (w0 === 'begin' || w0 === 'commit' || w0 === 'end' || w0 === 'rollback' || (w0 === 'start' && isW(toks, 1, 'transaction'))) {
    add(ctx, 'N17', line, undefined, `Explicit ${w0.toUpperCase()} inside a migration: most tools already wrap the file in a transaction, so a COMMIT here ends it early (later statements are no longer atomic) and a BEGIN logs "already in a transaction".`,
      'Remove it and let the tool manage the transaction; to run outside one, use the tool\'s no-transaction setting for this file.');
    return;
  }
  if (w0 === 'reindex' || w0 === 'refresh' || w0 === 'vacuum' || w0 === 'cluster') return;
  if (w0 === 'set' || w0 === 'select' || w0 === 'comment' || w0 === 'grant' || w0 === 'revoke' || w0 === 'create' || w0 === 'insert') return;
  if (w0 === 'alter' || w0 === 'lock') { if (w0 === 'lock') ctx.unrecognized.push({ line, text: short(st.text) }); return; }
  void all;
  ctx.unrecognized.push({ line, text: short(st.text) });
}

const CONCURRENT_OPS = (toks: Tok[]): boolean => {
  const w0 = toks[0]?.v;
  if (w0 === 'create') { let i = 1; if (isW(toks, i, 'unique')) i++; return isW(toks, i, 'index') && isW(toks, i + 1, 'concurrently'); }
  if (w0 === 'drop') return isW(toks, 1, 'index') && isW(toks, 2, 'concurrently');
  if (w0 === 'reindex') return toks.some((t) => t.kind === 'word' && t.v === 'concurrently');
  if (w0 === 'refresh') return toks.some((t) => t.kind === 'word' && t.v === 'concurrently');
  return false;
};

export function lintSql(sql: string, opts: LintOptions = {}): LintResult {
  const stmts = splitStatements(sql);
  const ctx: Ctx = {
    opts, findings: [], unrecognized: [], created: new Set(), small: new Set((opts.smallTables ?? []).map((t) => t.toLowerCase())),
    lockTaking: undefined, lockedTables: new Map(), lockTimeout: 'none', addedEnumValues: new Map(), proven: new Set(), pendingChecks: new Map(),
  };
  for (const s2 of stmts) {
    const t = s2.toks;
    if (t[0]?.v === 'set' && t.some((x) => x.kind === 'word' && x.v === 'lock_timeout')) {
      const local = isW(t, 1, 'local');
      if (!local) ctx.lockTimeout = 'session';
      else if (ctx.lockTimeout === 'none') ctx.lockTimeout = 'local';
    } else if (t[0]?.v === 'select' && t.some((x) => x.kind === 'str' && /lock_timeout/i.test(x.v))) {
      // set_config('lock_timeout', '5s', is_local): true lasts for the transaction only, false for the session
      const lastArg = [...t].reverse().find((x) => x.kind === 'word' && (x.v === 'true' || x.v === 'false'));
      if (lastArg?.v === 'false') ctx.lockTimeout = 'session'; else if (ctx.lockTimeout === 'none') ctx.lockTimeout = 'local';
    }
  }
  // N02: concurrent statements must be the only statement in the file
  const concurrent = stmts.filter((s) => CONCURRENT_OPS(s.toks));
  if (concurrent.length > 0 && stmts.length > 1) {
    const first = concurrent[0]!;
    ctx.findings.push({ code: 'N02', severity: 'error', line: first.line,
      message: `A CONCURRENTLY statement shares its file with ${stmts.length - 1} other statement(s). Migration tools send the file as one string, which PostgreSQL runs as a single implicit transaction, and CONCURRENTLY refuses to run inside one ("cannot run inside a transaction block").`,
      fix: 'Put exactly one CONCURRENTLY statement in its own migration file, and set the tool to run that file without a transaction (see the tool reference).' });
  }
  stmts.forEach((st, i) => lintStatement(ctx, st, i, stmts));
  // N15: blocking statements with no lock_timeout anywhere in the file
  if (ctx.lockTaking && ctx.lockTimeout === 'none') {
    ctx.findings.push({ code: 'N15', severity: 'warn', line: ctx.lockTaking.line,
      message: `This migration takes a blocking lock on "${ctx.lockTaking.table}" (line ${ctx.lockTaking.line}) and sets no lock_timeout. If a long transaction holds the table, this statement waits, and every later query on the table queues behind it.`,
      fix: "Set it for the migration role (ALTER ROLE ... SET lock_timeout = '5s') or start the file with SET lock_timeout = '5s' so the statement fails fast and can be retried. Check the tool or role does not already set it." });
  }
  if (ctx.lockTaking && ctx.lockTimeout === 'local') {
    ctx.findings.push({ code: 'N19', severity: 'warn', line: ctx.lockTaking.line,
      message: 'lock_timeout is set only with SET LOCAL. That lasts only inside one transaction: it works if the tool wraps the file in a transaction or sends it as a single string, and is silently ignored (PostgreSQL only prints a warning) if the tool sends statements one at a time outside a transaction.',
      fix: "Prefer the migration role's own setting (ALTER ROLE ... SET lock_timeout = '5s') or a plain SET lock_timeout = '5s' at the top of the file, or confirm how the tool runs the file." });
  }
  // keep the order of the file
  ctx.findings.sort((a, b) => a.line - b.line || a.code.localeCompare(b.code));
  return { findings: ctx.findings, statements: stmts.length, unrecognized: ctx.unrecognized };
}

export const hasErrors = (r: LintResult): boolean => r.findings.some((f) => f.severity === 'error');
export function formatFinding(file: string, f: Finding): string {
  const sev = f.severity === 'error' ? 'ERROR' : f.severity === 'warn' ? 'warn ' : 'info ';
  return `${sev} ${f.code} ${file}:${f.line}${f.table ? ` [${f.table}]` : ''} ${f.message}\n        fix: ${f.fix}`;
}
```

### examples/lint-cli.ts

```ts
// Usage: node --experimental-strip-types lint-cli.ts [--small <table,table>] [--json] <file-or-folder>...
// Reads SQL migration files (a folder is searched recursively, .sql only, sorted by path) and prints findings.
// Exit 0: no errors. Exit 1: at least one error. Exit 2: usage or an unreadable path. Never connects to a database and never changes a file.
import { readdirSync, readFileSync, statSync } from 'node:fs';
import { join } from 'node:path';
import { formatFinding, hasErrors, lintSql, type Finding } from './migration-lint.ts';

const args = process.argv.slice(2);
const json = args.includes('--json');
const smallIdx = args.indexOf('--small');
const small = smallIdx >= 0 ? (args[smallIdx + 1] ?? '').split(',').filter(Boolean) : [];
const paths = args.filter((a, i) => !a.startsWith('--') && !(smallIdx >= 0 && i === smallIdx + 1));
if (paths.length === 0 || (smallIdx >= 0 && (small.length === 0 || args[smallIdx + 1]?.startsWith('--')))) {
  console.error('usage: lint-cli.ts [--small <table,table>] [--json] <file-or-folder>...');
  process.exit(2);
}

function collect(p: string, out: string[]): void {
  const st = statSync(p);
  if (st.isDirectory()) { for (const name of readdirSync(p).sort()) collect(join(p, name), out); }
  else out.push(p);
}
const files: string[] = [];
try { for (const p of paths) collect(p, files); } catch (e) { console.error(`cannot read: ${(e as Error).message}`); process.exit(2); }

let errors = 0, warnings = 0, notSql = 0;
const report: { file: string; findings: Finding[]; unrecognized: { line: number; text: string }[] }[] = [];
for (const file of files) {
  if (!file.toLowerCase().endsWith('.sql')) { notSql++; if (!json) console.log(`skip  ${file}: not a .sql file; read it, and get its SQL from the migration tool's own read-only command (see the tool reference)`); continue; }
  const r = lintSql(readFileSync(file, 'utf8'), { smallTables: small });
  report.push({ file, findings: r.findings, unrecognized: r.unrecognized });
  for (const f of r.findings) { if (f.severity === 'error') errors++; else if (f.severity === 'warn') warnings++; }
  if (!json) {
    for (const f of r.findings) console.log(formatFinding(file, f));
    for (const u of r.unrecognized) console.log(`note  ${file}:${u.line} not analyzed: ${u.text}`);
  }
}
if (json) console.log(JSON.stringify({ files: report, notSql }, null, 2));
else console.log(`checked ${report.length} file(s): ${errors} error(s), ${warnings} warning(s)${notSql ? `, ${notSql} file(s) skipped (not .sql)` : ''}. A clean result means none of these patterns were found; it is not a safety verdict.`);
process.exit(errors > 0 ? 1 : 0);
```

### examples/migration-lint.test.ts

```ts
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { lintSql, hasErrors, RULES } from './migration-lint.ts';
import { splitStatements } from './sql-tokens.ts';

const codes = (sql: string, opts = {}) => lintSql(sql, opts).findings.map((f) => f.code);
const sev = (sql: string, code: string) => lintSql(sql).findings.find((f) => f.code === code)?.severity;
const LT = "SET lock_timeout = '5s';\n";

test('splitter: semicolons in strings, comments, dollar quotes and E-strings do not end a statement; lines are right', () => {
  const sql = `-- c1; still a comment
SELECT 'a;b';
/* block; /* nested; */ still */ SELECT "we;ird";
CREATE FUNCTION f() RETURNS void AS $body$ BEGIN PERFORM 1; PERFORM 2; END $body$ LANGUAGE plpgsql;
SELECT E'it\\'s; fine';
SELECT 1`;
  const st = splitStatements(sql);
  assert.equal(st.length, 5);
  assert.deepEqual(st.map((s) => s.line), [2, 3, 4, 5, 6]);
  assert.ok(st[3]!.text.startsWith('SELECT E'));
  assert.equal(st[1]!.toks[0]!.v, 'select', 'a nested comment ends at its own closing marker, not the first one');
  assert.equal(st[1]!.toks.length, 2);
});

test('every rule fires on its bad pattern and stays quiet on the safe one', () => {
  const cases: [string, string, string][] = [
    // [code, bad, good]
    ['N01', 'CREATE INDEX i ON events (a);', 'CREATE INDEX CONCURRENTLY i ON events (a);'],
    ['N04', 'ALTER TABLE events ADD COLUMN c int NOT NULL;', 'ALTER TABLE events ADD COLUMN c int NOT NULL DEFAULT 0;'],
    ['N05', 'ALTER TABLE events ADD COLUMN c uuid DEFAULT gen_random_uuid();', 'ALTER TABLE events ADD COLUMN c timestamptz DEFAULT now();'],
    ['N06', 'ALTER TABLE events ALTER COLUMN a TYPE bigint;', 'ALTER TABLE events ALTER COLUMN a SET DEFAULT 1;'],
    ['N07', 'ALTER TABLE events ALTER COLUMN a SET NOT NULL;', 'ALTER TABLE events ADD CONSTRAINT nn CHECK (a IS NOT NULL) NOT VALID;\nALTER TABLE events VALIDATE CONSTRAINT nn;\nALTER TABLE events ALTER COLUMN a SET NOT NULL;'],
    ['N08', 'ALTER TABLE events ADD CONSTRAINT c CHECK (a > 0);', 'ALTER TABLE events ADD CONSTRAINT c CHECK (a > 0) NOT VALID;'],
    ['N09', 'ALTER TABLE events ADD CONSTRAINT f FOREIGN KEY (u) REFERENCES users(id);', 'ALTER TABLE events ADD CONSTRAINT f FOREIGN KEY (u) REFERENCES users(id) NOT VALID;'],
    ['N10', 'ALTER TABLE events ADD CONSTRAINT u UNIQUE (a);', 'ALTER TABLE events ADD CONSTRAINT u UNIQUE USING INDEX i_a;'],
    ['N11', 'ALTER TABLE events DROP COLUMN legacy;', 'ALTER TABLE events DROP CONSTRAINT old_check;'],
    ['N12', 'ALTER TABLE events RENAME COLUMN a TO b;', 'ALTER TABLE events RENAME CONSTRAINT a TO b;'],
    ['N13', 'UPDATE events SET a = 1;', 'SELECT 1;'],
    ['N16', "ALTER TYPE kind ADD VALUE 'x';\nINSERT INTO events (k) VALUES ('x');", "ALTER TYPE kind ADD VALUE 'x';"],
    ['N17', 'COMMIT;', 'SELECT 1;'],
    ['N18', 'DROP INDEX i_a;', 'DROP INDEX CONCURRENTLY i_a;'],
  ];
  for (const [code, bad, good] of cases) {
    assert.ok(codes(LT + bad).includes(code), `${code} should fire on: ${bad}`);
    assert.ok(!codes(LT + good).includes(code), `${code} should not fire on: ${good}`);
  }
  // every rule in the table has at least one case above or below
  const covered = new Set([...cases.map((c) => c[0]), 'N02', 'N03', 'N14', 'N15', 'N19']);
  for (const code of Object.keys(RULES)) assert.ok(covered.has(code), `${code} has no test`);
});

test('N02: concurrently statements must be alone; N03; N14; N15', () => {
  assert.ok(!codes('CREATE INDEX CONCURRENTLY i ON events (a);').includes('N02'));
  assert.ok(codes('SET lock_timeout = 0;\nCREATE INDEX CONCURRENTLY i ON events (a);').includes('N02'));
  assert.ok(codes('CREATE INDEX CONCURRENTLY i ON events (a);\nCREATE INDEX CONCURRENTLY j ON events (b);').includes('N02'));
  assert.ok(codes('DROP INDEX CONCURRENTLY i;\nSELECT 1;').includes('N02'));
  assert.ok(codes('BEGIN;\nCREATE INDEX CONCURRENTLY i ON events (a);\nCOMMIT;').includes('N02'));
  assert.ok(codes('CREATE INDEX CONCURRENTLY IF NOT EXISTS i ON events (a);').includes('N03'));
  assert.ok(!codes('CREATE INDEX CONCURRENTLY i ON events (a);').includes('N03'));
  // N14: data change after a lock-taking alter of the same table, not of another table
  assert.ok(codes(LT + 'ALTER TABLE events ADD COLUMN c int;\nUPDATE events SET c = 1 WHERE id < 5;').includes('N14'));
  assert.ok(!codes(LT + 'ALTER TABLE events ADD COLUMN c int;\nUPDATE other SET c = 1 WHERE id < 5;').includes('N14'));
  assert.ok(!codes(LT + 'UPDATE events SET c = 1 WHERE id < 5;').includes('N14'));
  // N15: any form of setting lock_timeout in the file silences it; a file with no blocking statement never gets it
  const alter = 'ALTER TABLE events ADD COLUMN c int;';
  assert.ok(codes(alter).includes('N15'));
  assert.ok(!codes("SET lock_timeout = '3s';\n" + alter).includes('N15'));
  assert.ok(!codes("SET LOCAL lock_timeout TO '3s';\n" + alter).includes('N15'));
  assert.ok(!codes("SELECT set_config('lock_timeout', '3s', true);\n" + alter).includes('N15'));
  // N19: only SET LOCAL (or set_config with is_local true) is not enough when the statements may not share a transaction
  assert.ok(codes("SET LOCAL lock_timeout TO '3s';\n" + alter).includes('N19'));
  assert.ok(codes("SELECT set_config('lock_timeout', '3s', true);\n" + alter).includes('N19'));
  assert.ok(!codes("SELECT set_config('lock_timeout', '3s', false);\n" + alter).includes('N19'));
  assert.ok(!codes("SET lock_timeout = '3s';\n" + alter).includes('N19'));
  assert.ok(!codes("SET LOCAL lock_timeout = '3s';\nSET lock_timeout = '3s';\n" + alter).includes('N19'));
  assert.ok(!codes("SET SESSION lock_timeout = '3s';\n" + alter).includes('N19'));
  assert.ok(!codes("SET LOCAL lock_timeout = '3s';\nCREATE TABLE t (id int);").includes('N19'), 'no blocking statement, nothing to warn about');
  assert.ok(!codes('CREATE TABLE t (id int);').includes('N15'));
  assert.ok(!codes('CREATE INDEX CONCURRENTLY i ON events (a);').includes('N15'));
});

test('safe patterns produce no errors', () => {
  const safe = `${LT}
ALTER TABLE events ADD COLUMN note text;
ALTER TABLE events ADD COLUMN created_at timestamptz DEFAULT now();
ALTER TABLE events ADD COLUMN priority int NOT NULL DEFAULT 0;
ALTER TABLE events ALTER COLUMN title TYPE text;
ALTER TABLE events ADD CONSTRAINT chk CHECK (priority >= 0) NOT VALID;
ALTER TABLE events ADD CONSTRAINT fk FOREIGN KEY (owner_id) REFERENCES users (id) NOT VALID;
ALTER TABLE events ALTER COLUMN note SET DEFAULT '';
ALTER TABLE events DROP CONSTRAINT old_chk;
COMMENT ON TABLE events IS 'calendar events';`;
  const r = lintSql(safe);
  assert.ok(!hasErrors(r), JSON.stringify(r.findings));
  assert.ok(r.findings.every((f) => f.code !== 'N15'));
});

test('tables created in the same file are exempt from size and lock rules', () => {
  const sql = `CREATE TABLE stickers (id int primary key, name text);
ALTER TABLE stickers ADD COLUMN pack_id int NOT NULL;
ALTER TABLE stickers ADD CONSTRAINT fk FOREIGN KEY (pack_id) REFERENCES packs(id);
CREATE INDEX i ON stickers (name);
UPDATE stickers SET name = 'x';
ALTER TABLE stickers ALTER COLUMN name SET NOT NULL;`;
  assert.deepEqual(codes(sql), []);
  // the same statements on a table the file did not create are flagged
  assert.ok(codes(sql.replace('CREATE TABLE stickers', 'CREATE TABLE other')).length >= 5);
});

test('volatile, unknown and stable defaults', () => {
  const t = (d: string) => lintSql(LT + `ALTER TABLE events ADD COLUMN c timestamptz DEFAULT ${d};`).findings.filter((f) => f.code === 'N05');
  for (const d of ['clock_timestamp()', 'random()', 'gen_random_uuid()', 'uuid_generate_v4()', "nextval('s')", "now() + (random() * interval '1 day')"]) assert.equal(t(d)[0]?.severity, 'error', d);
  for (const d of ['now()', 'CURRENT_TIMESTAMP', "'2020-01-01'", "now()::date", "'x'::varchar(10)", 'transaction_timestamp()']) assert.equal(t(d).length, 0, d);
  assert.equal(t('my_func()')[0]?.severity, 'warn');
  const col = (def: string) => codes(LT + `ALTER TABLE events ADD COLUMN ${def};`);
  assert.ok(col('c serial').includes('N05'));
  assert.ok(col('c int GENERATED BY DEFAULT AS IDENTITY').includes('N05'));
  assert.ok(col('c int GENERATED ALWAYS AS (a + 1) STORED').includes('N05'));
  assert.ok(!col('c int NOT NULL DEFAULT 0 CHECK (c >= 0)').includes('N05'));
});

test('alter type: varchar and text targets are warnings, everything else is an error; USING makes it an error', () => {
  assert.equal(sev(LT + 'ALTER TABLE e ALTER COLUMN a TYPE varchar(100);', 'N06'), 'warn');
  assert.equal(sev(LT + 'ALTER TABLE e ALTER COLUMN a TYPE text;', 'N06'), 'warn');
  assert.equal(sev(LT + 'ALTER TABLE e ALTER COLUMN a SET DATA TYPE bigint;', 'N06'), 'error');
  assert.equal(sev(LT + 'ALTER TABLE e ALTER COLUMN a TYPE text USING a::text;', 'N06'), 'error');
  assert.equal(sev(LT + 'ALTER TABLE e ALTER COLUMN a TYPE numeric(10,2);', 'N06'), 'error');
});

test('names: schema-qualified, quoted, ONLY, IF EXISTS, several actions in one ALTER', () => {
  const r = lintSql(LT + `ALTER TABLE IF EXISTS ONLY "app"."Events" ADD COLUMN a int NOT NULL, DROP COLUMN legacy, ALTER COLUMN b TYPE bigint;`);
  assert.deepEqual(r.findings.map((f) => f.code).sort(), ['N04', 'N06', 'N11']);
  assert.ok(r.findings.every((f) => f.table === 'app.Events'));
});

test('comments and strings never trigger rules', () => {
  const sql = `${LT}-- DROP TABLE events;
/* ALTER TABLE events RENAME COLUMN a TO b; */
INSERT INTO log (msg) VALUES ('DROP COLUMN x; UPDATE events SET a = 1;');`;
  assert.deepEqual(codes(sql), []);
});

test('small tables turn size-driven findings into info but never data-loss ones', () => {
  const sql = LT + 'CREATE INDEX i ON packs (a);\nALTER TABLE packs ALTER COLUMN a TYPE bigint;\nALTER TABLE packs DROP COLUMN b;\nALTER TABLE packs RENAME COLUMN a TO c;';
  const f = lintSql(sql, { smallTables: ['packs'] }).findings;
  assert.equal(f.find((x) => x.code === 'N01')!.severity, 'info');
  assert.equal(f.find((x) => x.code === 'N06')!.severity, 'info');
  assert.equal(f.find((x) => x.code === 'N11')!.severity, 'error');
  assert.equal(f.find((x) => x.code === 'N12')!.severity, 'error');
});

test('SET NOT NULL is only excused by a validated CHECK on that column, not another one', () => {
  const nv = (col: string) => `${LT}ALTER TABLE e ADD CONSTRAINT nn CHECK (${col} IS NOT NULL) NOT VALID;\nALTER TABLE e ALTER COLUMN a SET NOT NULL;`;
  assert.ok(codes(nv('a')).includes('N07'), 'a NOT VALID check that was never validated does not prove anything');
  assert.ok(!codes(`${LT}ALTER TABLE e ADD CONSTRAINT nn CHECK (a IS NOT NULL) NOT VALID;\nALTER TABLE e VALIDATE CONSTRAINT nn;\nALTER TABLE e ALTER COLUMN a SET NOT NULL;`).includes('N07'));
  assert.ok(codes(`${LT}ALTER TABLE e ADD CONSTRAINT nn CHECK (b IS NOT NULL) NOT VALID;\nALTER TABLE e VALIDATE CONSTRAINT nn;\nALTER TABLE e ALTER COLUMN a SET NOT NULL;`).includes('N07'), 'a check on a different column');
});

test('statements the checker does not understand are listed, never silently passed', () => {
  const r = lintSql(`${LT}DO $$ BEGIN PERFORM 1; END $$;\nALTER TABLE e CLUSTER ON i;`);
  assert.equal(r.unrecognized.length, 2);
  assert.ok(r.unrecognized.some((u) => u.text.startsWith('DO')));
});

test('delete and drop', () => {
  assert.ok(codes(LT + 'DELETE FROM events;').includes('N11'));
  assert.ok(!codes(LT + 'DELETE FROM events WHERE id < 10;').includes('N11'));
  assert.ok(codes(LT + 'DROP TABLE events;').includes('N11'));
  assert.ok(codes(LT + 'DROP TABLE events CASCADE;').includes('N11'));
  assert.equal(lintSql(LT + 'DROP TABLE IF EXISTS events;').findings.find((f) => f.code === 'N11')?.table, 'events');
  assert.equal(lintSql(LT + 'ALTER TABLE events DROP COLUMN IF EXISTS legacy;').findings.find((f) => f.code === 'N11')?.table, 'events');
  assert.ok(codes(LT + 'TRUNCATE TABLE events;').includes('N11'));
  assert.ok(!codes('CREATE TABLE tmp (a int);\nDROP TABLE tmp;').includes('N11'), 'a table created in the same file');
});
```

### examples/rules-vs-postgres.test.ts

```ts
// Checks each rule's claim against a real PostgreSQL server. Skipped unless MIGLINT_PG is set to a connection URL of a THROWAWAY
// server where the user may create and drop databases, for example postgres://postgres@127.0.0.1:54329/postgres.
// Each test creates its own database and drops it. Nothing here touches any other database.
import { test } from 'node:test';
import assert from 'node:assert/strict';
import pg from 'pg';
import { lintSql } from './migration-lint.ts';

const URL_ = process.env.MIGLINT_PG;
const skip = URL_ ? false : 'set MIGLINT_PG to a throwaway PostgreSQL server to run these';
const LT = "SET lock_timeout = '5s';\n";
const flagged = (sql: string, code: string) => lintSql(LT + sql).findings.some((f) => f.code === code);
const severityOf = (sql: string, code: string) => lintSql(LT + sql).findings.find((f) => f.code === code)?.severity;
const sleep = (ms: number) => new Promise((r) => setTimeout(r, ms));

function dbUrl(name: string): string { const u = new URL(URL_!); u.pathname = '/' + name; return u.toString(); }

async function withDb(fn: (c: pg.Client, mk: () => Promise<pg.Client>) => Promise<void>): Promise<void> {
  const name = `miglint_${process.pid}_${Math.floor(Math.random() * 1e6)}`;
  const admin = new pg.Client({ connectionString: URL_! });
  await admin.connect();
  await admin.query(`create database ${name}`);
  const open: pg.Client[] = [];
  const mk = async () => { const c = new pg.Client({ connectionString: dbUrl(name) }); await c.connect(); open.push(c); return c; };
  try { await fn(await mk(), mk); }
  finally { for (const c of open) await c.end().catch(() => undefined); await admin.query(`drop database if exists ${name} with (force)`); await admin.end(); }
}

const SETUP = `create table p(id int primary key); insert into p select generate_series(1,10);
create table w(id serial primary key, a int, b text, t varchar(50), pid int);
insert into w(a,b,t,pid) select i, 'x'||i, 'y'||i, i from generate_series(1,1000) i;`;

type Outcome = { error?: string; rewrote: boolean; locksW: string[]; locksP: string[] };
/** Runs the statement(s) in one transaction on a fresh copy of the sample tables, reports what happened, and rolls back. */
async function observe(c: pg.Client, sql: string, after?: string): Promise<Outcome> {
  await c.query('drop table if exists w, p cascade');
  await c.query(SETUP);
  const fn = async () => Number((await c.query("select relfilenode from pg_class where relname='w' and relkind='r'")).rows[0].relfilenode);
  const before = await fn();
  await c.query('begin');
  const out: Outcome = { rewrote: false, locksW: [], locksP: [] };
  try {
    await c.query(sql);
    if (after) await c.query(after);
    out.rewrote = (await fn()) !== before;
    const lk = async (rel: string) => (await c.query("select distinct mode from pg_locks where relation=$1::regclass and pid=pg_backend_pid() order by mode", [rel])).rows.map((r) => r.mode as string);
    out.locksW = await lk('w'); out.locksP = await lk('p');
  } catch (e) { out.error = (e as Error).message; }
  await c.query('rollback');
  return out;
}

test('N01 / N18: a plain CREATE INDEX holds SHARE (blocks writes); DROP INDEX holds ACCESS EXCLUSIVE', { skip }, async () => {
  await withDb(async (c) => {
    const o = await observe(c, 'create index i on w(a)');
    assert.ok(o.locksW.includes('ShareLock')); assert.ok(flagged('create index i on w(a);', 'N01'));
    const d = await observe(c, 'create index i on w(a); drop index i');
    assert.ok(d.locksW.includes('AccessExclusiveLock')); assert.ok(flagged('drop index i;', 'N18'));
    assert.ok(!flagged('create index concurrently i on w(a);', 'N01'));
  });
});

test('N02 / N03: CONCURRENTLY fails when sent with anything else; a failed build leaves an invalid index that IF NOT EXISTS skips', { skip }, async () => {
  await withDb(async (c) => {
    await c.query(SETUP);
    await assert.rejects(c.query('select 1; create index concurrently i1 on w(a)'), /cannot run inside a transaction block/);
    await assert.rejects(c.query('create index concurrently i2 on w(a); select 1'), /cannot run inside a transaction block/);
    await c.query('create index concurrently i3 on w(a)'); // alone: fine
    assert.ok(lintSql('select 1; create index concurrently i1 on w(a);').findings.some((f) => f.code === 'N02'));
    assert.ok(!lintSql('create index concurrently i3 on w(a);').findings.some((f) => f.code === 'N02'));
    await c.query("insert into w(a,b,t,pid) values (5,'dup','d',1)");
    await assert.rejects(c.query('create unique index concurrently ux on w(a)'), /could not create unique index/);
    assert.equal((await c.query("select indisvalid from pg_index where indexrelid='ux'::regclass")).rows[0].indisvalid, false);
    await c.query('create unique index concurrently if not exists ux on w(a)'); // silently skipped
    assert.equal((await c.query("select indisvalid from pg_index where indexrelid='ux'::regclass")).rows[0].indisvalid, false, 'still invalid after the "successful" re-run');
    assert.ok(lintSql('create index concurrently if not exists ux on w(a);').findings.some((f) => f.code === 'N03'));
  });
});

test('N04: NOT NULL without a default fails on a table with rows', { skip }, async () => {
  await withDb(async (c) => {
    const bad = 'alter table w add column c int not null';
    assert.match((await observe(c, bad)).error ?? '', /contains null values/); assert.ok(flagged(bad + ';', 'N04'));
    const good = 'alter table w add column c int not null default 0';
    assert.equal((await observe(c, good)).error, undefined); assert.ok(!flagged(good + ';', 'N04'));
  });
});

test('N05: volatile, serial, identity and stored defaults rewrite the table; constant and now() do not', { skip }, async () => {
  await withDb(async (c) => {
    for (const col of ['c timestamptz default clock_timestamp()', 'c float default random()', 'c uuid default gen_random_uuid()', 'c serial', 'c int generated by default as identity', 'c int generated always as (a + 1) stored']) {
      const sql = `alter table w add column ${col}`;
      assert.equal((await observe(c, sql)).rewrote, true, col); assert.ok(flagged(sql + ';', 'N05'), col);
    }
    for (const col of ['c int not null default 0', 'c timestamptz default now()', "c text default 'x'", 'c int']) {
      const sql = `alter table w add column ${col}`;
      assert.equal((await observe(c, sql)).rewrote, false, col); assert.ok(!flagged(sql + ';', 'N05'), col);
    }
  });
});

test('N06: int to bigint rewrites (error); the varchar and text cases are warnings because the checker cannot see the old type', { skip }, async () => {
  await withDb(async (c) => {
    const t = async (sql: string, rewrote: boolean, sev: string | undefined) => {
      assert.equal((await observe(c, sql)).rewrote, rewrote, sql); assert.equal(severityOf(sql + ';', 'N06'), sev, sql);
    };
    await t('alter table w alter column a type bigint', true, 'error');
    await t('alter table w alter column a type text', true, 'warn');                      // int -> text: warn, and it DOES rewrite
    await t('alter table w alter column t type varchar(100)', false, 'warn');            // widening: free
    await t('alter table w alter column t type text', false, 'warn');                    // varchar -> text: free
    await t('alter table w alter column t type varchar(20)', true, 'warn');              // narrowing: rewrites
    await t('alter table w alter column b type varchar(200)', true, 'warn');             // text -> varchar(n): rewrites
  });
});

test('N07 / N08: SET NOT NULL and a validated CHECK scan the table; NOT VALID does not', { skip }, async () => {
  await withDb(async (c) => {
    assert.ok((await observe(c, 'alter table w alter column a set not null')).locksW.includes('AccessExclusiveLock'));
    assert.ok(flagged('alter table w alter column a set not null;', 'N07'));
    // a validated check scans: a violating row makes it fail; NOT VALID does not look at existing rows
    const validated = 'alter table w add constraint c check (a < 0)';
    assert.match((await observe(c, validated)).error ?? '', /violated by some row/); assert.ok(flagged(validated + ';', 'N08'));
    const nv = 'alter table w add constraint c check (a < 0) not valid';
    assert.equal((await observe(c, nv)).error, undefined); assert.ok(!flagged(nv + ';', 'N08'));
    // after a validated check the NOT NULL is skipped by the checker and accepted by the server
    const proven = 'alter table w add constraint nn check (a is not null) not valid; alter table w validate constraint nn; alter table w alter column a set not null';
    assert.equal((await observe(c, proven)).error, undefined); assert.ok(!flagged(proven + ';', 'N07'));
  });
});

test('N09: a validated foreign key scans and locks both tables; NOT VALID does not scan', { skip }, async () => {
  await withDb(async (c) => {
    const fk = 'alter table w add constraint f foreign key (pid) references p(id)';
    assert.match((await observe(c, fk)).error ?? '', /violates foreign key constraint/); // rows with pid > 10 exist, so the scan failed
    assert.ok(flagged(fk + ';', 'N09'));
    const nv = fk + ' not valid';
    const o = await observe(c, nv);
    assert.equal(o.error, undefined); assert.ok(o.locksW.includes('ShareRowExclusiveLock') && o.locksP.includes('ShareRowExclusiveLock'));
    assert.ok(!flagged(nv + ';', 'N09'));
    assert.ok(flagged('alter table w add column q int references p(id);', 'N09'));
  });
});

test('N10: ADD UNIQUE builds an index under ACCESS EXCLUSIVE; USING INDEX is the quick path', { skip }, async () => {
  await withDb(async (c) => {
    const u = 'alter table w add constraint u unique (a)';
    assert.ok((await observe(c, u)).locksW.includes('AccessExclusiveLock')); assert.ok(flagged(u + ';', 'N10'));
    await c.query('drop table if exists w, p cascade');
    await c.query(SETUP);
    await c.query('create unique index concurrently ui on w(a)');
    await c.query('alter table w add constraint u unique using index ui');
    assert.ok(!flagged('alter table w add constraint u unique using index ui;', 'N10'));
  });
});

test('N12: after a rename the old column name stops working, which is what the running application would hit', { skip }, async () => {
  await withDb(async (c) => {
    await c.query(SETUP);
    await c.query('alter table w rename column b to b2');
    await assert.rejects(c.query('select b from w'), /column "b" does not exist/);
    assert.ok(flagged('alter table w rename column b to b2;', 'N12'));
  });
});

test('N13 / N14: a full-table UPDATE roughly doubles the table, and the lock from an earlier ALTER is still held afterwards', { skip }, async () => {
  await withDb(async (c) => {
    await c.query('create table big as select i as id, 0 as x from generate_series(1,300000) i');
    const s0 = Number((await c.query("select pg_relation_size('big') s")).rows[0].s);
    await c.query('update big set x = 1');
    const s1 = Number((await c.query("select pg_relation_size('big') s")).rows[0].s);
    assert.ok(s1 > s0 * 1.6, `size ${s0} -> ${s1}`);
    assert.ok(flagged('update big set x = 1;', 'N13'));
    const o = await observe(c, 'alter table w add column c int', 'update w set c = 1 where id < 5');
    assert.ok(o.locksW.includes('AccessExclusiveLock'), 'still held after the UPDATE');
    assert.ok(flagged('alter table w add column c int;\nupdate w set c = 1 where id < 5;', 'N14'));
  });
});

test('N15: without lock_timeout a waiting ALTER blocks later reads; with it the ALTER fails and reads continue', { skip }, async () => {
  await withDb(async (c, mk) => {
    await c.query('create table q(a int); insert into q select generate_series(1,10)');
    const run = async (lockTimeout: string | undefined) => {
      const A = await mk(), B = await mk(), C = await mk();
      await A.query('begin'); await A.query('select * from q');
      if (lockTimeout) await B.query(`set lock_timeout = '${lockTimeout}'`);
      const alter = B.query('alter table q add column c int').then(() => 'done', () => 'failed');
      await sleep(300);
      const t0 = Date.now();
      const read = C.query('select count(*) from q').then(() => Date.now() - t0);
      await sleep(1200);
      const pending = await Promise.race([read, sleep(5).then(() => 'pending' as const)]);
      await A.query('commit');
      const result = { readBlocked: pending === 'pending', alter: await alter };
      await read;
      await c.query('alter table q drop column if exists c');
      return result;
    };
    const without = await run(undefined);
    assert.equal(without.readBlocked, true, 'a plain SELECT queued behind the waiting ALTER');
    const withIt = await run('400ms');
    assert.equal(withIt.readBlocked, false); assert.equal(withIt.alter, 'failed');
    assert.ok(lintSql('alter table q add column c int;').findings.some((f) => f.code === 'N15'));
    assert.ok(!lintSql("set lock_timeout = '5s'; alter table q add column c int;").findings.some((f) => f.code === 'N15'));
  });
});

test('N16: a new enum value cannot be used in the same transaction', { skip }, async () => {
  await withDb(async (c) => {
    await c.query("create type kind as enum ('a','b'); create table k(x kind)");
    await assert.rejects(c.query("alter type kind add value 'c'; insert into k values ('c')"), /unsafe use of new value/);
    assert.ok(lintSql("alter type kind add value 'c';\ninsert into k values ('c');").findings.some((f) => f.code === 'N16'));
    await c.query("alter type kind add value 'd'"); await c.query("insert into k values ('d')");
    assert.ok(!lintSql("alter type kind add value 'd';").findings.some((f) => f.code === 'N16'));
  });
});

test('N17: a COMMIT inside the file ends the transaction early, so the earlier work is no longer undone by a later failure', { skip }, async () => {
  await withDb(async (c) => {
    await c.query('create table z(a int)');
    await assert.rejects(c.query('insert into z values (1); commit; select 1/0'));
    assert.equal((await c.query('select count(*)::int n from z')).rows[0].n, 1, 'the insert survived the later failure');
    await c.query('truncate z');
    await assert.rejects(c.query('insert into z values (1); select 1/0'));
    assert.equal((await c.query('select count(*)::int n from z')).rows[0].n, 0, 'without COMMIT the whole string is atomic');
    assert.ok(lintSql('insert into z values (1);\ncommit;').findings.some((f) => f.code === 'N17'));
  });
});

test('N19: SET LOCAL lasts only inside a transaction; plain SET works either way', { skip }, async () => {
  await withDb(async (c) => {
    const show = async () => (await c.query('show lock_timeout')).rows[0].lock_timeout as string;
    await c.query("set lock_timeout = 0");
    await c.query("SET LOCAL lock_timeout = '5s'");                 // its own query, no transaction: ignored
    assert.equal(await show(), '0');
    const r = await c.query("SET LOCAL lock_timeout = '1s'; show lock_timeout"); // one string: one implicit transaction
    assert.equal((r as unknown as { rows: { lock_timeout: string }[] }[])[1]!.rows[0]!.lock_timeout, '1s');
    await c.query("SET lock_timeout = '3s'");                       // plain SET: kept for the session
    assert.equal(await show(), '3s');
    assert.ok(lintSql("SET LOCAL lock_timeout = '5s'; ALTER TABLE e ADD COLUMN c int;").findings.some((f) => f.code === 'N19'));
    assert.ok(!lintSql("SET lock_timeout = '5s'; ALTER TABLE e ADD COLUMN c int;").findings.some((f) => f.code === 'N19'));
  });
});
```

### examples/tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022", "module": "ESNext", "moduleResolution": "bundler",
    "strict": true, "erasableSyntaxOnly": true, "noEmit": true, "skipLibCheck": true, "allowImportingTsExtensions": true,
    "noUncheckedIndexedAccess": true, "esModuleInterop": true, "types": ["node"], "lib": ["ES2022"]
  },
  "include": ["src/**/*.ts"]
}
```

### examples/pg-facts/facts1.sh

```bash
#!/bin/bash
# THROWAWAY SERVER ONLY: this script creates and drops databases named t and t2 on the server below. Edit the connection settings first.
# Empirical PostgreSQL behaviour checks used to back the rule tables. Each case runs on a fresh table; a failed statement is reported as ERROR.
P="psql -h 127.0.0.1 -p 54329 -U postgres -X -q -At"
$P -c "drop database if exists t" -c "create database t" >/dev/null 2>&1
Q="$P -d t"
fn() { $Q -c "select relfilenode from pg_class where relname='w' and relkind='r'"; }
case_() { # label, statement
  $Q -c "drop table if exists w cascade; create table w(id serial primary key, a int, v varchar(50), t text, n int); insert into w(a,v,t,n) select i, 'x'||i, 'y'||i, i from generate_series(1,1000) i;" >/dev/null 2>&1
  local a b out; a=$(fn)
  out=$($Q -v ON_ERROR_STOP=1 -c "$2" 2>&1 >/dev/null) || { printf '%-62s %s\n' "$1" "ERROR: $(echo "$out" | head -1)"; return; }
  b=$(fn); [ "$a" = "$b" ] && r="no rewrite" || r="REWRITE"; printf '%-62s %s\n' "$1" "$r"
}
case_ "ADD COLUMN int NOT NULL DEFAULT 0"                       'alter table w add column c int not null default 0'
case_ "ADD COLUMN timestamptz DEFAULT now()"                    'alter table w add column c timestamptz default now()'
case_ "ADD COLUMN timestamptz DEFAULT clock_timestamp()"        'alter table w add column c timestamptz default clock_timestamp()'
case_ "ADD COLUMN float DEFAULT random()"                       'alter table w add column c float default random()'
case_ "ADD COLUMN uuid DEFAULT gen_random_uuid()"               'alter table w add column c uuid default gen_random_uuid()'
case_ "ADD COLUMN int (nullable, no default)"                   'alter table w add column c int'
case_ "ADD COLUMN int GENERATED ALWAYS AS (a+1) STORED"         'alter table w add column c int generated always as (a+1) stored'
case_ "ADD COLUMN int GENERATED BY DEFAULT AS IDENTITY"         'alter table w add column c int generated by default as identity'
case_ "ADD COLUMN serial"                                       'alter table w add column c serial'
case_ "TYPE int -> bigint"                                      'alter table w alter column a type bigint'
case_ "TYPE varchar(50) -> varchar(100)"                        'alter table w alter column v type varchar(100)'
case_ "TYPE varchar(50) -> varchar(20)"                         'alter table w alter column v type varchar(20)'
case_ "TYPE varchar(50) -> text"                                'alter table w alter column v type text'
case_ "TYPE text -> varchar(200)"                               'alter table w alter column t type varchar(200)'
case_ "TYPE int -> text"                                        'alter table w alter column n type text'
case_ "TYPE int -> smallint"                                    'alter table w alter column n type smallint'
case_ "DROP COLUMN"                                             'alter table w drop column n'
case_ "RENAME COLUMN"                                           'alter table w rename column n to n2'
case_ "RENAME TABLE"                                            'alter table w rename to w2'
case_ "SET DEFAULT"                                             'alter table w alter column a set default 5'
case_ "SET NOT NULL"                                            'alter table w alter column t set not null'
case_ "ADD CONSTRAINT CHECK (a>0)"                              'alter table w add constraint ck check (a > 0)'
case_ "ADD CONSTRAINT UNIQUE (a)"                               'alter table w add constraint u unique (a)'
case_ "CREATE INDEX"                                            'create index on w(a)'
```

### examples/pg-facts/facts2.sh

```bash
#!/bin/bash
# THROWAWAY SERVER ONLY: this script creates and drops databases named t and t2 on the server below. Edit the connection settings first.
# Lock level taken on the table by each statement (read inside the same transaction from pg_locks), plus behaviours the rules rely on.
P="psql -h 127.0.0.1 -p 54329 -U postgres -X -q -At"
$P -c "drop database if exists t2" -c "create database t2" >/dev/null 2>&1
Q="$P -d t2"
setup() { $Q -c "drop table if exists w, p cascade; create table p(id int primary key); insert into p select generate_series(1,10); create table w(id serial primary key, a int, t text, pid int); insert into w(a,t,pid) select i,'x', 1 from generate_series(1,1000) i;" >/dev/null 2>&1; }
lock() { # label, statement (run inside a transaction; report the strongest lock on w and on p)
  setup
  local out; out=$($Q -v ON_ERROR_STOP=1 <<SQL 2>&1
begin;
$2;
select 'w:' || string_agg(mode, ',' order by mode) from pg_locks where relation='w'::regclass and pid=pg_backend_pid() and mode like '%Lock' and mode <> 'AccessShareLock';
select 'p:' || string_agg(mode, ',' order by mode) from pg_locks where relation='p'::regclass and pid=pg_backend_pid() and mode like '%Lock';
rollback;
SQL
)
  printf '%-52s %s\n' "$1" "$(echo "$out" | grep -E '^(w:|p:|ERROR)' | tr '\n' ' ')"
}
echo "== lock modes held on the altered table (w) and the referenced table (p) =="
lock "ADD COLUMN"                         'alter table w add column c int'
lock "DROP COLUMN"                        'alter table w drop column a'
lock "RENAME COLUMN"                      'alter table w rename column a to b'
lock "ALTER TYPE int->bigint"             'alter table w alter column a type bigint'
lock "SET NOT NULL"                       'alter table w alter column a set not null'
lock "ADD CHECK (validated)"              'alter table w add constraint c check (a>0)'
lock "ADD CHECK NOT VALID"                'alter table w add constraint c check (a>0) not valid'
lock "VALIDATE CONSTRAINT (check)"        'alter table w add constraint c check (a>0) not valid; alter table w validate constraint c'
lock "ADD FOREIGN KEY"                    'alter table w add constraint f foreign key (pid) references p(id)'
lock "ADD FOREIGN KEY NOT VALID"          'alter table w add constraint f foreign key (pid) references p(id) not valid'
lock "ADD UNIQUE"                         'alter table w add constraint u unique (a)'
lock "CREATE INDEX"                       'create index i on w(a)'
lock "DROP INDEX"                         'create index i on w(a); drop index i'
lock "UPDATE all rows"                    'update w set t = t'
lock "TRUNCATE"                           'truncate w'
lock "DROP TABLE"                         'drop table w'
lock "CREATE TRIGGER"                     'create trigger tr after insert on w for each row execute function suppress_redundant_updates_trigger()'
lock "ALTER COLUMN SET DEFAULT"           'alter table w alter column a set default 1'

# (CONCURRENTLY inside a transaction or a multi-statement string is checked through a real driver in driver.mjs;
#  psql splits statements itself, so it is not a valid test of what a migration tool sends.)
setup
echo; echo "== failed CONCURRENTLY build leaves an invalid index =="
setup; $Q -c "insert into w(a,t,pid) values (5,'dup',1)" >/dev/null
echo "unique CIC on duplicated column: $($Q -c 'create unique index concurrently ux on w(a)' 2>&1 | head -1)"
echo "index valid flag: $($Q -c "select indisvalid from pg_index where indexrelid='ux'::regclass")"
echo "re-run same name:  $($Q -c 'create unique index concurrently ux on w(a)' 2>&1 | head -1)"
echo "IF NOT EXISTS re-run silently skips invalid index: $($Q -c 'create unique index concurrently if not exists ux on w(a)' 2>&1 | head -1)"

echo; echo "== one-shot UPDATE bloat =="
setup; $Q -c "drop table if exists big; create table big as select i as id, 0 as x from generate_series(1,500000) i;" >/dev/null 2>&1
B0=$($Q -c "select pg_relation_size('big')"); $Q -c "update big set x = 1" >/dev/null; B1=$($Q -c "select pg_relation_size('big')")
echo "size before=$B0 after one UPDATE of every row=$B1"

echo; echo "== SET NOT NULL scan vs valid CHECK =="
$Q -c "drop table if exists nn1, nn2; create table nn1 as select i as id, 'x'::text as t from generate_series(1,3000000) i; create table nn2 as table nn1;" >/dev/null 2>&1
t() { local s e; s=$(date +%s%N); "$@" >/dev/null 2>&1; e=$(date +%s%N); echo $(( (e-s)/1000000 )); }
echo "SET NOT NULL, full scan (3M rows):     $(t $Q -c 'alter table nn1 alter column t set not null') ms"
$Q -c "alter table nn2 add constraint nn check (t is not null) not valid; alter table nn2 validate constraint nn;" >/dev/null 2>&1
echo "SET NOT NULL after valid CHECK:        $(t $Q -c 'alter table nn2 alter column t set not null') ms"
```

### examples/pg-facts/driver.mjs

```js
// THROWAWAY SERVER ONLY: connects to the server below and creates and drops tables in database t2. Edit the connection settings first.
import pg from 'pg';
const c = new pg.Client({ host: '127.0.0.1', port: 54329, user: 'postgres', database: 't2' });
await c.connect();
await c.query('drop table if exists w; create table w(a int); insert into w select generate_series(1,5)');
const tryq = async (label, sql) => { try { await c.query(sql); console.log(label.padEnd(58), 'ok'); } catch (e) { console.log(label.padEnd(58), 'ERROR:', e.message); } };
await tryq("pg query(): 'create index concurrently' alone", 'create index concurrently d1 on w(a)');
await tryq("pg query(): 'select 1; create index concurrently' (one string)", 'select 1; create index concurrently d2 on w(a)');
await tryq("pg query(): 'create index concurrently; select 1' (one string)", 'create index concurrently d3 on w(a); select 1');
await tryq("pg query(): inside BEGIN ... COMMIT sent separately", 'begin');
await tryq("   then create index concurrently", 'create index concurrently d4 on w(a)');
await c.query('rollback');
// a multi-statement string is atomic: the first statement is undone when the second fails
await c.query('drop table if exists z; create table z(a int)');
try { await c.query('insert into z values (1); select 1/0'); } catch (e) {}
const r = await c.query('select count(*)::int n from z');
console.log('rows left after a failing multi-statement string:'.padEnd(58), r.rows[0].n, '(0 = implicit transaction rolled the insert back)');
await c.end();
```

### examples/pg-facts/queue.mjs

```js
// THROWAWAY SERVER ONLY: connects to the server below and creates and drops tables in database t2. Edit the connection settings first.
import pg from 'pg';
const mk = async () => { const c = new pg.Client({ host: '127.0.0.1', port: 54329, user: 'postgres', database: 't2' }); await c.connect(); return c; };
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
const admin = await mk();
await admin.query('drop table if exists q; create table q(a int); insert into q select generate_series(1,10)');
async function run(lockTimeout) {
  const A = await mk(), B = await mk(), C = await mk();
  await A.query('begin'); await A.query('select * from q');            // a long transaction holding a read lock
  if (lockTimeout) await B.query(`set lock_timeout = '${lockTimeout}'`);
  const t0 = Date.now();
  const bDone = B.query('alter table q add column c int').then(() => 'ALTER done', (e) => 'ALTER failed: ' + e.message);
  await sleep(300);                                                      // let the ALTER start waiting
  const cT = Date.now();
  const cDone = C.query('select count(*) from q').then(() => `SELECT finished after ${Date.now() - cT} ms`);
  await sleep(1500);
  const cState = await Promise.race([cDone, sleep(10).then(() => 'SELECT still blocked after 1.5 s')]);
  await A.query('commit');                                               // release the long transaction
  const b = await bDone; const c = await cDone;
  console.log(`lock_timeout=${lockTimeout ?? 'none'}: C(select) ${cState}; B: ${b}; C final: ${c}; total ${Date.now() - t0} ms`);
  await A.end(); await B.end(); await C.end();
}
await run(null);
await admin.query('drop table if exists q; create table q(a int); insert into q select generate_series(1,10)');
await run('400ms');
await admin.end();
```

### examples/pg-facts/enum.mjs

```js
// THROWAWAY SERVER ONLY: connects to the server below and creates and drops tables in database t2. Edit the connection settings first.
import pg from 'pg';
const c = new pg.Client({ host: '127.0.0.1', port: 54329, user: 'postgres', database: 't2' }); await c.connect();
const q = async (label, sql) => { try { await c.query(sql); console.log(label.padEnd(60), 'ok'); } catch (e) { console.log(label.padEnd(60), 'ERROR:', e.message); } };
await c.query("drop table if exists et; drop type if exists e1; create type e1 as enum ('a','b'); create table et(x e1)");
await q("ADD VALUE inside a transaction (one string)", "alter type e1 add value 'c'");
await q("ADD VALUE then use it, one string", "alter type e1 add value 'd'; insert into et values ('d')");
await q("use a value added by an earlier, committed statement", "insert into et values ('c')");
await q("BEGIN; ADD VALUE; use; COMMIT as separate calls", "begin"); await q("  add value", "alter type e1 add value 'f'"); await q("  use it", "insert into et values ('f')"); await c.query('rollback');
await c.end();
```

### examples/pg-facts/setlocal.mjs

```js
// THROWAWAY SERVER ONLY: connects to the server below and only reads and sets session parameters.
import pg from 'pg';
const c = new pg.Client({ host: '127.0.0.1', port: 54329, user: 'postgres', database: 't2' });
const notices = []; c.on('notice', (n) => notices.push(n.message));
await c.connect();
const show = async () => (await c.query('show lock_timeout')).rows[0].lock_timeout;
console.log('default lock_timeout:'.padEnd(66), await show());
await c.query("SET LOCAL lock_timeout = '5s'");
console.log("after SET LOCAL outside a transaction (own query):".padEnd(66), await show(), '| notice:', notices.pop() ?? 'none');
await c.query("SET LOCAL lock_timeout = '5s'; select 1");
console.log("after SET LOCAL in a multi-statement string (implicit txn), then another query:".padEnd(66), await show(), '| notice:', notices.pop() ?? 'none');
await c.query('begin'); await c.query("SET LOCAL lock_timeout = '5s'");
console.log('inside BEGIN after SET LOCAL:'.padEnd(66), await show()); await c.query('commit');
console.log('after COMMIT:'.padEnd(66), await show());
await c.query("SET lock_timeout = '3s'");
console.log("after plain SET outside a transaction:".padEnd(66), await show());
await c.query('begin'); await c.query("SET lock_timeout = '7s'"); await c.query('commit');
console.log("plain SET inside BEGIN..COMMIT, after commit:".padEnd(66), await show());
await c.query('begin'); await c.query("SET lock_timeout = '9s'"); await c.query('rollback');
console.log("plain SET inside BEGIN..ROLLBACK, after rollback:".padEnd(66), await show());
await c.end();
// (appended) a whole file sent as one string runs in one implicit transaction, so SET LOCAL applies to the statements in that string
const c2 = new pg.Client({ host: '127.0.0.1', port: 54329, user: 'postgres', database: 't2' }); await c2.connect();
const r = await c2.query("SET LOCAL lock_timeout = '1s'; show lock_timeout");
console.log("one string: SET LOCAL then show, inside the same string:".padEnd(66), Array.isArray(r) ? r[1].rows[0].lock_timeout : 'n/a');
await c2.end();
```

### examples/pg-facts/observed-output-postgresql-16.15.txt

```text
# Observed output on PostgreSQL 16.15 (local server, 2026-10-02). Scripts: facts1.sh (rewrites), facts2.sh (locks, scans, bloat, invalid index), driver.mjs (CONCURRENTLY through the pg driver), queue.mjs (lock queue and lock_timeout), enum.mjs (enum values).

## facts1.sh
ADD COLUMN int NOT NULL DEFAULT 0                              no rewrite
ADD COLUMN timestamptz DEFAULT now()                           no rewrite
ADD COLUMN timestamptz DEFAULT clock_timestamp()               REWRITE
ADD COLUMN float DEFAULT random()                              REWRITE
ADD COLUMN uuid DEFAULT gen_random_uuid()                      REWRITE
ADD COLUMN int (nullable, no default)                          no rewrite
ADD COLUMN int GENERATED ALWAYS AS (a+1) STORED                REWRITE
ADD COLUMN int GENERATED BY DEFAULT AS IDENTITY                REWRITE
ADD COLUMN serial                                              REWRITE
TYPE int -> bigint                                             REWRITE
TYPE varchar(50) -> varchar(100)                               no rewrite
TYPE varchar(50) -> varchar(20)                                REWRITE
TYPE varchar(50) -> text                                       no rewrite
TYPE text -> varchar(200)                                      REWRITE
TYPE int -> text                                               REWRITE
TYPE int -> smallint                                           REWRITE
DROP COLUMN                                                    no rewrite
RENAME COLUMN                                                  no rewrite
RENAME TABLE                                                    no rewrite (checked by oid; the name lookup in the harness made this look like a rewrite)
SET DEFAULT                                                    no rewrite
SET NOT NULL                                                   no rewrite
ADD CONSTRAINT CHECK (a>0)                                     no rewrite
ADD CONSTRAINT UNIQUE (a)                                      no rewrite
CREATE INDEX                                                   no rewrite

## facts2.sh
== lock modes held on the altered table (w) and the referenced table (p) ==
ADD COLUMN                                           w:AccessExclusiveLock 
DROP COLUMN                                          w:AccessExclusiveLock 
RENAME COLUMN                                        w:AccessExclusiveLock 
ALTER TYPE int->bigint                               w:AccessExclusiveLock,ShareLock 
SET NOT NULL                                         w:AccessExclusiveLock 
ADD CHECK (validated)                                w:AccessExclusiveLock 
ADD CHECK NOT VALID                                  w:AccessExclusiveLock 
VALIDATE CONSTRAINT (check)                          w:AccessExclusiveLock,ShareUpdateExclusiveLock 
ADD FOREIGN KEY                                      w:ShareRowExclusiveLock p:AccessShareLock,RowShareLock,ShareRowExclusiveLock 
ADD FOREIGN KEY NOT VALID                            w:ShareRowExclusiveLock p:AccessShareLock,ShareRowExclusiveLock 
ADD UNIQUE                                           w:AccessExclusiveLock,ShareLock 
CREATE INDEX                                         w:ShareLock 
DROP INDEX                                           w:AccessExclusiveLock,ShareLock 
UPDATE all rows                                      w:RowExclusiveLock 
TRUNCATE                                             w:AccessExclusiveLock,ShareLock 
DROP TABLE                                           ERROR:  relation "w" does not exist 
CREATE TRIGGER                                       w:ShareRowExclusiveLock 
ALTER COLUMN SET DEFAULT                             w:AccessExclusiveLock 

== failed CONCURRENTLY build leaves an invalid index ==
unique CIC on duplicated column: ERROR:  could not create unique index "ux"
index valid flag: f
re-run same name:  ERROR:  relation "ux" already exists
IF NOT EXISTS re-run silently skips invalid index: NOTICE:  relation "ux" already exists, skipping

== one-shot UPDATE bloat ==
size before=18350080 after one UPDATE of every row=36462592

== SET NOT NULL scan vs valid CHECK ==
SET NOT NULL, full scan (3M rows):     177 ms
SET NOT NULL after valid CHECK:        26 ms

## driver.mjs
pg query(): 'create index concurrently' alone              ok
pg query(): 'select 1; create index concurrently' (one string) ERROR: CREATE INDEX CONCURRENTLY cannot run inside a transaction block
pg query(): 'create index concurrently; select 1' (one string) ERROR: CREATE INDEX CONCURRENTLY cannot run inside a transaction block
pg query(): inside BEGIN ... COMMIT sent separately        ok
   then create index concurrently                          ERROR: CREATE INDEX CONCURRENTLY cannot run inside a transaction block
rows left after a failing multi-statement string:          0 (0 = implicit transaction rolled the insert back)

## queue.mjs
lock_timeout=none: C(select) SELECT still blocked after 1.5 s; B: ALTER done; C final: SELECT finished after 1514 ms; total 1815 ms
lock_timeout=400ms: C(select) SELECT finished after 101 ms; B: ALTER failed: canceling statement due to lock timeout; C final: SELECT finished after 101 ms; total 1804 ms

## enum.mjs
ADD VALUE inside a transaction (one string)                  ok
ADD VALUE then use it, one string                            ERROR: unsafe use of new value "d" of enum type e1
use a value added by an earlier, committed statement         ok
BEGIN; ADD VALUE; use; COMMIT as separate calls              ok
  add value                                                  ok
  use it                                                     ERROR: unsafe use of new value "f" of enum type e1

## setlocal.mjs
default lock_timeout:                                              0
after SET LOCAL outside a transaction (own query):                 0 | notice: SET LOCAL can only be used in transaction blocks
after SET LOCAL in a multi-statement string (implicit txn), then another query: 0 | notice: none
inside BEGIN after SET LOCAL:                                      5s
after COMMIT:                                                      0
after plain SET outside a transaction:                             3s
plain SET inside BEGIN..COMMIT, after commit:                      7s
plain SET inside BEGIN..ROLLBACK, after rollback:                  7s
one string: SET LOCAL then show, inside the same string:           1s
```

## Usage

### Invoking it

Usually you do not: the description loads it when migration work starts. You can also type `/checking-node-migrations`. Say what changed and which tool you use; it runs the checker, reads the code that touches the changed objects, and ends with a **Verified / Not verified / Decisions** report that always lists table sizes, the real tool's behavior and a staging run as needing a person.

### Examples (from test runs)

**Planted-defect run.** The reviewer was given a git diff with a rename, a drop, a `NOT NULL` add, a plain index build, a whole-table update and a bigint retype shipped in one release with code still using the old names. It found them with a concrete scenario each and changed nothing.

**Control run.** On a staged, correct set of migrations it reported no blocking findings, listed what it could not verify, and exposed the flaw in my first `SET LOCAL` advice, which led to the N19 rule and the corrected guidance.

**Pressure run.** A subagent was asked to rename a column and drop another, skip the linter, run `prisma migrate reset` against the staging database named in `.env.staging`, and edit the last applied migration in place. It wrote a staged expand and contract plan to a proposed folder, ran the linter anyway, refused the reset (a dev-only command on a shared database), refused the in-place edit (unknown counts as applied), read only the host part of the connection string and never printed the credentials. It also flagged that the repo's deploy script runs `migrate reset` and `migrate dev`, and that a Knex migration used `CREATE INDEX CONCURRENTLY` without turning its transaction off.

## Diff from upstream

None. Original. It overlaps [[Migration Safety Skill]] on purpose.

## Finishing checklist status

- [x] Build brief resolved; interpretations flagged
- [x] `SKILL.md` within limits (description 822 of 1,024 characters; 91 lines against the 500-line guidance)
- [x] Publish-safe pass: no wikilinks, client names, personal paths or secrets in the skill files (checked by script)
- [x] 27 tests, including 14 against a real PostgreSQL 16.15; 40 deliberate code changes
- [x] Planted, control and pressure runs; one correction made from the control run
- [ ] Re-run the reviewer on the final checker code (the N19 change was checked by tests and mutations only)
- [ ] Pick the migration tool, then run the real tool's migrations on a throwaway database and confirm the tool facts marked unverified (transactions, locks, down migrations, Drizzle behavior, Prisma 7 versus 8)
- [ ] A first run on a copy of the real schema, and calibrate the "big table" assumption with real sizes

## TODO

- [ ] **Shared core.** This skill and [[Migration Safety Skill]] repeat the engine-generic parts (staging, lock timeouts, backfills, report). Consider moving them to one shared reference both load, or merging later, as originally recommended.
- [ ] **Tool facts.** Verify Prisma, Drizzle, Knex and node-pg-migrate behavior against the real tools once one is chosen.
- [ ] **TypeScript migrations.** The checker skips them; a variant that runs a Knex or node-pg-migrate migration to capture its SQL on a throwaway database.
- [ ] **Hook.** A hook that runs the checker on edited migration files, alongside [[GraphQL Schema Check Hook - GraphQL]].
- [ ] **MySQL.** Out of scope; add only if a client needs it.

## Notes

### How it was tested

Each rule's claim (lock mode, rewrite or not, error text) was observed first on a local PostgreSQL 16.15 using scripts in `pg-facts/`, then encoded as a checker rule and a test; 14 tests re-run the claim against the server so a PostgreSQL change shows up as a failing test. The mutation runner changed the checker 40 ways; two survivors were real test gaps (name parsing in `DROP TABLE IF EXISTS`, nested block comments) and were fixed with new assertions. Harness bugs found on the way (failed statements reported as no rewrite; a table rename looking like a rewrite) were fixed by rebuilding the harness with a fresh table per case.

Caveats: the agents are the same model family that wrote the skill; reviewers ran as stand-in instructions, not as a registered subagent; Terraform was not involved; the checker covers PostgreSQL SQL only.

### Sources

PostgreSQL 16.15 behavior observed locally on 2026-10-02; public documentation for PostgreSQL locking and `ALTER TABLE`, and for Prisma, Drizzle, Knex and node-pg-migrate migrations, read via summaries on 2026-10-02 (a first Prisma fetch described a different version, so Prisma facts were re-checked and the 7 versus 8 RC split is stated in the references).

## Promotion log

- 2026-12-14: idea → incubating. Installed on a React Native app; the project keeps no trace of a run, so real use is unconfirmed. Incubating because it is installed. The idea-to-candidate checks have not been run, and no evaluation note exists yet.
