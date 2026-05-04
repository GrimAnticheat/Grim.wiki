# Database

Grim's datastore is used for violation history, play sessions, player identity, persistent player settings, and future blob-style records. The current public configuration is split into one routing file and one file per backend:

- `plugins/GrimAC/database.yml` decides whether the datastore is enabled and which backend each category uses.
- `plugins/GrimAC/databases/<backend-id>.yml` contains the connection settings for that backend.

By default, violation history, sessions, player identity, and settings route to `sqlite`; blobs route to `none`.

```yaml
database:
  enabled: true
  routing:
    violation: sqlite
    session: sqlite
    player-identity: sqlite
    setting: sqlite
    blob: none
```

Use `none` to disable persistence for one category. Use `memory` only when you intentionally want data to be lost on restart.

The built-in backend ids are:

- `sqlite` - embedded file backend. Default and recommended for one server.
- `mysql` - MySQL or MariaDB through Connector/J.
- `postgres` - PostgreSQL through the PostgreSQL JDBC driver.
- `mongo` - MongoDB sync driver.
- `redis` - Jedis-backed Redis storage. Not recommended as the primary history store unless Redis persistence is configured.
- `memory` - process-local storage for tests or intentionally ephemeral state.

> [!TIP]
> If you only run one server and do not already operate a database, stay on SQLite. The default file is `plugins/GrimAC/data/history.v1.db`.

---

## Drivers

Most Bukkit-family servers already provide SQLite and MySQL JDBC drivers. Fabric and NeoForge do not provide database drivers by default. PostgreSQL, MongoDB, and Redis drivers are not bundled by Minecraft servers and need a holder plugin/mod or another classpath source.

