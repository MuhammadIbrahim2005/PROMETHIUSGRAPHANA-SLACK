# AWS EKS Kubernetes Monitoring & Slack Alerting

A Kubernetes monitoring and alerting project built on **Amazon EKS**, **Prometheus**, **Grafana**, and **Slack**.

This project monitors Kubernetes cluster health, detects pod and node failures, evaluates alerts through Grafana, and sends notifications to a dedicated Slack channel.

---

## 1. Project Overview

The main goal of this project is to monitor an AWS EKS cluster and automatically detect infrastructure and application-level problems.

Instead of manually checking Kubernetes pods and nodes, Prometheus collects metrics, Grafana evaluates alert conditions, and Slack receives notifications when an alert is triggered.

### Key Features

- AWS EKS cluster monitoring.
- Kubernetes node health monitoring.
- Pod failure detection.
- CrashLoopBackOff detection.
- Prometheus metrics collection.
- Grafana dashboards and alert management.
- Automated Grafana alert creation using Python.
- Slack integration for alert notifications.
- Kubernetes failure simulation and testing.

---

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| AWS EKS | Managed Kubernetes cluster |
| Kubernetes | Container orchestration |
| Prometheus | Metrics collection and monitoring |
| Grafana | Dashboards and alert management |
| Alertmanager | Alert management and notification infrastructure |
| Slack | Alert notifications |
| Python 3 | Grafana alert automation |
| kubectl | Kubernetes cluster management |
| AWS CloudShell | Command-line environment |

---

## 3. Architecture

The monitoring architecture follows this workflow:

```text
              AWS CLOUD
                  |
                  |
             Amazon EKS
                  |
          Kubernetes Cluster
                  |
       +----------+----------+
       |                     |
   Worker Nodes          Application Pods
       |                     |
       +----------+----------+
                  |
                  v
              Prometheus
                  |
           Collects Metrics
                  |
                  v
               Grafana
                  |
          Evaluates Alert Rules
                  |
                  v
          Notification Policies
                  |
                  v
           Slack Contact Point
                  |
                  v
          Slack #node-alerts
```

### How It Works

1. AWS EKS runs the Kubernetes cluster.
2. Kubernetes nodes host application pods.
3. Prometheus collects metrics from Kubernetes components and exporters.
4. Grafana uses Prometheus metrics to evaluate alert rules.
5. When an alert condition is met, Grafana sends a notification through the configured Slack contact point.
6. Slack receives the notification in the `#node-alerts` channel.

---

## 4. AWS EKS Configuration

The project uses the following cluster configuration:

| Configuration | Value |
|---|---|
| Cloud Provider | Amazon Web Services |
| Kubernetes Service | Amazon EKS |
| Cluster Name | `Ibrahim_EKS` |
| AWS Region | `ap-southeast-2` |
| Namespace | `observability` |
| Kubernetes Version | 1.37.x |

### Connect to the EKS Cluster

```bash
kubectl-connect Ibrahim_EKS --region ap-southeast-2
```

Verify the cluster connection:

```bash
kubectl get nodes
```

Check all pods in the monitoring namespace:

```bash
kubectl get pods -n observability
```

Check monitoring services:

```bash
kubectl get svc -n observability
```

---

## 5. Monitoring Components

The `observability` namespace contains the monitoring stack.

| Component | Responsibility |
|---|---|
| Prometheus | Collects and stores metrics |
| Grafana | Visualizes metrics and manages alerts |
| Alertmanager | Handles alert-management infrastructure |
| Loki | Log aggregation |
| Promtail | Collects and forwards logs |
| kube-state-metrics | Exposes Kubernetes object metrics |
| Node Exporter | Exposes node-level metrics |
| Prometheus Operator | Manages Prometheus-related resources |

### Important Kubernetes Resources

**Grafana Deployment:**

```text
prometheus-grafana
```

**Grafana Public Service:**

```text
grafana-public
```

**Prometheus Service:**

```text
prometheus-kube-prometheus-prometheus
```

**Namespace:**

```text
observability
```

---

## 6. Grafana Configuration

Grafana is used to visualize monitoring data and configure alert rules.

### Access Grafana

Find the public Grafana service:

```bash
kubectl get svc grafana-public -n observability
```

Open its external LoadBalancer hostname in your browser using HTTP or HTTPS according to your service configuration.

### Grafana Login

Default username:

```text
admin
```

The existing administrator password can be retrieved from the Kubernetes Secret:

```bash
kubectl get secret -n observability prometheus-grafana -o jsonpath="{.data.admin-password}" | base64 -d; echo
```

**Security:** Never publish your Grafana password, Kubernetes Secret values, Slack tokens, or webhook URLs in GitHub.

### Grafana Alert Organization

The project uses:

- Folder: `Kubernetes`
- Alert group: `k8s-alerts`
- Evaluation interval: `1 minute`

---

## 7. Automated Alert Rules

Grafana alert rules are created using a Python automation script named:

