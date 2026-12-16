# Minimus Docker Images

Minimus is a solution for building secure, optimized Docker containers

[minimus hub](https://images.minimus.io/)

Build with latest base image updates

```bash
docker build --pull -t myapp:1.0 .
```

Run with additional runtime restrictions

```bash
docker run -d \
  --name secure-app \
  --read-only \
  --user 65532:65532 \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  --pids-limit 100 \
  --memory 512m \
  --cpus 1 \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  -p 3000:3000 \
  secure-app:latest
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
