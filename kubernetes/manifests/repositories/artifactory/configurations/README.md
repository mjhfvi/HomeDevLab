# Artifactory

## Artifactory requires a Master Key and a Join Key

Create Mater Key

```bash
export JOIN_KEY=$(openssl rand -hex 32)
kubectl --namespace git create secret generic artifactory-mandatory-keys --from-literal=join-key=${JOIN_KEY} --from-literal=master-key=${JOIN_KEY}
```

for automation use the secret file "artifactory-mandatory-keys.yaml"

Reference the secret name in helm values

```bash
--set global.joinKeySecretName=artifactory-mandatory-keys
```

## Starting with chart version 107.161.x, the chart no longer auto-generates the nginx TLS certificate by default

[Source](https://docs.jfrog.com/installation/docs/establish-tls-in-artifactory-and-jfrog-platform#generate-certs)

Generate a private key.

```bash
openssl genrsa -out tls.key 2048
```

Generate a certificate signing request (CSR).

```bash
openssl req -new -key tls.key -out tls.csr -subj "/CN=artifactory.example.com"
```

Self-sign the CSR to produce the certificate.

```bash
openssl x509 -req -in tls.csr -sha256 -days 365 -signkey tls.key -CAcreateserial -out tls.crt
```

Create the Kubernetes secret from the certificate and key, using the same secret name referenced by nginx.tlsSecretName

```bash
kubectl create secret tls nginx-tls-secret --cert=tls.crt --key=tls.key --namespace git
```

Verify the certificate and secret.

```bash
openssl x509 -in tls.crt -noout -subject -dates
kubectl get secret nginx-tls-secret --namespace git
```

## Get the Artifactory URL by running these commands

NOTE: It may take a few minutes for the LoadBalancer Hostname to be available.
      You can watch the status of the service by running 'kubectl get svc --namespace git -w artifactory-artifactory-nginx'
export SERVICE_HOSTNAME=$(kubectl get svc --namespace git artifactory-artifactory-nginx -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo http://$SERVICE_HOSTNAME/

## Open Artifactory in your browser

Default credential for Artifactory:
user: admin
password: password

docker registry

```bash
https://null/artifactory/api/docker/docker-docker
```

```bash
docker login localhost:60000
```

```bash
{
  "auths": {
    "localhost:60000": {
      "auth": "",
      "email": "youremail@email.com"
    }
  }
}
```
