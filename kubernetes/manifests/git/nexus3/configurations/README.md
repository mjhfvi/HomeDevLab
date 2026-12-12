# Nexus3

## Set Password in Secret

halm value:

```bash
rootPassword:
  # -- (string) Name of the secret containing the root password.
  secret: ""
  # -- Key in the secret containing the root password.
  key: password
```

## Get password

```bash
cat /nexus-data/admin.password
```

## Setup Repositories

setup Docker repository

## Setup caches container images pulled from an upstream registry

[Source:](https://help.sonatype.com/en/proxy-repository-for-docker.html)
