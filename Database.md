# Database

Grim stores violation history, session metadata, player identity, and
configuration in a database. Out of the box, an in-memory backend is used —
data lives only as long as the server runs. For persistent history (so
`/grim history` keeps working across restarts) you switch the backend in
`database.yml` to one of the supported types.

The supported backends are:

- **InMemory** — default, no setup, lost on restart.
- **SQLite** — embedded file, no separate server. Recommended starting point.
- **MySQL / MariaDB** — networked relational, good when several Grim instances share history.
- **PostgreSQL** — networked relational, same use case as MySQL.
- **MongoDB** — document store; for setups that already run Mongo.
- **Redis** — KV store; only useful for high-throughput violation streams where loss of history on a Redis flush is acceptable.

> [!TIP]
> If you only need history for one server and don't already run a database,
> stay on **SQLite**. It needs no driver install on Bukkit/Spigot/Paper
> 1.13+, and the holder mod for older Bukkit / Fabric / Forge / NeoForge is a
> single drop-in jar. See the table below.

---

## Drivers — what's already on the classpath, what you have to install

Most Bukkit-family servers ship the SQLite and MySQL JDBC drivers as part of
the server itself, so on those platforms Grim can use them directly with no
extra install. Postgres, Mongo, and Redis drivers are never bundled by any
server flavour, so those always need a holder plugin/mod. Fabric and
NeoForge ship no DB drivers at all — every backend except InMemory needs a
mod for those.

Each holder mod is a single universal jar that works on Spigot/Paper, Fabric,
Forge, and NeoForge from one file. Drop it next to Grim, install nothing
else.

