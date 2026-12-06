SRE Lab 2: Kubernetes Log Monitoring with Grafana Alloy, Loki & Grafana
Kubernetes Helm Grafana Loki Codespaces

A hands-on lab that builds a complete log-monitoring pipeline on a local Kubernetes cluster, entirely inside a GitHub Codespace. It takes about 15 minutes and needs nothing installed on your machine.

Table of contents
Architecture
Repository contents
Prerequisites
Quick start
Step-by-step walkthrough
Verify it works
Configuration highlights
Troubleshooting
Cleanup
Limitations and security notes
Architecture
discover and tail logs

push with labels
namespace, pod, container

LogQL queries

port-forward 3000

Kubernetes pods

Grafana Alloy

Loki

Grafana

You





Component	Role
k3d	Runs a lightweight k3s Kubernetes cluster in Docker
Grafana Alloy	Discovers pods, attaches clean labels and ships their logs
Loki	Stores and indexes the logs (single binary, filesystem storage)
Grafana	UI for searching and visualising logs
Repository contents
File	Purpose
alloy-values.yaml	Alloy pipeline: discover pods → relabel → tail logs → push to Loki
loki-values.yaml	Loki: 1 replica, no auth, tsdb schema v13, filesystem storage, port 3100
grafana-values.yaml	Grafana: 1 replica, admin credentials, no persistence, pre-set datasources
docs/	Screenshots used in this README
Prerequisites
A GitHub account with access to Codespaces
Docker, kubectl and helm (all available in a Codespace)
Quick start
Open the repo in a Codespace (Code → Codespaces → Create codespace on main), then run:

# 1. Create a single-node cluster (Traefik disabled)
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
k3d cluster create ai-devops-lab \
  --servers 1 --agents 0 \
  --k3s-arg "--disable=traefik@server:0"

# 2. Add the Helm repo and namespace
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
kubectl create namespace monitoring

# 3. Install the stack
helm upgrade --install alloy   grafana/alloy   -n monitoring -f alloy-values.yaml
helm upgrade --install loki    grafana/loki    -n monitoring -f loki-values.yaml --set loki.useTestSchema=false
kubectl rollout status statefulset/loki -n monitoring --timeout=300s
helm upgrade --install grafana grafana/grafana -n monitoring -f grafana-values.yaml

# 4. Open Grafana on port 3000
nohup kubectl port-forward -n monitoring deployment/grafana 3000:3000 > /tmp/grafana-pf.log 2>&1 &

Open port 3000 from the Codespaces Ports tab and sign in with admin / admin123.

Step-by-step walkthrough
1. Open the Codespace
Codespace

2. Create the cluster
Install k3d, then create the ai-devops-lab cluster and confirm the node is Ready with kubectl get nodes -o wide.

k3d cluster

3. Install Alloy and Loki
Each release should show STATUS: deployed.

Alloy and Loki install

4. Install Grafana and check services
After installing Grafana, kubectl get svc -n monitoring should list alloy, grafana and the loki* services.

Services and port-forward

5. Log in to Grafana
Grafana login

6. Choose the Loki datasource
Go to Explore and pick Loki.

Explore datasource picker

7. Query the logs
Run:

{namespace="monitoring"}

Logs and labels

Verify it works
helm list -n monitoring              # alloy, loki, grafana -> deployed
kubectl get pods,svc -n monitoring   # pods Running

In Grafana Explore you should see a Logs volume chart and log lines. The Fields panel lists the labels Alloy added: namespace, pod, container, job, instance, service_name and detected_level.

Configuration highlights
Alloy converts raw Kubernetes metadata (__meta_kubernetes_*) into queryable Loki labels, so you can filter with {namespace="monitoring"} or {pod="loki-0"}.
Loki is reached by Grafana directly at http://loki.monitoring.svc.cluster.local:3100, bypassing loki-gateway.
Grafana pre-registers Prometheus, Loki and Tempo datasources on boot.
Troubleshooting
Symptom	What to try
Pods not Running	kubectl describe pod <name> -n monitoring
Loki install times out	kubectl rollout status statefulset/loki -n monitoring and check events
Grafana won't load	Check the port-forward: cat /tmp/grafana-pf.log; restart the command from step 4
No logs in Explore	Widen the time range; confirm the Alloy pod is running; check the Loki datasource URL
Helm says chart is deprecated	Expected warning for grafana/grafana; the lab still works
Cleanup
pkill -f "kubectl port-forward"
k3d cluster delete ai-devops-lab

Limitations and security notes
admin / admin123 is for this throw-away lab only. Never reuse it.
Persistence is disabled: logs and Grafana settings are lost when pods restart.
Prometheus and Tempo datasources are configured, but only Alloy, Loki and Grafana are installed here, so they return no data.
Loki runs with auth_enabled: false and no TLS. Do not expose it publicly.
