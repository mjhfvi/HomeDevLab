# My Work Projects

## Folder "docker_nginx_compiler_windows" is a dockerize build of Nginx Compiler for windows

containerized project: build nginx binary file for windows 64 bit
all the visual studio build tools for windows 64 bit are build in the docker image

## Folder "iac_db_project" with a python job interview project build with jenkins and kubernetes

my python demo project, view edit DB application based on flask, with jenkins and kubernetes

### root folder have a pre-commit file, to increase the code quality and code security

**Security Information [SECURITY](https://github.com/mjhfvi/DevSecLab/blob/main/SECURITY.md)**

helm plugin install <https://github.com/jkroepke/helm-secrets> --verify=false

## Allocated Resources

kubectl describe nodes | grep -A 6 "Allocated resources"

kubectl get pods -A --field-selector=status.phase!=Succeeded,status.phase!=Failed -o json | jq '
  [ .items[].spec.containers[] | {
      req: (.resources.requests.cpu // "0"),
      lim: (.resources.limits.cpu // "0")
  } ] as $c |
  def to_m:
    if endswith("m") then rtrimstr("m") | tonumber
    elif . == "0" then 0
    else (tonumber * 1000) end;
  {
    total_cpu_requests_m: ($c | map(.req | to_m) | add),
    total_cpu_limits_m:   ($c | map(.lim | to_m) | add)
  }'

kubectl top nodes
kubectl top pods -A
kubectl describe node minikube

## Get Resources not Allocated

kubectl get pods -A --field-selector=status.phase!=Succeeded,status.phase!=Failed -o json | jq -r '
  ["NAMESPACE", "POD", "CONTAINER", "CPU_REQ", "CPU_LIM"],
  (.items[] | .metadata.namespace as $ns | .metadata.name as $pod |
   .spec.containers[] |
   select(.resources.requests.cpu == null or .resources.limits.cpu == null) |
   [$ns, $pod, .name, (.resources.requests.cpu // "NONE"), (.resources.limits.cpu // "NONE")]
  ) | @tsv' | column -t
