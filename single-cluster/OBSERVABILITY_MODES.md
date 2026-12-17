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

### Architecture Diagram (Dual Spoke Metrics + Central Observability)

```mermaid
flowchart TD
    subgraph S1["Spoke Cluster A (Open Firewall / VM / VPC)"]
        A1["Microservices & Pods"]
        AL1["Grafana Alloy (PII Redaction, Tail Sampling, eBPF)"]
        P1["Prometheus + Thanos Sidecar (gRPC :30901)"]
        A1 --> AL1
        A1 --> P1
    end

    subgraph S2["Spoke Cluster B (KCloud / NAT / Firewall)"]
        A2["Microservices & Pods"]
        AL2["Grafana Alloy (PII Redaction, Tail Sampling, eBPF)"]
        P2["Prometheus (remote_write every 15s)"]
        A2 --> AL2
        A2 --> P2
    end

    subgraph GW["Central Entry & Buffer"]
        TR["Traefik HTTPS + BasicAuth (otlp.seang.shop)"]
        OTEL_GW["OTel Collector Gateway"]
        KAFKA["Apache Kafka (Spike Buffer)"]
        OTEL_CON["OTel Collector Consumer (Log Split)"]
        TR --> OTEL_GW
        OTEL_GW --> KAFKA
        KAFKA --> OTEL_CON
    end

    subgraph CENTRAL["Central Observability Platform (dev / prod mode)"]
        PROM["Central Prometheus + Thanos Sidecar"]
        TQ["Thanos Querier (Global PromQL)"]
        TS["Thanos Store Gateway"]
        TC["Thanos Compactor (Raw -> 5m -> 1h)"]
        LOKI["Grafana Loki (All Raw Logs)"]
        OS["OpenSearch (Error & Audit Logs)"]
        TEMPO["Tempo + Jaeger (Traces)"]
        PYRO["Pyroscope (eBPF Profiles)"]
        MINIO["MinIO S3 Data Lake (thanos-metrics, loki, tempo, opensearch)"]
    end

    subgraph UI["Unified Visualization & Alerting"]
        GRAF["Grafana (Prometheus, Loki, Tempo, Jaeger, Pyroscope, OpenSearch)"]
        OSD["OpenSearch Dashboards"]
        AM["Alertmanager"]
    end

    AL1 -->|"Logs & Traces (HTTPS)"| TR
    AL2 -->|"Logs & Traces (HTTPS)"| TR

    AL1 -->|"eBPF Profiles (/ingest)"| TR
    AL2 -->|"eBPF Profiles (/ingest)"| TR
    TR -->|"/ingest"| PYRO

    TQ -.->|"gRPC Live Queries :30901 (<2h)"| P1
    P1 -->|"2h TSDB Blocks"| MINIO

    P2 -->|"remote_write (/api/v1/write)"| TR
    TR -->|"/api/v1/write"| PROM
    PROM -->|"2h TSDB Blocks"| MINIO
    TQ --> PROM

    TQ --> TS
    TS --> MINIO
    TC --> MINIO

    OTEL_CON -->|"All Raw Logs"| LOKI
    OTEL_CON -->|"Errors & Audit Logs"| OS
    OTEL_CON -->|"Traces"| TEMPO

    LOKI --> MINIO
    TEMPO --> MINIO

    TQ --> GRAF
    PROM --> GRAF
    LOKI --> GRAF
    TEMPO --> GRAF
    PYRO --> GRAF
    OS --> OSD
    PROM --> AM
```

### Spoke Metrics Mode Comparison (`thanos_sidecar` vs `remote_write`)

The **Central cluster** supports **both** spoke modes at the same time — the only difference is on the **client (spoke) cluster** (and Logs, Traces, and Profiles work identically in both modes):

| Feature | Thanos Sidecar gRPC (`thanos_sidecar`) | Prometheus Remote Write (`remote_write`) |
| :--- | :--- | :--- |
| **Connection Direction** | **Pull (Central → Spoke):** Central Thanos Querier dials spoke `:30901` + Spoke uploads 2h blocks to MinIO | **Push (Spoke → Central):** Spoke pushes outbound every 15s to `https://otlp.seang.shop/api/v1/write` |
| **Inbound Ports on Spoke** | **Required:** TCP `30901` (`prometheus-thanos-grpc`) | **None:** Zero inbound ports needed |
| **Works Behind NAT / KCloud?** | **No** (unless Port Forwarding / LB to `30901` is allowed) | **Yes** — works on KCloud, private GKE/EKS, NAT, and firewalls |
| **MinIO/S3 Keys on Spoke?** | **Yes** (uploads 2h TSDB blocks to MinIO) | **No** (only Central Prometheus + Thanos Sidecar talks to MinIO) |
| **Data in Prometheus & MinIO?** | **Yes** (Spoke uploads 2h blocks to MinIO; Querier pulls `<2h` live) | **Yes** (Central Prometheus stores live + Central Thanos archives 2h blocks to MinIO) |
| **Best For** | Self-managed VMs (GCP/AWS/bare-metal) or VPC-peered clusters | Managed K8s (KCloud) and clusters behind NAT/firewalls |

