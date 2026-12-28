# csi-driver-nfs

## check status

```bash
kubectl --namespace=storage get pods --selector="app.kubernetes.io/instance=csi-driver-nfs" --watch
```

## Install Storage Class

```bash
kubectl -f storageClasses.yaml apply
```

## Set Default with cli

```bash
kubectl patch storageclass <new-default-storageclass-name> -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

## Remove Default with cli

```bash
kubectl patch storageclass <old-default-storageclass-name> -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"false"}}}'
```

## Provision Volume with PersistentVolumeClaim

```bash
kubectl -f PersistentVolumeClaim.yaml apply
```
