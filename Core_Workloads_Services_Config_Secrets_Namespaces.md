Previous reply looped into an endless repetition of `kubectl apply --prune --prune-whitelist=...` entries and never finished — that was the broken output.

Here is the clean combined Kubernetes reference (command — what it does).

**Core / Workloads / Services / Config / Secrets / Namespaces**
`kubectl get pods` — list pods; `-o wide` / `-o yaml` / `-o json` / `-w` / `--all-namespaces` / `--selector=` / `--field-selector=` / `--show-labels` / `--show-kind`
`kubectl get nodes` — list nodes; `-o wide` / `--selector=` / `--show-labels`
`kubectl get svc` — services; `get ingress` / `get endpoints` / `get networkpolicies` / `get daemonsets` / `get statefulsets` / `get replicasets` / `get jobs` / `get cronjobs` / `get hpa` / `get vpa` / `get pdb`
`kubectl get deployment <name>` / `get configmap` / `get secret` / `get namespace` / `get pvc` / `get pv` / `get sc` / `get serviceaccount`
`kubectl describe pod <name>` / `describe node` / `describe svc` / `describe deployment` / `describe ingress` / `describe pvc` / `describe pv` / `describe sc` / `describe configmap` / `describe secret` / `describe namespace` / `describe event` / `describe role` / `describe rolebinding` / `describe clusterrole` / `describe clusterrolebinding`
`kubectl apply -f file.yaml` — apply manifest; `-k <dir>` (kustomize); `--dry-run=client` / `--dry-run=server`; `--server-side`; `--force-conflicts`; `--prune -l app=web`; `-f https://...`
`kubectl apply --prune -l app=web -f file.yaml` — apply + remove resources not in manifest
`kubectl delete -f file.yaml` — delete by manifest; `--ignore-not-found`; `--grace-period=0 --force`; `--cascade=foreground/background/orphan`; `--selector=`; `--namespace=`; `--all`; `--wait=false`; `--timeout=30s`
`kubectl delete pods --all -n <ns>` / `delete deployment <name>` / `delete svc <name>` / `delete configmap <name>` / `delete secret <name>` / `delete namespace <name>`
`kubectl create deployment <name> --image=<img> --replicas=3`
`kubectl create service clusterip <name> --tcp=80:8080` / `nodeport` / `loadbalancer`
`kubectl create configmap <name> --from-file=<f> --from-literal=k=v`
`kubectl create secret generic <name> --from-file=<f> --from-literal=k=v` / `tls` / `docker-registry`
`kubectl create namespace <name>` / `job <name> --image=<img>` / `cronjob <name> --schedule="*/5 * * * *"` / `ingress <name> --rule="host/path=svc:port"`
`kubectl create role <name> --verb=get,list --resource=pods` / `rolebinding` / `clusterrole` / `clusterrolebinding`
`kubectl create serviceaccount <name> -n <ns>` / `token <sa> -n <ns> --duration=1h`
`kubectl create persistentvolumeclaim <name> --access-modes=ReadWriteOnce --resources=requests.storage=10Gi`
`kubectl edit deployment <name>` / `edit svc` / `edit configmap` / `edit secret` / `edit ingress` / `edit namespace` / `edit node`
`kubectl patch deployment <name> --type='merge' -p '{"spec":{"replicas":5}}'` / `patch node <node>`
`kubectl replace -f file.yaml --force`
`kubectl scale deployment/<name> --replicas=5` / `scale statefulset/<name> --replicas=3`
`kubectl rollout status deployment/<name> --timeout=120s` / `rollout history --revision=2` / `rollout undo --to-revision=1` / `rollout restart` / `rollout pause` / `rollout resume`
`kubectl expose deployment <name> --port=80 --target-port=8080 --type=LoadBalancer`
`kubectl run <name> --image=<img> --restart=Never --rm -it -- /bin/sh`