> **Key Notes:**
> - **Reverse directions for live metrics:** `thanos_sidecar` is **Pull (`Central → Spoke :30901`)**, while `remote_write` is **Push (`Spoke → Central /api/v1/write`)**.
> - **Prometheus, Thanos & MinIO have full data in both modes:**
>   - In **`remote_write`**: Spoke pushes → Central Prometheus (live) → Central Thanos Sidecar uploads 2h blocks to **MinIO (`thanos-metrics`)** → Thanos Querier / Store / Compactor serves Grafana.
>   - In **`thanos_sidecar`**: Spoke uploads 2h blocks directly to **MinIO (`thanos-metrics`)** and serves live `<2h` queries to Central Thanos Querier over `:30901`.
> - **Central supports both simultaneously:** Central (`single-cluster`) does not need to change between modes — Traefik `/api/v1/write` + Central Prometheus handles `remote_write` spokes (e.g., KCloud), while Central Thanos Querier (`thanos-querier-sd`) + Store Gateway + Compactor + MinIO (`https://s3.seang.shop`) handles `thanos_sidecar` spokes (e.g., GCP/AWS/bare-metal VMs) side by side. Only the **client (spoke) cluster** setting differs.

### Code & Configuration Differences (Client Spoke vs. Central)

#### 1. Spoke Bootstrap Config (`a8s-platform/config-repo/a8s-cluster/a8s-cluster.yml`)

**Option A — `thanos_sidecar` mode (Open port `30901`, default):**
```yaml
platform:
  telemetry:
    observability-mode: ${OBSERVABILITY_MODE:dev}
    spoke-metrics-mode: ${SPOKE_METRICS_MODE:thanos_sidecar}
    thanos-grpc-port: ${THANOS_GRPC_PORT:10901}
    enable-prom-remote-write: ${CENTRAL_ENABLE_PROM_REMOTE_WRITE:false}
```
What `Fabric8ClusterBootstrapAdapter.java` deploys on the spoke:
- `StatefulSet/prometheus-server` with `thanos-sidecar` (`--grpc-address=0.0.0.0:10901`, `--objstore.config-file=/etc/thanos/bucket.yml`)
- `Service/prometheus-thanos-grpc` (`type: NodePort`, `port: 10901`, `nodePort: 30901`)

**Option B — `remote_write` mode (KCloud / NAT / no inbound port):**
```yaml
platform:
  telemetry:
    observability-mode: ${OBSERVABILITY_MODE:dev}
    spoke-metrics-mode: ${SPOKE_METRICS_MODE:remote_write}
    enable-prom-remote-write: ${CENTRAL_ENABLE_PROM_REMOTE_WRITE:true}
    central-prom-remote-write-url: ${CENTRAL_PROM_REMOTE_WRITE_URL:https://otlp.seang.shop/api/v1/write}
```
What `Fabric8ClusterBootstrapAdapter.java` deploys on the spoke:
- Adds `remote_write` with BasicAuth inside spoke `prometheus.yml` pushing every 15s to `https://otlp.seang.shop/api/v1/write`
- Does **not** require `NodePort 30901` or any inbound firewall rule

**Where Each Mode Is Configured on the Spoke (`a8s-system`):**
Both modes install the exact same components (`Grafana Alloy`, `Kube-State-Metrics`, and `prometheus-server-0` with `prometheus` + `thanos-sidecar`). Only the `prometheus-server` configuration differs (deployed by `deployPrometheusWithThanosSidecar` in `Fabric8ClusterBootstrapAdapter.java`):

| Mode | Kubernetes Resource (`a8s-system`) | Container in `prometheus-server-0` |
| :--- | :--- | :--- |
| **`remote_write`** | `ConfigMap/prometheus-config` (`prometheus.yml` → `remote_write:`) | **`prometheus`** container |
| **`thanos_sidecar`** | `Secret/thanos-objectstore-config` (`bucket.yml`) + `Service/prometheus-thanos-grpc` (`NodePort 30901`) | **`thanos-sidecar`** container |

#### 2. Central Cluster Config (`single-cluster`, supports both at once)

**For `remote_write` spokes:**
- `roles/prometheus_stack/templates/prometheus-values.yaml.j2`:
```yaml
    enableAdminAPI: true
    enableRemoteWriteReceiver: true
    externalLabels:
      cluster: "{{ k8s_cluster_name | default('cluster-01') }}"
```
- `roles/gateway_tls/templates/otlp-basic-auth.yaml.j2`:
```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: otlp-basic-auth
  namespace: {{ k8s_monitoring_namespace | default('monitoring') }}
spec:
  basicAuth:
    secret: otlp-basic-auth-secret
    removeHeader: true
```
- `roles/gateway_tls/templates/otlp-ingest-httproute.yaml.j2`:
```yaml
    - matches:
        - path:
            type: PathPrefix
            value: /api/v1/write
{% if otlp_auth_enabled | default(false) %}
      filters:
        - type: ExtensionRef
          extensionRef:
            group: traefik.io
            kind: Middleware
            name: otlp-basic-auth
{% endif %}
      backendRefs:
        - name: {{ prometheus_backend_service | default('prometheus-kube-prometheus-prometheus') }}
          port: {{ prometheus_backend_port | default(9090) }}
```

**For `thanos_sidecar` spokes:**
- `roles/prometheus_stack/templates/thanos-components.yaml.j2` deploys `thanos-querier`, `thanos-store-gateway`, `thanos-compactor`, and `ConfigMap/thanos-querier-sd` (`endpoints.json`) where spoke `<host>:30901` targets can be added:
```json
[
  {
    "targets": [
      "prometheus-operated.monitoring.svc.k8scluster:10901",
      "<spoke-public-ip>:30901"
    ]
  }
]
```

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
