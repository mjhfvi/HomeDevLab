# Dependency-Track

## Create DB

- dtrack

## add Secret

```bash
kubectl apply -f database-kek-secret.yaml
```

## Start Service

needs the api and ui open

```bash
kubectl --namespace security port-forward svc/dependency-track-frontend 8080:8080
kubectl --namespace security port-forward svc/dependency-track-api-server 8081:8080
```

## Login and Change Password

## Create API Token

go to link
<http://localhost:8080/admin/accessManagement/teams>

click on your team or create a team
in 'API Keys' click add