**State / Context / Config / Auth**
`kubectl config current-context` / `get-contexts` / `use-context <name>` / `set-context <name> --cluster=... --user=... --namespace=<ns>` / `rename-context <old> <new>` / `delete-context <name>` / `unset current-context` / `view --minify` / `view --raw`
`kubectl cluster-info` / `cluster-info dump --output-directory=/tmp/cluster-info`
`kubectl version`
`kubectl auth can-i get pods --as=system:serviceaccount:default:my-sa -n <ns>` / `create deployments` / `delete pods`
`kubectl create token <serviceaccount> -n <ns> --duration=1h`

**Debug / Troubleshoot / Maintenance**
`kubectl logs <pod> -n <ns> --tail=50 --follow --timestamps --since=30m --previous -c <container>` / `logs --selector=app=web` / `logs -l app=web --all-containers --prefix`
`kubectl exec -it <pod> -c <container> -n <ns> -- /bin/bash` / `exec <pod> -- env`
`kubectl cp <pod>:<path> <local> -c <container> -n <ns>` / `cp <local> <pod>:<path>`
`kubectl port-forward <pod> <local>:<remote> -n <ns>` / `port-forward svc/<svc>` / `proxy --port=8001`
`kubectl top nodes` / `top pods -n <ns> --containers` / `top pods --selector=app=web`
`kubectl df-pv` / `df-pvc` (plugin)
`kubectl get events --all-namespaces --sort-by='.lastTimestamp'` / `get events --field-selector reason=FailedScheduling` / `get events --field-selector type=Warning` / `get events -n <ns> --watch`
`kubectl describe event <name>`
`kubectl get cs` (component status, deprecated)
`kubectl cordon <node>` / `uncordon <node>` / `drain <node> --ignore-daemonsets --delete-emptydir-data --force --grace-period=30` / `drain --pod-selector='app!=critical'`
`kubectl taint nodes <node> key=value:NoSchedule` / `taint ...:NoSchedule-`
`kubectl label nodes <node> env=prod` / `label nodes <node> env-`
`kubectl annotate pods <pod> description="web"` / `annotate ... description-`
`kubectl wait --for=condition=Ready pod/<name> --timeout=30s` / `wait --for=delete` / `wait --for=jsonpath='{.status.phase}'=Running`
`kubectl diff -f file.yaml` / `diff -k <dir>`
`kubectl explain pod --recursive` / `explain deployment.spec.template.spec.containers`
`kubectl api-resources` / `api-resources --namespaced=true --verbs=list,get` / `api-versions`
`kubectl get pods -o custom-columns=NAME:.metadata.name,READY:.status.containerStatuses[*].ready` / `-o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.phase}{"\n"}{end}'`
`kubectl get nodes -o jsonpath='{.items[*].metadata.name}'`

**Autoscaling / Metrics / Storage / Network / RBAC**
`kubectl autoscale deployment/<name> --min=2 --max=10 --cpu-percent=70`
`kubectl get hpa` / `get vpa` / `get pdb`
`kubectl get persistentvolumeclaims -n <ns>` / `get persistentvolumes` / `get storageclasses`
`kubectl get serviceaccounts -n <ns>` / `get secrets -n <ns>` / `get configmaps -n <ns>`
`kubectl get networkpolicies -n <ns>` / `get ingress --all-namespaces` / `get endpoints`
`kubectl create rolebinding <name> --role=<role> --user=<user> --serviceaccount=<ns>:<sa>`
`kubectl delete role <name>` / `delete rolebinding <name>` / `delete clusterrole <name>` / `delete clusterrolebinding <name>`
`kubectl get resourcequotas -n <ns>` / `get limitranges -n <ns>`

**Helm**
`helm install <release> <chart>` / `helm upgrade <release> <chart>` / `helm rollback <release> <rev>` / `helm list` / `helm repo add <name> <url>` / `helm repo update` / `helm repo remove <name>` / `helm search repo <term>` / `helm pull <chart>` / `helm template <release> <chart>` / `helm lint <chart>` / `helm package <chart>` / `helm dependency update <chart>` / `helm test <release>` / `helm history <release>` / `helm get values <release>` / `helm get manifest <release>` / `helm status <release>` / `helm delete <release>`

If you want this as a one-page printable table (command | category | one-line description) or with `kubectl apply --prune` syntax examples, say the word.
