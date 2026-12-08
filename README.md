# Kubernetes Monitoring and Alerting on AWS EKS

Deploy a chatbot web app on **Amazon EKS** and monitor it with **Prometheus**, **Grafana** and **Alertmanager** (installed with Helm). Alerts are routed to **Slack**.

<h2>Architecture</h2><img width="2100" height="1410" alt="architecture" src="https://github.com/user-attachments/assets/0eeec5b4-0daf-4686-92e4-0d6a8ede07c3" />


## What this project does

- Creates an EKS cluster (2 x `t2.medium` nodes) with `eksctl` from an EC2 management host
- Deploys a chatbot (nginx + HTML/CSS/JS, Google Dialogflow UI) behind an AWS Load Balancer
- Installs `kube-prometheus-stack` with Helm (Prometheus, Grafana, Alertmanager, node-exporter, kube-state-metrics)
- Builds Grafana dashboards for node and pod CPU, memory, disk and network
- Defines threshold-based Prometheus alert rules and sends `FIRING` / `RESOLVED` notifications to Slack through Alertmanager
- Collects container logs centrally with Fluent Bit, stores them in Elasticsearch and searches them in Kibana (EFK)

## Tech stack

AWS (EC2, IAM, EKS, ELB, CloudFormation) | Kubernetes | Helm | Prometheus | Grafana | Alertmanager | Slack Incoming Webhooks | Elasticsearch | Fluent Bit | Kibana | nginx

## Status

| Component | Status |
|---|---|
| EKS cluster and chatbot deployment | Working |
| Prometheus targets and Grafana dashboards | Working |
| Alert rules, Alertmanager and Slack notifications | Working (`BotPodDown` fired and resolved in Slack) |
| EFK logging (Fluent Bit, Elasticsearch, Kibana) | Working (index `kubernetes_cluster-*` receives container logs, searchable in Kibana Discover) |

## Repository layout

```
.
├── README.md
├── .gitignore
├── manifests/
│   └── bot-deployment.yaml          # chatbot Deployment + LoadBalancer Service
├── efk/
│   └── efk-stack.yaml               # Elasticsearch, Kibana, Fluent Bit (namespace efklog)
├── monitoring/
│   ├── alert-rules.yaml             # PrometheusRule: HighNodeCPU, PodRestartingFrequently, BotPodDown
│   └── alert-values.example.yaml    # Helm values: Slack receiver (copy and add your webhook)
└── docs/
    ├── architecture.png / .svg
    └── screenshots/
```

## Prerequisites

