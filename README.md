SRE Lab 2 – Log Monitoring with Grafana Alloy, Loki and Grafana on Kubernetes (k3d)

A hands-on lab that builds a small log-monitoring stack in a GitHub Codespace:

Kubernetes pods → Grafana Alloy (collects logs) → Loki (stores logs) → Grafana (search & visualise)

Repository contents
File	Purpose
alloy-values.yaml	Helm values for Grafana Alloy. Pipeline: discover pods → relabel (namespace, pod, container) → tail logs → push to Loki
loki-values.yaml	Helm values for Loki: single binary, 1 replica, filesystem storage, no auth, port 3100
grafana-values.yaml	Helm values for Grafana: 1 replica, admin credentials, no persistence, pre-configured datasources (Prometheus, Loki, Tempo)
README.md	This file
Prerequisites
A GitHub account and this repository (SRE_Lab2)
GitHub Codespaces (provides Docker, kubectl and helm)
Quick start
bash
# 1. Install k3d and create a single-node cluster (Traefik disabled)
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
k3d version
k3d cluster create ai-devops-lab \
  --servers 1 \
  --agents 0 \
  --k3s-arg "--disable=traefik@server:0"
kubectl get nodes -o wide

# 2. Add the Grafana Helm repo and create the namespace
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
kubectl create namespace monitoring

# 3. Install Alloy, Loki and Grafana
helm upgrade --install alloy grafana/alloy --namespace monitoring -f alloy-values.yaml
helm upgrade --install loki grafana/loki --namespace monitoring -f loki-values.yaml --set loki.useTestSchema=false
kubectl rollout status statefulset/loki -n monitoring --timeout=300s
helm upgrade --install grafana grafana/grafana -n monitoring -f grafana-values.yaml

# 4. Verify
helm list -n monitoring
kubectl get pods,svc -n monitoring

# 5. Expose Grafana
nohup kubectl port-forward -n monitoring deployment/grafana 3000:3000 > /tmp/grafana-pf.log 2>&1 &

Open the forwarded port 3000 from the Codespaces Ports tab and log in with admin / admin123.

Viewing logs
In Grafana go to Explore and choose the Loki datasource.
Run the query {namespace="monitoring"}.
You should see the Logs volume graph and log lines. The Fields panel lists the labels Alloy attached: container, pod, namespace, job, instance, service_name, detected_level.
Notes
admin123 is a lab-only credential. Never use it outside a throw-away lab.
Persistence is disabled for Loki and Grafana, so data is lost if the pods restart.
grafana-values.yaml also defines Prometheus and Tempo datasources, but only Alloy, Loki and Grafana are installed in this lab, so those two will not return data.
The Loki datasource URL points directly at loki.monitoring.svc.cluster.local:3100, bypassing loki-gateway.
Helm warns that the grafana/grafana chart is deprecated. It still works for this lab.
Troubleshooting
Symptom	Check
Pods not ready	kubectl get pods -n monitoring then kubectl describe pod <name> -n monitoring
Grafana page won't load	Is the port-forward running? cat /tmp/grafana-pf.log
No logs in Explore	Confirm Alloy is running and the time range is recent; check the Loki datasource URL
