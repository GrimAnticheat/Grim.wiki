# Database - History

`/grim history` browses stored sessions and violations for one player. This page covers command usage, stored data, migration, and copy behavior. For backend selection, see [Database](Database).

---

## What Gets Recorded

When a player joins, Grim opens a session. A session stores:

- player UUID
- session start time and last activity time
- close time, when the session ended cleanly or was crash-marked on next startup
- display server name from `database.server-name`
- Grim version
- server version
- client protocol version and client brand

Every recorded violation in that session stores:

- session id and player UUID
- local check id plus resolved stable key/display name through the check catalog
- violation level
- timestamp
- verbose detail string, when present

Sessions are numbered per player in global chronological order. Session `1` is the player's oldest stored session; the highest number is their newest session. The list view shows newest sessions first, but the session number itself is stable.

---

## Command Usage

All `/grim history` read commands require `grim.history`. `/grimac history` and `/grim hist` are aliases.

### List Sessions

```text
/grim history <player>
/grim history <player> page <P>
```

The list view is paginated by `database.history.entries-per-page`. Rows show the session number, Grim version, configured server name, client version, duration, violation count, unique check count, and whether the session appears crashed. If the target is online and the row is the current session, the duration is shown as `current`.

Player tab completion uses online players first. When a partial name is present, it also queries stored player identity records and returns recent matching names.

### Show Session Details

```text
/grim history <player> session <N|latest>
/grim history <player> session <N|latest> page <P>
```

`latest`, `last`, and `l` resolve to the player's newest stored session.

By default, detail view groups violations into time buckets. The bucket size comes from `database.history.group-interval-ms`. Use detailed mode to see one row per violation:

```text
/grim history <player> session 42 --detailed
/grim history <player> session latest -d
```

Verbose text is always available on hover where the platform supports hover text. Use `--verbose` or `-v` to inline verbose text into the chat output:

```text
/grim history <player> session 42 --detailed --verbose
/grim history <player> session latest -d -v
```

### Filters

The current command supports regex filters on every list and detail shape:

```text
/grim history <player> --name <regex>
/grim history <player> --match <regex>
/grim history <player> --grep <regex>
/grim history <player> session latest --name <regex> --match <regex>
```

- `--name <regex>` matches the check display name.
- `--match <regex>` matches the verbose string.
- `--grep <regex>` matches either the check display name or verbose string.

Filters are case-insensitive. Combining filters narrows results with AND behavior. On the session list, a filtered page keeps only sessions on that visible page that have at least one matching violation.

---

## Migration And Copy Commands

Migration and copy are separate admin commands with separate permissions.

```text
/grim history migrate [--delete]                         # grim.history.migrate
/grim history copy <src-backend-id> <dst-backend-id> [--delete]  # grim.history.copy
```

`migrate` imports legacy v0 `grim_history_*` history into the current v1 layout. It detects the old source from legacy `history.database.*` config or the old `violations.sqlite` location. The current migration command needs a SQLite backend in routing, because the v0 migrator writes through the SQLite import path. `--delete` drops the old v0 tables after a successful migration.

`copy` copies current v1 history from one configured backend id to another configured backend id. Source and destination are resolved from the active routing. `--delete` wipes the source backend after the copy completes.

> [!CAUTION]
> Running `copy` twice into the same destination can duplicate violation rows. Sessions are keyed by session id, but violation rows receive destination-local ids.

---

## Where The Data Lives

History uses two datastore categories:

- `session`
- `violation`

The default routing sends both to `sqlite`. For shared network history, route both categories to the same networked backend:

```yaml
database:
  routing:
    violation: mysql
    session: mysql
    player-identity: mysql
    setting: sqlite
    blob: none
```

Player-name tab completion uses the `player-identity` category. If player identity is routed to `none`, history lookup by exact platform-known names can still work, but stored offline-name completion is unavailable.

Relational backends use these default table names:

- `grim_meta`
- `grim_checks`
- `grim_players`
- `grim_sessions`
- `grim_violations`
- `grim_settings`

MongoDB uses the same names as collection names. Redis uses them as key namespace segments.

### Stable Keys And Local Check IDs

Each check has a stable key such as `grim.reach` or `grim.timer.tick`. Backends also assign local numeric check ids in their check catalog.

Do not raw-copy violation rows between two independent databases unless you also preserve and remap the check catalog. A local check id from one database may point to a different check in another database. Use `/grim history copy <src> <dst>` so the copy path resolves stable keys and writes the destination's local ids correctly.

---

## SQLite Portability

The current SQLite schema is portable across supported Minecraft server versions. A `history.v1.db` file can be moved with the server or restored onto a newer supported server without a Grim schema rewrite.

Grim chooses the SQLite writer dialect at backend initialization from the live SQLite engine version. Older SQLite engines use the legacy two-statement upsert path; newer engines use modern upserts. Both produce the same row state.

---

## Retention

`database.yml` contains retention rules for `session`, `violation`, `player-identity`, `setting`, and `blob`.

```yaml
database:
  retention:
    session:
      enabled: true
      max-age-days: 90
    violation:
      enabled: true
      max-age-days: 365
    player-identity:
      enabled: false
    setting:
      enabled: false
    blob:
      enabled: true
      max-age-days: 30
```

In the current public plugin wiring, the retention sweeper exists in the storage layer but is not scheduled by Grim, so these rules should not be treated as automatic pruning today. The sweeper implementation only applies session and violation retention; player identity and setting retention are parsed but skipped.

---

## Output Customization

All `/grim history` chat text comes from `messages.yml` under the `grim-history-*` keys. The detailed violation row template can include `%description%`; the default output keeps descriptions on hover to avoid wide chat rows.

Relevant `database.yml` display settings:

- `database.history.entries-per-page` controls list rows and detail rows per page.
- `database.history.group-interval-ms` controls grouped violation bucket size.
- `database.server-name` is stamped on new sessions and displayed in history output.
