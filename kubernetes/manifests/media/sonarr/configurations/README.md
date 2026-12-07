# Sonarr

## Create DB

```txt
sonarr
sonarr-log
```

## PostgreSQL Environment Variables

```env
  # External PostgreSQL: Host Upstream default: empty (SQLite).
  # SONARR__POSTGRES__HOST: "postgresql.database.svc"
  # External PostgreSQL: Port Upstream default: 5432.
  # SONARR__POSTGRES__PORT: "5432"
  # External PostgreSQL: User Upstream default: empty.
  # SONARR__POSTGRES__USER: ""
  # External PostgreSQL: Password Upstream default: empty.
  # Secret value: supply using envFrom or a mounted Secret, not plaintext values.
  # SONARR__POSTGRES__PASSWORD: ""
  # External PostgreSQL: MainDb Upstream default: sonarr-main.
  # SONARR__POSTGRES__MAINDB: "sonarr-main"
```

connect to DB

```txt
postgresql.database.svc.cluster.local
5432
postgres
get value from postgresql-credentials
```
