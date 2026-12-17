# Observability Architecture & `dev` / `prod` Mode Guide

This guide explains how to run the multi-cluster observability stack in **`dev`** mode (sized for `4 × 2 vCPU / 8 GB RAM` clusters) or **`prod`** mode (multi-replica HA for larger `16–32+ GB RAM` nodes).

---

## 1. End-to-End Telemetry Flow

1. **Spoke / Application Clusters (Edge):**
   - **Grafana Alloy:** Tails `/var/log/pods`, masks PII & secrets (`password`, `token`, `api_key`, `Bearer`), applies **tail-based trace sampling** (100% of error & slow `>500ms` traces + 25% of normal traces), and streams **eBPF CPU profiles** to Pyroscope.
   - **Prometheus + Thanos Sidecar:** Scrapes pod, node, cAdvisor, and kube-state-metrics; supports `remote_write` (default for NAT/firewall clusters) or `thanos_sidecar` (`NodePort 30901` / gRPC `10901`).
2. **Spike Buffer (Central):**
   - **Apache Kafka:** Buffers incoming logs and traces before backend ingestion.
3. **Central Engines:**
   - **Thanos Global Metrics Engine:** `thanos-querier` + `thanos-store-gateway` + `thanos-compactor` (Raw 7d / 5m 30d / 1h 90d).
   - **Loki:** Stores all raw container logs.
   - **OpenSearch:** Filtered to error, fatal, panic, and audit/security logs (`otel_opensearch_filter_errors_only: true`).
   - **Tempo & Jaeger:** Store distributed traces.
   - **Pyroscope:** Stores continuous eBPF CPU profiles.
4. **Object Storage & UI:**
   - **MinIO (S3-compatible):** `thanos-metrics`, `loki-data`, `tempo-data`, `opensearch-snapshots`.
   - **Grafana & OpenSearch Dashboards:** Unified single pane of glass with cluster/namespace filtering.

---

## 2. `dev` vs `prod` Mode Comparison

All mode-specific replicas, JVM heap, and CPU/RAM limits are stored in two separate files so you can edit them easily:
- **`dev` profile:** `single-cluster/vars/dev.yml` (loaded by default)
- **`prod` profile:** `single-cluster/vars/prod.yml` (loaded when `-e observability_mode=prod` is passed)

| Component | `observability_mode: "dev"` (Default) | `observability_mode: "prod"` |
| :--- | :--- | :--- |
| **Target Hardware** | `4 × (2 vCPU / 8 GB RAM)` | `16–32+ GB RAM` per node |
| **OpenSearch** | `1` replica, `512m` heap, `600Mi–1536Mi` RAM | `3` replicas, `2g` heap, `2Gi–4Gi` RAM |
| **OpenSearch Dashboards** | `1` replica | `2` replicas |
| **Loki** | `192Mi–512Mi` RAM, `400m` CPU | `512Mi–2Gi` RAM, `1000m` CPU |
| **Tempo** | `1` replica, `192Mi–640Mi` RAM | `2` replicas, `512Mi–2Gi` RAM |
| **Pyroscope** | `1` replica, `128Mi–384Mi` RAM | `2` replicas, `256Mi–1Gi` RAM |
| **Thanos Querier & Store** | `1` replica each, `96Mi–256Mi` RAM | `2` replicas each, `256Mi–1Gi` RAM |

---

## 3. Running the Central Cluster (`single-cluster`)

### A. Brand-New Cluster (Full Install from Scratch)

**`dev` mode (default — for `4 × 2 vCPU / 8 GB RAM` VMs):**
```bash
cd single-cluster
ansible-playbook -i inventory.ini site.yml
```

**`prod` mode (for larger `16–32+ GB RAM` HA nodes):**
```bash
cd single-cluster
ansible-playbook -i inventory.ini site.yml -e observability_mode=prod
```

### B. Existing Cluster (Update Only Observability Stack)

**`dev` mode:**
```bash
cd single-cluster
ansible-playbook -i inventory.ini site.yml --tags prometheus_stack,opentelemetry,loki_stack,tempo,pyroscope,opensearch
```

**`prod` mode:**
```bash
cd single-cluster
ansible-playbook -i inventory.ini site.yml -e observability_mode=prod --tags prometheus_stack,opentelemetry,loki_stack,tempo,pyroscope,opensearch
```

---

## 4. Configuring Spoke Bootstrap (`a8s-cluster`)

Configured in `a8s-platform/config-repo/a8s-cluster/a8s-cluster.yml` (or via environment variables in IntelliJ):

| Variable | Default | Options / Purpose |
| :--- | :--- | :--- |
| `OBSERVABILITY_MODE` | `dev` | `dev` or `prod` |
| `SPOKE_METRICS_MODE` | `thanos_sidecar` | `thanos_sidecar` (exposes `NodePort 30901` / gRPC `10901`) or `remote_write` (outbound HTTPS fallback) |
| `THANOS_GRPC_PORT` | `10901` | gRPC port for `prometheus-thanos-grpc` when `thanos_sidecar` is enabled |

After changing any of these, restart `a8s-cluster` (and commit/push `a8s-cluster.yml` if `a8s-config-server` reads from GitHub).

---

## 5. Quick Verification Commands

On the **Central cluster**:
```bash
kubectl get pods -n monitoring
kubectl get pods -n opensearch
kubectl get pods -n kafka
kubectl top nodes
```

On a **Spoke cluster**:
```bash
kubectl get pods -n a8s-system
kubectl get svc -n a8s-system
```
