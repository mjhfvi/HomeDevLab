# Prowlarr

## Create DB

```txt
prowlarr
```

## PostgreSQL Environment Variables

```env
  # External PostgreSQL: Host Upstream default: empty (SQLite).
  # PROWLARR__POSTGRES__HOST: "postgresql.database.svc"
  # External PostgreSQL: Port Upstream default: 5432.
  # PROWLARR__POSTGRES__PORT: "5432"
  # External PostgreSQL: User Upstream default: empty.
  # PROWLARR__POSTGRES__USER: ""
  # External PostgreSQL: Password Upstream default: empty.
  # Secret value: supply using envFrom or a mounted Secret, not plaintext values.
  # PROWLARR__POSTGRES__PASSWORD: ""
  # External PostgreSQL: MainDb Upstream default: prowlarr-main.
  # PROWLARR__POSTGRES__MAINDB: "prowlarr-main"
```

connect to DB

```txt
postgresql.database.svc.cluster.local
5432
postgres
get value from postgresql-credentials
```
