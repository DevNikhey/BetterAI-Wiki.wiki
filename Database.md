# Database Setup

BetterAI supports database storage for persistent detection logs and player flag counts. This is optional — without a database, data is stored in per-player YAML files.

---

## Supported Databases

| Database | Best For |
|---|---|
| **SQLite** | Small to medium servers, single-server setups, no external database needed |
| **MySQL** | Large servers, multi-server networks, shared databases |
| **MariaDB** | Same as MySQL — drop-in replacement |

---

## SQLite Setup (Easiest)

SQLite requires no external software. The database file is created automatically.

```yaml
Database:
  Enabled: true
  Type: SQLITE
  File: "betterai.db"
```

The database file will be created at `/plugins/BetterAI/betterai.db`.

---

## MySQL Setup

1. Create a database on your MySQL server:

```sql
CREATE DATABASE betterai;
```

2. Configure `settings.yml`:

```yaml
Database:
  Enabled: true
  Type: MYSQL
  Host: "localhost"
  Port: 3306
  Database: "betterai"
  Username: "your_username"
  Password: "your_password"
```

3. Restart your server.

---

## MariaDB Setup

Same as MySQL — just change the type:

```yaml
Database:
  Enabled: true
  Type: MARIADB
  Host: "localhost"
  Port: 3306
  Database: "betterai"
  Username: "your_username"
  Password: "your_password"
```

---

## Database Tables

BetterAI creates two tables automatically:

### `betterai_detections`

Logs every flagged message.

| Column | Type | Description |
|---|---|---|
| `id` | INTEGER | Auto-incrementing primary key |
| `uuid` | VARCHAR(36) | Player UUID |
| `player_name` | VARCHAR(16) | Player name |
| `message` | TEXT | The flagged message content |
| `detection_type` | VARCHAR(32) | Type of detection (e.g., MESSAGE, KEYWORD, URL, CAPS) |
| `detected_at` | TIMESTAMP | When the detection occurred |

### `betterai_player_flags`

Tracks the total flag count per player.

| Column | Type | Description |
|---|---|---|
| `uuid` | VARCHAR(36) | Player UUID (primary key) |
| `player_name` | VARCHAR(16) | Player name |
| `flags` | INTEGER | Total flag count |
| `last_updated` | TIMESTAMP | Last time the flag count was updated |

---

## Benefits of Using a Database

- **Persistent statistics** — Flag counts survive server restarts
- **All-time top offenders** — `/bai stats` shows top offenders from all time, not just current session
- **Detection history** — Full log of every flagged message
- **Cross-server support** — Share data across servers using MySQL/MariaDB

---

## Connection Pooling

BetterAI uses [HikariCP](https://github.com/brettwooldridge/HikariCP) for database connection pooling with a maximum of 5 connections, ensuring efficient and reliable database access without blocking the main server thread. All database writes are performed asynchronously.
