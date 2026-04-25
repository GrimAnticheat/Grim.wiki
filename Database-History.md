# Database — History

`/grim history` browses past violations and play sessions for a player.
This page covers what's stored, how to query it, and how to control
retention. For backend selection (SQLite vs MySQL vs Postgres etc.) see
the [Database](Database) overview.

---

## What gets recorded

Every time a player joins, Grim opens a **session** and starts capturing
metadata: the player UUID, the session start time, server name, the player's
client version and brand, the Grim version, and the server's version. Every
violation the anti-cheat raises during the session is appended as a
**violation entry** carrying the check ID, violation level, timestamp, and
verbose detail string. The session closes on disconnect; a new one opens
on the next join.

Sessions are numbered globally per player: **Session 1** is the player's
very first session ever, **Session K** is their most recent. The numbering
never resets, so a session number is a stable identifier you can paste into
audit notes.

---

## Commands

All four shapes need the `grim.history` permission. The aliases `hist` and
`grimac history` work everywhere `grim history` does.

### List a player's sessions

```
/grim history <player>
/grim history <player> page <P>
```

Shows sessions newest-first, paginated. Each row gives session number,
when it started, duration (or *current* if the player is online now), and
a violation summary. Tab-complete on `<player>` is constrained to recently
seen names; on `<P>` it offers only valid page numbers for that player.

### Drill into one session

```
/grim history <player> session <N|latest>
/grim history <player> session <N|latest> page <P>
```

Shows the violation detail for **Session N** (or `latest` / `last` / `l`
for the most recent). Violations are paginated within the session; the
default view groups identical-check violations into a time-bucketed
summary. Use `--detailed` (or `-d`) to see one row per violation, and
`--verbose` (`-v`) to inline the full verbose string instead of having it
appear on hover.

```
/grim history <player> session 42 --detailed --verbose
/grim history <player> session latest -dv
```

### Migration / copy commands

If you switch backends and want to bring existing data along, separate
commands handle that. They're permission-gated independently:

```
/grim history migrate          # grim.history.migrate
/grim history copy <to>        # grim.history.copy
```

`migrate` is for the legacy v0 → current migration; `copy` mirrors data
from the active backend into another configured backend. Both run online
without restart.

---

## Where the data lives

History sits in the active backend (set in `database.yml` — see
[Database](Database) for the full backend matrix). The default is
**InMemoryBackend**, which means history disappears on restart. For any
serious deployment you'll want a persistent backend: SQLite is the
zero-setup default, MySQL/Postgres if you want history shared across
multiple Grim instances, MongoDB if you already run Mongo.

The four storage tables on relational backends are `<prefix>_meta`,
`<prefix>_checks`, `<prefix>_players`, `<prefix>_sessions`,
`<prefix>_violations`, and `<prefix>_settings`. Names are configurable
under `database.table-prefix` if you're sharing a database with other
plugins.

### SQLite file portability across server versions

The SQLite schema is identical on every supported MC version. A `data.db`
file written on a 1.8 Bukkit server can be moved to a 1.21+ Paper server
(or vice versa) and Grim will read and continue writing to it without any
migration step.

Internally Grim uses two writer dialects depending on the server's bundled
SQLite engine: a single-statement `INSERT … ON CONFLICT DO UPDATE` upsert
on engines ≥ 3.24 (modern), and a two-statement `INSERT OR IGNORE` +
`UPDATE` pattern wrapped in a transaction on older engines (legacy). Both
write the **same column set with the same values**, so the resulting row
state is byte-equivalent regardless of dialect — only the SQL on the wire
differs. The dialect is picked once at backend init from
`SELECT sqlite_version()` and logged.

This means you can, for example, run a 1.8 backup server reading from the
same SQLite file as a 1.21+ primary, or migrate from one to the other by
simply moving the file. No `/grim history migrate`, no schema rewrite. The
only requirement is that the older side has Grim up-to-date — older
SQLite engines can read files written by newer engines as long as no
post-3.0 file-format features were used (Grim's schema sticks to the
common subset).

---

## Retention

Violations and sessions are retained forever by default. To prune older
records, set retention windows in `database.yml`:

```yaml
retention:
  violations:
    enabled: true
    max-age: 30d
  sessions:
    enabled: true
    max-age: 90d
  sweep-interval: 1h
```

A background sweeper runs at the configured interval and deletes records
older than the window. Sweeping is incremental and runs off the main
thread, so it doesn't pause the server.

> [!NOTE]
> Retention rules for **player identity** and **settings** categories are
> parsed but not yet enforced — those records persist until manually
> cleared. This is on the roadmap; for now, treat retention as
> sessions/violations only.

---

## Performance notes

- **SQLite** writes go through the WAL journal and a per-handler
  transaction, so concurrent reads (the `/grim history` command) never
  block writes. WAL is enabled by default; don't change it unless you
  know why.
- **MySQL / Postgres** use `rewriteBatchedStatements=true` /
  `reWriteBatchedInserts=true` automatically, which folds violation
  inserts into multi-row statements on the wire. Throughput scales with
  your database server, not Grim.
- **Mongo** writes are unordered bulk-acknowledged. If you run a replica
  set, default write concern is `majority`; tune via the connection
  string.
- **Redis** is the lowest-latency option for *writes* but isn't great
  for the read patterns `/grim history` does (page-by-time, list by
  player). The backend supports it for completeness; use one of the
  others if you'll actually be reading history.

---

## Failure handling

If the active backend is unreachable at startup or the driver isn't
installed, Grim falls back to **InMemoryBackend** for the duration of the
server run and logs a WARN. History reads/writes then go to memory
(ephemeral) until the next restart with a working backend. Checks
themselves keep running normally.

> [!NOTE]
> Today, a backend failure affects **every** storage category — history,
> settings, identity, etc. all fall back together. A planned change will
> let history fail without taking settings down (and vice versa) — see
> the *Failure handling — current behaviour and roadmap* section on
> [Database](Database).

---

## Customising the output

All `/grim history` text comes from `messages.yml` under the
`grim-history-*` keys. Recolour, reword, or change date formatting
without touching code. The `grim-history-detail-entry` template accepts
an optional `%description%` variable — include it to inline the check's
short description in detailed-mode rows; the default omits it to keep
rows narrow, and the description always appears on hover.