| Backend     | Bukkit / Spigot / Paper                                                                                  | Fabric / NeoForge                                                                                       |
|-------------|----------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| SQLite      | Built in on **1.13+**. On 1.8–1.12, install [minecraft-sqlite-jdbc](https://modrinth.com/mod/minecraft-sqlite-jdbc).         | Install [minecraft-sqlite-jdbc](https://modrinth.com/mod/minecraft-sqlite-jdbc).                                            |
| MySQL       | Built in on **all supported versions** (CraftBukkit 1.4+).                                               | Install [minecraft-mysql-jdbc](https://modrinth.com/mod/minecraft-mysql-jdbc).                          |
| PostgreSQL  | Install [minecraft-postgresql-jdbc](https://modrinth.com/mod/minecraft-postgresql-jdbc).                 | Install [minecraft-postgresql-jdbc](https://modrinth.com/mod/minecraft-postgresql-jdbc).                |
| MongoDB     | Install [minecraft-mongodb-driver](https://modrinth.com/mod/minecraft-mongodb-driver).                   | Install [minecraft-mongodb-driver](https://modrinth.com/mod/minecraft-mongodb-driver).                  |
| Redis       | Install [minecraft-jedis](https://modrinth.com/mod/minecraft-jedis).                                     | Install [minecraft-jedis](https://modrinth.com/mod/minecraft-jedis).                                    |

> [!WARNING]
> On **Bukkit 1.8–1.12** the bundled SQLite is too old (engine 3.7.2–3.21)
> for the schema Grim uses. Grim will detect this at startup, log a
> diagnostic, and fall back to InMemory unless you install the
> [minecraft-sqlite-jdbc](https://modrinth.com/mod/minecraft-sqlite-jdbc) holder plugin.

> [!TIP]
> Holder plugins are completely Grim-agnostic — they're just shipping a
> standard JDBC / native driver as a Minecraft plugin/mod. Other plugins
> using the same drivers (Dynmap, LuckPerms, custom plugins) benefit from
> the same install.

### Minimum SQLite engine versions

For reference if you're running an older Bukkit fork or wondering whether
the bundled driver is recent enough:

| Server line              | Bundled SQLite engine | Works with Grim's schema? |
|--------------------------|-----------------------|----------------------------|
| CraftBukkit 1.8 – 1.10   | 3.7.2                 | No — install holder        |
| CraftBukkit 1.11         | 3.16.1                | No — install holder        |
| CraftBukkit 1.12         | 3.21.0.1              | No — install holder        |
| CraftBukkit 1.13.2+      | 3.25.2 or newer       | Yes                        |
| Paper 1.21.4+            | 3.47.0.0 or newer     | Yes                        |
| Paper master / 26.x      | 3.49.1.0+             | Yes                        |

The minimum engine Grim needs is **3.24.0** (the `INSERT … ON CONFLICT DO
UPDATE` upsert syntax). If you're on a server fork that strips the bundled
SQLite, the holder plugin always provides a current version.

---

## Picking and configuring a backend

Edit `plugins/GrimAC/database.yml` (created on first start). Each backend
has its own block. Whichever one you set as `enabled: true` becomes the
active backend at startup.

### SQLite (recommended for single-server setups)

```yaml
sqlite:
  enabled: true
  path: data.db                 # relative to plugins/GrimAC/
  journal-mode: WAL             # do not change unless you know why
  synchronous-mode: NORMAL
  busy-timeout-ms: 5000
```

No driver install needed on Paper / Spigot 1.13+. On Fabric, NeoForge, or
older Bukkit, install [minecraft-sqlite-jdbc](https://modrinth.com/mod/minecraft-sqlite-jdbc).

### MySQL / MariaDB

```yaml
mysql:
  enabled: true
  host: localhost
  port: 3306
  database: grim
  user: grim
  password: "your-password-here"
  extra-jdbc-params: ""         # appended to the JDBC URL
```

The driver's already on Paper/Spigot. The connection URL Grim builds
includes `useSSL=false`, `allowPublicKeyRetrieval=true`, and
`rewriteBatchedStatements=true` automatically — these three are required in
practice against a real MySQL 8 server. Append anything else (TLS overrides,
extra timeouts) via `extra-jdbc-params`.

MariaDB works through the same MySQL driver — no separate driver install.

### PostgreSQL

```yaml
postgres:
  enabled: true
  host: localhost
  port: 5432
  database: grim
  user: grim
  password: "your-password-here"
  extra-jdbc-params: ""
```

Useful additions in `extra-jdbc-params`: `sslmode=require`,
`reWriteBatchedInserts=true`, `ApplicationName=Grim`.

### MongoDB

```yaml
mongo:
  enabled: true
  connection-string: "mongodb://grim:password@localhost:27017/grim?authSource=admin"
  database: grim
```

Use the connection string for everything — replica set members, auth
source, read preference, etc. all go in there.

### Redis (Jedis)

```yaml
redis:
  enabled: true
  host: localhost
  port: 6379
  database: 0
  user: ""                      # Redis 6+ ACL username, leave blank if not used
  password: ""
  key-prefix: "grim:"           # namespacing inside the chosen db
  timeout-ms: 2000
  warn-on-history: true         # log a warning if you query history; not Redis's strong suit
```

> [!WARNING]
> Redis is appropriate for low-latency *write* of violation events but
> trades durability for throughput. If your Redis instance flushes or you
> hit a maxmemory eviction, history can be lost. Use one of the relational
> or document backends if durability matters.

---

## Verifying it worked

After restart, check `paper.log` (or your equivalent) for a line like:

```
[grim-datastore] SQLite engine 3.49.1 — using modern dialect
```

…or for non-SQLite backends, the connect message naming the host. If the
driver is missing on the classpath, you'll see:

```
[grim-datastore] driver class <com.mysql.cj.jdbc.Driver> not on classpath; falling back to InMemoryBackend
```

Install the relevant holder plugin from the table above and restart.

---

## Failure handling — current behaviour and roadmap

**Today:** if the active backend's driver isn't installed or the database
is unreachable at startup, Grim falls back to **InMemoryBackend** for every
storage category. History is then ephemeral until you fix the database and
restart. Operationally this is loud (logged at WARN) but doesn't take down
checks.

**Planned:**

- **Boot-time backend chains.** Configure each category as an ordered list
  of backends, e.g. `history: [mysql, sqlite, inmemory]`. At startup Grim
  walks the list and picks the first backend whose driver is on the
  classpath *and* can establish a connection. The choice is sticky for the
  rest of the server's run. Replaces today's hardcoded
  `→ InMemoryBackend` fallback with operator-controlled ordering.
- **Per-category isolation.** Different storage categories — history,
  settings, player identity, etc. — get their own backend chains. Failing
  one won't take the others down. Example: history on MySQL, settings on
  local SQLite. If MySQL is unreachable at boot, history falls through its
  own chain to SQLite or InMemory, while settings stays on its own
  SQLite. Checks keep running regardless of which backend is healthy.

> [!NOTE]
> Both planned items are **boot-time** resolution only. If a backend's
> connection drops mid-session, Grim logs the error and stops accepting
> writes for that category until a restart — it does **not** silently hot-
> failover, because that introduces a divergence problem (writes go to
> the secondary, primary recovers without those writes, reads become
> non-deterministic). Hot-failover with replay is a much bigger design
> project on its own.

Track these on the issue tracker if you want to see when they ship.

---

## Subsystems

Different parts of Grim use the database differently. See the dedicated
pages:

- [History](Database-History) — `/grim history`, violation records, sessions
- *Settings* — coming soon, parallel page covering the settings store