| Backend | Bukkit / Spigot / Paper | Fabric / NeoForge |
| --- | --- | --- |
| SQLite | Built in on supported Bukkit-family servers. Optional holder: [minecraft-sqlite-jdbc](https://modrinth.com/mod/minecraft-sqlite-jdbc). | Install [minecraft-sqlite-jdbc](https://modrinth.com/mod/minecraft-sqlite-jdbc). |
| MySQL / MariaDB | Built in on supported Bukkit-family servers. Optional holder: [minecraft-mysql-jdbc](https://modrinth.com/mod/minecraft-mysql-jdbc). | Install [minecraft-mysql-jdbc](https://modrinth.com/mod/minecraft-mysql-jdbc). |
| PostgreSQL | Install [minecraft-postgresql-jdbc](https://modrinth.com/mod/minecraft-postgresql-jdbc). | Install [minecraft-postgresql-jdbc](https://modrinth.com/mod/minecraft-postgresql-jdbc). |
| MongoDB | Install [minecraft-mongodb-driver](https://modrinth.com/mod/minecraft-mongodb-driver). | Install [minecraft-mongodb-driver](https://modrinth.com/mod/minecraft-mongodb-driver). |
| Redis | Install [minecraft-jedis](https://modrinth.com/mod/minecraft-jedis). | Install [minecraft-jedis](https://modrinth.com/mod/minecraft-jedis). |

Holder plugins are driver carriers. They are not Grim-specific, and other plugins can use the same drivers.

### SQLite Engine Selection

Grim probes `sqlite_version()` at backend startup and chooses the matching writer dialect:

- SQLite 3.24 or newer: single-statement `INSERT ... ON CONFLICT DO UPDATE`.
- Older SQLite engines: `INSERT OR IGNORE` plus `UPDATE` inside a transaction.

Both paths write the same schema. On Bukkit-family servers, Grim can also detect the `minecraft-sqlite-jdbc` holder and use it when the holder ships a newer SQLite engine than the server's bundled driver.

---

## Backend Files

Each backend file is namespaced by backend id. For example, MySQL settings live under `mysql:` in `databases/mysql.yml`, and SQLite settings live under `sqlite:` in `databases/sqlite.yml`.

### SQLite

```yaml
sqlite:
  path: "data/history.v1.db"
  journal-mode: WAL
  synchronous-mode: NORMAL
  busy-timeout-ms: 5000
  cache-pages: 10000
  batch-flush-cap: 256
```

SQLite is single-server storage. Networked setups should route categories to MySQL, PostgreSQL, MongoDB, or another shared backend instead of sharing a SQLite file across live servers.

### MySQL / MariaDB

```yaml
mysql:
  host: "localhost"
  port: 3306
  database: "grim"
  user: "root"
  password: ""
  extra-jdbc-params: ""
  batch-flush-cap: 256
  tables:
    meta: grim_meta
    checks: grim_checks
    players: grim_players
    sessions: grim_sessions
    violations: grim_violations
    settings: grim_settings
```

Grim adds `useSSL=false`, `allowPublicKeyRetrieval=true`, and `rewriteBatchedStatements=true` to the MySQL URL automatically. MariaDB is handled by the MySQL backend.

### PostgreSQL

```yaml
postgres:
  host: "localhost"
  port: 5432
  database: "grim"
  user: "postgres"
  password: ""
  extra-jdbc-params: ""
  batch-flush-cap: 256
  tables:
    meta: grim_meta
    checks: grim_checks
    players: grim_players
    sessions: grim_sessions
    violations: grim_violations
    settings: grim_settings
```

### MongoDB

```yaml
mongo:
  connection-string: "mongodb://localhost:27017"
  database: "grim"
  batch-flush-cap: 256
  tables:
    meta: grim_meta
    checks: grim_checks
    players: grim_players
    sessions: grim_sessions
    violations: grim_violations
    settings: grim_settings
```

The `tables` values are collection names for MongoDB.

### Redis

```yaml
redis:
  host: "localhost"
  port: 6379
  database: 0
  user: ""
  password: ""
  key-prefix: ""
  timeout-ms: 2000
  batch-flush-cap: 256
  warn-on-history: true
  tables:
    meta: grim_meta
    checks: grim_checks
    players: grim_players
    sessions: grim_sessions
    violations: grim_violations
    settings: grim_settings
```

> [!WARNING]
> Redis is primarily an in-memory store. If you route violation or session history to Redis, enable Redis persistence such as AOF, or history can disappear after a restart, flush, or eviction.

---

## Datastore Settings

`database.yml` also controls session reconstruction, the async write path, migration, name resolution, and `/grim history` paging:

```yaml
database:
  session:
    gap-ms: 600000
    scope-per-server: true
    heartbeat-interval-ms: 30000

  write-path:
    queue-capacity: 16384
    batch-size: 256
    flush-interval-ms: 1000
    warn-rate-ms: 10000
    shutdown-drain-timeout-ms: 5000
    wait-strategy: BLOCKING

  migration:
    skip: false
    max-duration-ms: 0

  name-resolution:
    chain: [local-cache, offline-mode-uuid]

  history:
    entries-per-page: 15
    group-interval-ms: 30000

  server-name: "Prison"
```

`write-path.queue-capacity` must be a positive power of two. Valid wait strategies are `BLOCKING`, `TIMEOUT_BLOCKING`, `SLEEPING`, `YIELDING`, and `BUSY_SPIN`.

`server-name` is display metadata stamped on new sessions and shown by `/grim history`; changing it does not rewrite old sessions.

---

## Failure Handling

If `database.enabled` is `false`, datastore services are skipped. Live anti-cheat checks still run, but violation history, `/grim history`, persisted player toggles, and datastore-backed identity lookup are unavailable.

If a configured backend cannot initialize, the current public plugin logs a severe datastore initialization failure and disables datastore services for that run. It does not silently fall back to `memory`; route a category to `memory` explicitly if you want ephemeral storage.

`/grim reload` rebuilds datastore routing from the current `database.yml` and `databases/*.yml`. During the teardown/rebuild window, writes can be dropped.

---

## Subsystems

Different parts of Grim use the datastore differently:

- [History](Database-History) - `/grim history`, violation records, sessions, migration, and copy commands.
- [Settings](Database-Settings) - persisted player toggles and internal key/value settings.

More information in the [readme](https://github.com/GrimAnticheat/Grim).
