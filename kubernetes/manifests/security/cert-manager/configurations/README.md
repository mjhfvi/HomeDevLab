# Cert Manager

[Source:](https://www.qcecuring.com/blog/cert-manager-complete-setup-guide)
[Tutorials](https://cert-manager.io/v1.14-docs/tutorials/)

## Install Helm Chart

helm repo add cert-manager <https://charts.jetstack.io>
helm repo update
helm install cert-manager cert-manager/cert-manager --namespace infrastructure -f values.yaml

### Check CRDs are installed

```bash
kubectl get crd | grep cert-manager
```

### Test with cmctl (cert-manager CLI)

Install: <https://cert-manager.io/docs/reference/cmctl/>

```bash
cmctl check api
```

## Troubleshooting

### Step 1: Check Certificate status

```bash
kubectl describe certificate api-tls -n production
```

#### Look at Events and Conditions

### Step 2: Check CertificateRequest

```bash
kubectl get certificaterequest -n production
kubectl describe certificaterequest api-tls-xxxxx -n production
```

### Step 3: For ACME issuers, check Order

```bash
kubectl get orders -n production
kubectl describe order api-tls-xxxxx -n production
```

### Step 4: Check Challenge (if Order is pending)

```bash
kubectl get challenges -n production
kubectl describe challenge api-tls-xxxxx -n production
```

### HTTP-01 Challenge Failing

#### Check if the solver pod is running

```bash
kubectl get pods -n cert-manager -l acme.cert-manager.io/http01-solver=true
```

### Check if the temporary ingress was created

```bash
kubectl get ingress -A | grep cm-acme
```

### Test the challenge URL manually (from outside the cluster)

```bash
curl -v <http://api.example.com/.well-known/acme-challenge/test-token>
```

#### Common fixes

 1. Wrong ingressClassName in the solver config
 2. Firewall blocking port 80 from Let's Encrypt
 3. DNS not pointing to the cluster's ingress IP
 4. Ingress controller not routing /.well-known paths

### DNS-01 Challenge Failing

#### Check cert-manager controller logs

```bash
kubectl logs -n cert-manager deployment/cert-manager -f | grep -i "dns\|challenge\|error"
```

### Common errors

 "failed to determine Route53 hosted zone ID" → IAM permissions
 "Timeout" → DNS propagation delay
 "Forbidden" → API token lacks zone edit permissions

### Verify DNS propagation manually

```bash
dig -t TXT _acme-challenge.api.example.com @8.8.8.8
```