```text
alerts.py
```

Run the script:

```bash
python3 alerts.py
```

The script authenticates with Grafana and creates three Kubernetes alert rules.

### Alert 1: Kubernetes Node Down

**Rule name:**

```text
Kubernetes-Node-Down
```

**Prometheus query:**

```promql
kube_node_status_condition{
  condition="Ready",
  status="true"
}
```

**Condition:**

```text
IS BELOW 1
```

**Pending period:** 2 minutes

**Severity:** Critical

**Purpose:**

Detects when a Kubernetes node is not reporting a Ready status.

### Alert 2: Kubernetes Pod Down

**Rule name:**

```text
Kubernetes-Pod-Down
```

**Prometheus query:**

```promql
kube_pod_status_phase{
  phase="Failed"
}
```

**Condition:**

```text
IS ABOVE 0
```

**Pending period:** 1 minute

**Severity:** Warning

**Purpose:**

Detects Kubernetes pods that enter the Failed phase.

### Alert 3: Kubernetes Pod CrashLoopBackOff

**Rule name:**

```text
Kubernetes-Pod-CrashLoop
```

**Prometheus query:**

```promql
kube_pod_container_status_waiting_reason{
  reason="CrashLoopBackOff"
}
```

**Condition:**

```text
IS ABOVE 0
```

**Pending period:** 1 minute

**Severity:** Warning

**Purpose:**

Detects containers that repeatedly fail and enter the CrashLoopBackOff state.

### Alert Summary

| Alert | Detection | Severity |
|---|---|---|
| Node Down | Kubernetes node not Ready | Critical |
| Pod Down | Pod enters Failed phase | Warning |
| Pod CrashLoop | Container enters CrashLoopBackOff | Warning |

---

## 8. Slack Integration

Slack is integrated with Grafana to receive alert notifications.

### Slack Configuration

| Setting | Value |
|---|---|
| Workspace | `ibrahimos` |
| Slack App | `Grafana Alerts` |
| Channel | `#node-alerts` |
| Grafana Contact Point | `Slack-Node-Alerts` |

### Step 1: Create a Slack App

1. Open the Slack API website.
2. Create a new Slack application.
3. Enable Incoming Webhooks.
4. Add a webhook to the `#node-alerts` channel.
5. Copy the webhook URL securely.

### Step 2: Configure Grafana Contact Point

In Grafana:

1. Open **Alerting**.
2. Select **Contact points**.
3. Click **New contact point**.
4. Set the name:

```text
Slack-Node-Alerts
```

5. Select Slack as the integration.
6. Add the Slack Incoming Webhook URL.
7. Save the contact point.

### Step 3: Configure Notification Policies

1. Open **Alerting → Notification policies**.
2. Edit the Default policy or create an appropriate policy.
3. Select the contact point:

```text
Slack-Node-Alerts
```

4. Save the policy.

This connects Grafana alert notifications to Slack.

### Step 4: Test Slack Integration

Navigate to:

```text
Grafana → Alerting → Contact points
```

Select `Slack-Node-Alerts` and click **Test**.

A successful test should produce a message in:

```text
#node-alerts
```

---

## 9. Testing Kubernetes Alerts

The project includes manual Kubernetes failure simulations to verify alert detection.

### Test 1: Simulate a Failed Pod

Run:

```bash
kubectl delete pod alert-test -n observability --ignore-not-found && kubectl run alert-test --image=busybox --restart=Never -n observability -- sh -c "exit 1"
```

This creates a BusyBox pod that immediately exits with an error.

Check the pod:

```bash
kubectl get pod alert-test -n observability
```

Expected result:

```text
NAME         READY   STATUS   RESTARTS
alert-test   0/1     Error    0
```

**Expected alert:**

```text
Kubernetes-Pod-Down
```

Check Grafana to confirm that the alert enters the Firing state.

Check Slack to see whether the notification arrives.

### Test 2: Simulate CrashLoopBackOff

Run:

```bash
kubectl run crash-test --image=busybox -n observability -- sh -c "exit 1"
```

Check its status:

```bash
kubectl get pod crash-test -n observability
```

The pod may enter CrashLoopBackOff because Kubernetes restarts the failing container.

**Expected alert:**

```text
Kubernetes-Pod-CrashLoop
```

### Test 3: Simulate Image Pull Failure

Run:

```bash
kubectl run image-test --image=nginx:wrong-tag-123 -n observability
```

Check:

```bash
kubectl get pod image-test -n observability
```

The pod should encounter an image-pull error.

This test requires a corresponding image-pull alert rule to be configured before it can trigger an alert.

### Test 4: Node Alert

The node alert can be tested by evaluating a controlled Prometheus query in Grafana.

This should be treated as a simulated alert-condition test, not an actual worker-node failure.

Do not terminate a production EKS worker node just to test notifications.

---

## 10. Clean Up Test Resources

After testing, remove the temporary pods.

