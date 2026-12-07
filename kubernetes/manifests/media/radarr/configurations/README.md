# Radarr

## Create DB

```txt
radarr
radarr-log
```

## PostgreSQL Environment Variables

```env
  # External PostgreSQL: Host Upstream default: empty (SQLite).
  # RADARR__POSTGRES__HOST: "postgresql.database.svc"
  # External PostgreSQL: Port Upstream default: 5432.
  # RADARR__POSTGRES__PORT: "5432"
  # External PostgreSQL: User Upstream default: empty.
  # RADARR__POSTGRES__USER: ""
  # External PostgreSQL: Password Upstream default: empty.
  # Secret value: supply using envFrom or a mounted Secret, not plaintext values.
  # RADARR__POSTGRES__PASSWORD: ""
```

connect to DB

```txt
postgresql.database.svc.cluster.local
5432
postgres
get value from postgresql-credentials
```
