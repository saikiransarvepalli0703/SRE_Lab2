# SRE Lab 2: Command Reference

Commands for building a log-monitoring stack (**Alloy → Loki → Grafana**) on a k3d Kubernetes cluster in a GitHub Codespace.

- [Part A: Commands used in the lab](#part-a-commands-used-in-the-lab)
- [Part B: Related commands](#part-b-related-commands)
- [Command and flag meanings](#command-and-flag-meanings)

---

## Part A: Commands used in the lab

Run these in order from the repo folder (`/workspaces/SRE_Lab2`).

### 1. Install k3d and create the cluster

```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash   # install k3d
k3d version                                                                    # confirm install
k3d cluster create ai-devops-lab \
  --servers 1 \
  --agents 0 \
  --k3s-arg "--disable=traefik@server:0"                                       # create cluster
kubectl get nodes -o wide                                                      # node should be Ready
```

### 2. Add the Helm repo and create the namespace

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
kubectl create namespace monitoring
```

### 3. Install Alloy

```bash
helm upgrade --install alloy grafana/alloy --namespace monitoring -f alloy-values.yaml
```

### 4. Install Loki

```bash
helm upgrade --install loki grafana/loki --namespace monitoring -f loki-values.yaml --set loki.useTestSchema=false
kubectl rollout status statefulset/loki -n monitoring --timeout=300s
```

### 5. Install Grafana

```bash
helm upgrade --install grafana grafana/grafana -n monitoring -f grafana-values.yaml
```

### 6. Verify the install

```bash
helm list -n monitoring
kubectl get pods,svc -n monitoring
kubectl get svc -n monitoring
```

### 7. Open Grafana

```bash
nohup kubectl port-forward -n monitoring deployment/grafana 3000:3000 > /tmp/grafana-pf.log 2>&1 &
```

Then open port **3000** in the Codespaces **Ports** tab. Login: `admin` / `admin123` (from `grafana-values.yaml`, lab only).

### 8. Query logs in Grafana (Explore → Loki)

```logql
{namespace="monitoring"}
```

---

## Part B: Related commands

### Cluster (k3d)

```bash
k3d cluster list                         # list clusters
k3d cluster stop ai-devops-lab           # stop the cluster
k3d cluster start ai-devops-lab          # start it again
k3d cluster delete ai-devops-lab         # delete the cluster (full cleanup)
kubectl cluster-info                     # API server address
kubectl config current-context           # which cluster kubectl talks to
```

### Helm

```bash
helm list -A                                     # releases in all namespaces
helm status loki -n monitoring                   # release status
helm get values grafana -n monitoring            # values the release is using
helm search repo grafana/loki                    # find chart versions
helm upgrade --install loki grafana/loki -n monitoring -f loki-values.yaml   # apply values changes
helm rollback loki 1 -n monitoring               # roll back to revision 1
helm uninstall alloy -n monitoring               # remove a release
helm template alloy grafana/alloy -f alloy-values.yaml   # preview rendered YAML
```

### Pods, services and logs

```bash
kubectl get pods -n monitoring -w                         # watch pods start
kubectl get all -n monitoring                             # everything in the namespace
kubectl describe pod <pod-name> -n monitoring             # events and errors
kubectl logs -n monitoring statefulset/loki               # Loki logs
kubectl logs -n monitoring -l app.kubernetes.io/name=alloy --tail=50   # Alloy logs
kubectl logs -n monitoring deployment/grafana             # Grafana logs
kubectl get events -n monitoring --sort-by=.lastTimestamp # recent events
kubectl rollout restart deployment/grafana -n monitoring  # restart Grafana
kubectl top pods -n monitoring                            # CPU/memory (needs metrics-server)
```

### Port-forward management

```bash
kubectl port-forward -n monitoring svc/grafana 3000:80    # forward via the service instead
cat /tmp/grafana-pf.log                                   # port-forward output
jobs                                                      # background jobs in this shell
ps aux | grep "port-forward"                              # find the process
pkill -f "kubectl port-forward"                           # stop all port-forwards
```

### Check Loki directly

```bash
kubectl port-forward -n monitoring svc/loki 3100:3100 &
curl http://localhost:3100/ready                          # should print "ready"
curl http://localhost:3100/loki/api/v1/labels             # labels Alloy has sent
```

### Useful LogQL queries (Grafana Explore)

```logql
{namespace="monitoring"}                          # all logs in a namespace
{namespace="monitoring", pod=~"loki.*"}           # pods matching a pattern
{namespace="monitoring"} |= "error"               # lines containing "error"
{namespace="monitoring"} != "canary"              # exclude lines containing "canary"
sum by (pod) (count_over_time({namespace="monitoring"}[5m]))   # log count per pod
```

### Cleanup

```bash
pkill -f "kubectl port-forward"
helm uninstall grafana loki alloy -n monitoring
kubectl delete namespace monitoring
k3d cluster delete ai-devops-lab
```

---

## Command and flag meanings

| Command / flag | Meaning |
|----------------|---------|
| `k3d cluster create` | Creates a k3s Kubernetes cluster inside Docker |
| `--servers 1 --agents 0` | One control-plane node, no extra worker nodes |
| `--k3s-arg "--disable=traefik@server:0"` | Turns off the built-in Traefik ingress on the server node |
| `kubectl get nodes -o wide` | Lists nodes with IP, OS and runtime details |
| `helm repo add / update` | Registers the Grafana chart repo and refreshes its index |
| `helm upgrade --install` | Installs the release if missing, upgrades it if present |
| `-n` / `--namespace monitoring` | Targets the `monitoring` namespace |
| `-f <file>` | Uses a values file to configure the chart |
| `--set loki.useTestSchema=false` | Overrides one value on the command line |
| `kubectl rollout status ... --timeout=300s` | Waits up to 5 minutes for the StatefulSet to be ready |
| `nohup ... > file 2>&1 &` | Runs in the background, survives terminal close, saves output to a file |
| `port-forward ... 3000:3000` | Maps local port 3000 to port 3000 on the Grafana pod |

## Notes

- `admin123` is a lab-only password. Do not reuse it.
- Persistence is disabled, so logs are lost when pods restart.
- Prometheus and Tempo datasources are configured in Grafana but not installed here.