```bash
kubectl delete pod alert-test crash-test image-test -n observability --ignore-not-found
```

This removes only the test pods.

It does not delete your monitoring stack or EKS cluster.

---

## 11. Troubleshooting

### Problem 1: Slack Notification Not Received

Check the following:

1. Is the Grafana alert in the Firing state?
2. Is the `Slack-Node-Alerts` contact point configured?
3. Is the Slack webhook valid?
4. Is the Default notification policy connected to the contact point?
5. Did the contact point test successfully?

### Problem 2: Alert Stays Normal

Check whether Prometheus is collecting the required metric.

For example:

```promql
kube_pod_status_phase{phase="Failed"}
```

Run this query in the Grafana query editor or Prometheus UI, not in AWS CloudShell.

### Problem 3: Grafana Pod Is Not Running

Check:

```bash
kubectl get pods -n observability
```

Inspect Grafana:

```bash
kubectl describe deployment prometheus-grafana -n observability
```

Check logs:

```bash
kubectl logs deployment/prometheus-grafana -n observability
```

### Problem 4: Grafana Website Is Not Accessible

Check the service:

```bash
kubectl get svc grafana-public -n observability
```

Check endpoints:

```bash
kubectl get endpoints -n observability
```

Also verify the AWS LoadBalancer, security groups, network access rules, and source IP restrictions.

### Problem 5: Python Script Cannot Be Found

Check the current directory:

```bash
pwd
```

List files:

```bash
ls -la
```

Find the script:

```bash
find ~ -name "alerts.py" 2>/dev/null
```

Run it from the directory containing the file:

```bash
python3 alerts.py
```

---

## 12. Security Considerations

- Do not commit AWS access keys.
- Do not upload Kubernetes Secrets to GitHub.
- Do not expose Slack webhook URLs.
- Use restricted source IP ranges for public Grafana access.
- Prefer HTTPS for externally accessible Grafana.
- Store sensitive credentials in environment variables or a secure secrets manager.
- Use IAM roles and least-privilege permissions.
- Avoid exposing monitoring services publicly without access controls.

**Important storage note:** Grafana currently uses temporary `emptyDir` storage rather than a persistent Grafana volume. Grafana database data and manually created configuration may be lost if the pod is replaced. Persistent storage should be configured before relying on long-term retention.

---

## 13. Useful Kubernetes Commands

| Command | Purpose |
|---|---|
| `kubectl get nodes` | Check cluster nodes |
| `kubectl get pods -n observability` | List monitoring pods |
| `kubectl get svc -n observability` | List monitoring services |
| `kubectl get deployments -n observability` | Check deployments |
| `kubectl get pvc -n observability` | Check persistent volume claims |
| `kubectl describe pod POD_NAME -n observability` | Inspect a pod |
| `kubectl logs POD_NAME -n observability` | View pod logs |
| `kubectl get events -n observability --sort-by=.lastTimestamp` | Inspect recent events |

---

## 14. Project Workflow

The complete monitoring workflow is:

1. Create and configure an AWS EKS cluster.
2. Deploy the Kubernetes monitoring stack.
3. Configure Prometheus metrics collection.
4. Access Grafana dashboards.
5. Create Kubernetes alert rules using Python.
6. Configure Slack contact points.
7. Configure Grafana notification policies.
8. Simulate Kubernetes failures.
9. Verify alert states in Grafana.
10. Verify notification delivery in Slack.

---

## 15. Future Improvements

Potential improvements include:

- Add image-pull failure alerts.
- Add persistent storage for Grafana.
- Add Kubernetes CPU and memory usage alerts.
- Add disk and volume utilization alerts.
- Add automatic recovery notifications.
- Improve alert severity and routing policies.
- Configure HTTPS and stronger authentication.
- Add more detailed Kubernetes dashboards.
- Integrate application-level monitoring.

---

## 16. Project Status

| Component | Status |
|---|---|
| AWS EKS Cluster | Configured |
| Kubernetes Monitoring Namespace | Configured |
| Prometheus | Deployed |
| Grafana | Deployed |
| Loki and Promtail | Deployed |
| Python Alert Automation | Created 3 rules successfully |
| Slack Contact Point | Configured |
| Kubernetes Pod Failure Test | Successfully simulated |
| End-to-End Slack Alert Verification | Pending verification |

---

## Conclusion

This project demonstrates how to build a Kubernetes monitoring and alerting solution using AWS EKS, Prometheus, Grafana, Python, and Slack.

It reduces the need for manual monitoring by collecting Kubernetes metrics, evaluating predefined alert conditions, and providing a notification workflow for infrastructure and application failures.

The architecture can be extended to support production-grade observability, persistent monitoring data, additional alert rules, and automated incident response.

---

**Project:** AWS EKS Kubernetes Monitoring & Slack Alerting  
**Cluster:** `Ibrahim_EKS`  
**Region:** `ap-southeast-2`  
**Namespace:** `observability`  
**Alert Channel:** `#node-alerts`
