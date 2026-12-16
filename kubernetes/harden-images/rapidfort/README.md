# Rapidfort Docker Images

RapidFort is a solution for building secure, optimized Docker containers

[rapidfort hub](https://hub.rapidfort.com/repositories)

Build with latest base image updates

```bash
docker build --pull -t myapp:1.0 .
```

Run with additional runtime restrictions

```bash
docker run -d \
  --name secure-app \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  --cap-drop=ALL \
  --security-opt=no-new-privileges:true \
  --memory=512m \
  --cpus=1 \
  -p 8080:8080 \
  myapp:latest
```

Generate SBOM

```bash
syft myapp:1.0 -o cyclonedx-json > sbom.json
```

Scan image

```bash
trivy image \
  --severity HIGH,CRITICAL \
  --exit-code 1 \
  myapp:1.0
```

Check image configuration

```bash
docker inspect myapp:1.0
```