- An AWS account with permission to create IAM, VPC, EC2, CloudFormation and EKS resources
- A free Slack workspace and an Incoming Webhook URL ([how to create one](https://api.slack.com/messaging/webhooks))
- An SSH key pair for the EC2 management host

> **Cost warning:** EKS (about $0.10/hour for the control plane), two `t2.medium` nodes and several load balancers are not free-tier. Run the [cleanup](#cleanup) when you finish.

## Setup

### 1. Management host (EC2)

Launch an Ubuntu EC2 instance and SSH in. Then install the tools:

```bash
# kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl && sudo mv kubectl /usr/local/bin/

# AWS CLI v2
sudo apt update && sudo apt install unzip -y
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip && sudo ./aws/install

# eksctl
curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# Helm
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh && ./get_helm.sh

kubectl version --client && aws --version && eksctl version && helm version
```

### 2. IAM role for the host

1. IAM > Roles > Create role > AWS service > **EC2**
2. Attach `AdministratorAccess` (fine for a lab; use least privilege in real environments)
3. Name it `eksroleec2`, then attach it to the instance: EC2 > Actions > Security > **Modify IAM role**
4. Verify: `aws sts get-caller-identity`

### 3. Create the EKS cluster

```bash
eksctl create cluster \
  --name bot-cluster \
  --region us-east-1 \
  --node-type t2.medium \
  --nodes 2 \
  --zones us-east-1a,us-east-1b

kubectl get nodes
```

This takes about 15 minutes. Recent `eksctl` versions install the **metrics-server** add-on automatically, so `kubectl top nodes` works without a separate Helm install.

### 4. Deploy the chatbot

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
kubectl apply -f manifests/bot-deployment.yaml
kubectl get pods
kubectl get svc bot-service
```

Open `http://<EXTERNAL-IP>:8080` once the load balancer is ready (2 to 3 minutes).

### 5. Install Prometheus, Grafana and Alertmanager

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install stable prometheus-community/kube-prometheus-stack
kubectl get pods
```

Expose Grafana and Prometheus:

```bash
kubectl patch svc stable-grafana -p '{"spec":{"type":"LoadBalancer"}}'
kubectl patch svc stable-kube-prometheus-sta-prometheus -p '{"spec":{"type":"LoadBalancer"}}'
kubectl get svc
```

- Prometheus: `http://<LB>:9090` (check **Status > Targets**)
- Grafana: `http://<LB>`, user `admin`. Get the password with:
  ```bash
  kubectl get secret stable-grafana -o jsonpath="{.data.admin-password}" | base64 --decode; echo
  ```
  Change it after the first login.

### 6. Grafana dashboards

Open the built-in dashboards (Kubernetes / Compute Resources / Namespace (Pods), Node Exporter / Nodes, Kubernetes / Kubelet, Alertmanager / Overview) and import **Node Exporter Full** from **Dashboards > New > Import** with ID `1860`.

### 7. Alerting: Prometheus rules to Alertmanager to Slack

1. Create a Slack app with an Incoming Webhook and test it:
   ```bash
   curl -X POST -H 'Content-type: application/json' --data '{"text":"Test alert from EKS"}' 'YOUR_SLACK_WEBHOOK_URL'
   ```
2. Copy the example values file and add your webhook URL (this file is git-ignored):
   ```bash
   cp monitoring/alert-values.example.yaml alert-values.yaml
   nano alert-values.yaml
   helm upgrade stable prometheus-community/kube-prometheus-stack -f alert-values.yaml
   ```
3. Apply the alert rules and confirm them under Prometheus **Status > Rules**:
   ```bash
   kubectl apply -f monitoring/alert-rules.yaml
   ```
4. Test: stop the bot, wait about 4 minutes, then restore it.
   ```bash
   kubectl scale deployment bot --replicas=0
   # watch Prometheus > Alerts and the Slack channel
   kubectl scale deployment bot --replicas=3
   ```

**Alert rules**

| Alert | Condition | For | Severity |
|---|---|---|---|
| `HighNodeCPU` | Node CPU above 80% | 2m | warning |
| `PodRestartingFrequently` | More than 3 container restarts in 15m | 1m | warning |
| `BotPodDown` | No available `bot` replicas | 1m | critical |

### 8. Centralized logging (EFK)

```bash
kubectl apply -f efk/efk-stack.yaml
kubectl get pods -n efklog
kubectl get svc kibana-logging -n efklog
```

Open `http://<KIBANA-LB>:5601`, then **Stack Management > Index Patterns > Create index pattern** with `kubernetes_cluster-*` and time field `@timestamp`. In **Discover**, search:

```
kubernetes.container_name : "bot-app"
```

Lab settings: Elasticsearch runs as a single node with security disabled and no persistent volume, so logs are lost if its pod restarts. Do not use this configuration in production.

## Screenshots

Add your images to `docs/screenshots/` (blur account IDs, IPs and any webhook URLs first).

| Screenshot | What it shows |
|---|---|
| `01-ec2-management-host.png` | EC2 management host with IAM role attached |
| `02-eks-cluster-active.png` | EKS cluster active in the console |
| `03-kubectl-get-nodes.png` | Two worker nodes `Ready` |
| `04-chatbot-running.png` | Chatbot served through the load balancer |
| `05-prometheus-targets.png` | Prometheus targets all UP |
| `06-grafana-node-exporter.png` | Node Exporter Full dashboard |
| `07-grafana-namespace-pods.png` | Namespace (Pods) dashboard |
| `08-alertmanager-overview.png` | Alertmanager / Overview dashboard |
| `09-slack-firing-resolved.png` | `[FIRING]` and `[RESOLVED] BotPodDown` in Slack |
| `10-prometheus-rules.png` | Custom rules under Status > Rules |
| `11-kibana-discover.png` | Bot container logs in Kibana Discover |

## Known issues

- **False control-plane alerts:** EKS manages the scheduler, controller manager and etcd, so Prometheus cannot scrape them. They are disabled in `alert-values.example.yaml`.
- **No HTTP request or latency metrics:** the chatbot is plain nginx and exposes no application metrics. Dashboards cover node and pod CPU, memory, disk, network and health. Request rate, error rate and latency would need an nginx exporter and a ServiceMonitor.

## Cleanup

Delete the load balancers first so AWS does not leave orphaned resources that block VPC deletion:

```bash
kubectl delete svc bot-service stable-grafana stable-kube-prometheus-sta-prometheus
kubectl delete namespace efklog
kubectl delete clusterrole fluent-bit-read
kubectl delete clusterrolebinding fluent-bit-read
helm uninstall stable
eksctl delete cluster --name bot-cluster --region us-east-1
```

Then terminate the EC2 management host, delete the `eksroleec2` role and revoke the Slack webhook.

## Security notes

- Never commit `alert-values.yaml`, `.pem` keys or webhook URLs. If a webhook URL is exposed, revoke it in Slack and create a new one.
- Do not leave Prometheus, Grafana or Kibana open to the internet in a real environment. Use authentication, an Ingress, or restrict the security groups to your IP.

## Acknowledgements

The sample chatbot comes from [Mallik-24/bot](https://github.com/Mallik-24/bot), based on the #10weeksofcloudops challenge by Piyush Sachdeva. The Prometheus, Grafana, Alertmanager and Slack alerting setup and the EFK logging stack in this repository were configured separately on top of it.
