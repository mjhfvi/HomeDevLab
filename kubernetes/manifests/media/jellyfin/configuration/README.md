# Jellyfin

## DB Configuration

[databasexml](https://jellyfin.org/docs/general/administration/configuration/#databasexml)

## PostgreSQL Plugin

add postgresql plugin to jellyfin

[Jellyfin-Database-Providers-Postgres](https://github.com/BORNIOS/Jellyfin-Database-Providers-Postgres)

```txt
PostgreSQL Database Provider
https://raw.githubusercontent.com/BORNIOS/Jellyfin-Database-Providers-Postgres/main/manifest.json
```

connect to DB

```txt
postgresql.database.svc.cluster.local
5432
postgres
get value from postgresql-credentials
```

run Migration -> save configuration -> click on 'Activate PostgreSQL and restart Jellyfin' -> click on 'This will write database.xml and restart Jellyfin. Continue?'

Configuration -> 'Activate PostgreSQL and restart'

## Config database.xml

backup '/config/database.xml' file

## Plugins

[system.xml](./config.example/system.xml)
