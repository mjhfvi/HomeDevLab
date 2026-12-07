# k8s-debug-pod

## Debug an Existing Running Pod

[Advanced Debugging of Pods and Containers on Kubernetes](https://institute.sfeir.com/en/kubernetes-training/debugging-advanced-pods-containers-kubernetes/)

```bash
kubectl debug -it <pod-name> \
  --image=nicolaka/netshoot \
  --target=<target-container-name>
```

example:

```bash
kubectl debug <pod-name> -it \
  --copy-to=<pod-name>-debug \
  --share-processes \
  --image=ubuntu \
  --namespace media
```
