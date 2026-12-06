SRE_Lab
Hands-on SRE lab: run Prometheus and Grafana on a local k3d (k3s in Docker) Kubernetes cluster, inside a GitHub Codespace. No cloud account needed.

Architecture
GitHub Codespace
 └── Docker
      └── k3d cluster: ai-devops-lab (1 server, 0 agents, Traefik disabled)
           └── namespace: monitoring
                ├── Prometheus  (prometheus-server.monitoring.svc.cluster.local)
                └── Grafana     (port-forward → localhost:3000)

Grafana reads from Prometheus over the in-cluster DNS name above.

Repository contents
File	Purpose
README.md	This guide
prometheus-values.yaml	Helm values for the Prometheus chart
grafana-values.yaml	Helm values for the Grafana chart (includes the provisioned Prometheus data source)
Prerequisites
A GitHub account with access to this repo
A GitHub Codespace (Docker, kubectl and helm are available in it)
Quick start
Run everything from the repo root (/workspaces/SRE_Lab).

1. Install k3d
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
k3d version

2. Create the cluster
k3d cluster create ai-devops-lab \
  --servers 1 \
  --agents 0 \
  --k3s-arg "--disable=traefik@server:0"

kubectl get nodes -o wide

Expected: node k3d-ai-devops-lab-server-0 is Ready.

3. Add Helm repositories
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

4. Create the namespace
kubectl create namespace monitoring

5. Install Prometheus
helm upgrade --install prometheus prometheus-community/prometheus \
  --namespace monitoring \
  -f prometheus-values.yaml

Verify the in-cluster URL:

kubectl get svc prometheus-server -n monitoring \
  -o jsonpath='http://{.metadata.name}.{.metadata.namespace}.svc.cluster.local{"\n"}'

6. Install Grafana
helm upgrade --install grafana grafana/grafana \
  --namespace monitoring \
  -f grafana-values.yaml

7. Get the Grafana admin password
kubectl get secret --namespace monitoring grafana \
  -o jsonpath="{.data.admin-password}" | base64 --decode ; echo

Username: admin

8. Open Grafana
kubectl port-forward -n monitoring deployment/grafana 3000:3000

In VS Code open the Ports tab, click the browser link for port 3000, and log in.

9. Verify
Connections → Data sources → Prometheus shows a Provisioned data source with URL http://prometheus-server.monitoring.svc.cluster.local.
Explore → Prometheus, switch to Code, run up. Series with value 1 are healthy targets.
Drilldown → Metrics lists all collected metrics.
Troubleshooting
Symptom	Fix
open .../prometheus-values.yaml: no such file or directory	Wrong path. Use -f prometheus-values.yaml from the repo root, or /workspaces/SRE_Lab/...
Grafana page won't load	Re-run the port-forward command and reopen port 3000 from the Ports tab
Data source is read-only in the UI	It is provisioned; edit grafana-values.yaml and re-run helm upgrade --install grafana ...
Metrics disappear after a pod restart	Persistence is disabled in this lab; enable it in the values file if needed
this chart is deprecated warning (Grafana)	Expected; the install still succeeds
Cluster missing after Codespace rebuild	Repeat steps 2–8
Cleanup
k3d cluster delete ai-devops-lab

Next steps
Import a Kubernetes dashboard into Grafana
Add an alert rule on up == 0
Enable persistent volumes for Prometheus
