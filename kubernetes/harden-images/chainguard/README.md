# Chainguard Docker Images

Chainguard is a solution for building secure, optimized Docker containers

[chainguard hub](https://console.chainguard.dev/org/welcome/overview)

Build with latest base image updates

```bash
docker build --pull -t myapp:1.0 .
```

Run with additional runtime restrictions

```bash
docker run -d \
  --name myapp \
  --read-only \
  --cap-drop=ALL \
  --security-opt=no-new-privileges:true \
  --pids-limit=100 \
  --memory=512m \
  --cpus=1 \
  -p 8080:8080 \
  myapp:1.0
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
