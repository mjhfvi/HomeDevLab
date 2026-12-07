# Seerr

## Create DB

```txt
seerr
```

## PostgreSQL Environment Variables

```env
  # Database engine; postgres is external Upstream default: sqlite.
  DB_TYPE: "postgres"
  # External PostgreSQL hostname Upstream default: localhost (driver default).
  DB_HOST: "postgresql.database.svc"
  # External PostgreSQL TCP port Upstream default: 5432.
  DB_PORT: "5432"
  # Secret value: supply using envFrom or a mounted Secret, not plaintext values.
  DB_USER: "postgres"
  # External database password from Secret Upstream default: unset.
  # Secret value: supply using envFrom or a mounted Secret, not plaintext values.
  DB_PASS: "fIR6OQvsBW_:h=*v"
  # Database name Upstream default: seerr.
  DB_NAME: "seerr"
```

connect to DB

```txt
postgresql.database.svc.cluster.local
5432
postgres
get value from postgresql-credentials
```
