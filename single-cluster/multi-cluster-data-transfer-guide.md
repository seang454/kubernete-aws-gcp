# Multi-Cluster Data Transfer & Ingestion Guide

This guide documents how **external Kubernetes clusters** (on different networks/clouds) transfer **metrics, logs, and traces** into this central observability cluster over **HTTPS (Cloudflare Tunnel + Traefik Gateway API)** without requiring a VPN or VPC peering.

---

## 1. End-to-End Architecture Flow

```mermaid
flowchart LR
    subgraph Edge["External Kubernetes Clusters (AWS / GCP / On-Prem)"]
        E_Prom["Prometheus + Thanos Sidecar"]
        E_Alloy["Alloy / OTel Agent"]
    end

    subgraph CF["Cloudflare Zero Trust Edge"]
        CF_S3["https://s3.seang.shop"]
        CF_OTLP["https://otlp.seang.shop"]
    end

    subgraph Central["Central Observability Cluster (Traefik Gateway + Monitoring)"]
        Traefik["Traefik Gateway (HTTPRoute)"]
        MinIO["MinIO S3 (thanos-metrics)"]
        GW["otel-collector (Gateway)<br/>:3100 Loki HTTP | :4318 OTLP HTTP | :4317 gRPC"]
        Kafka["Confluent Kafka (3-Node KRaft)<br/>Topics: otel-logs, otel-traces"]
        Consumer["otel-collector-consumer"]

        Loki["Loki"]
        OS["OpenSearch"]
        Tempo["Tempo"]
        Jaeger["Jaeger"]
    end

    E_Prom -->|"HTTPS S3 Upload (2h TSDB blocks)"| CF_S3 --> Traefik --> MinIO
    E_Alloy -->|"HTTPS POST /loki/api/v1/push & /v1/traces"| CF_OTLP --> Traefik --> GW
    GW -->|"Produce"| Kafka -->|"Consume & Fan-Out"| Consumer
    Consumer --> Loki
    Consumer --> OS
    Consumer --> Tempo
    Consumer --> Jaeger
```

*(Inside this central cluster, the local `Alloy` DaemonSet also sends pod logs to `otel-collector:3100/loki/api/v1/push` and traces to `otel-collector:4317`, so all logs and traces flow through Kafka.)*

---

## 2. Central Cluster Configuration Summary

Configured in [group_vars/all.yml](group_vars/all.yml):
- **Storage Class:** `default_storage_class: "longhorn-2x"` (`2` replicas, sized for 4 × 60 GB nodes)
- **Thanos Sidecar:** `enable_thanos_sidecar: true` (`k8s_cluster_name: "cluster-01"`)
- **Kafka Unified Pipeline:** `enable_kafka: true`, `enable_opentelemetry: true`, `enable_kafka_pipeline: true`
- **Kafka Retention Safeguards:** `12h` / `2 GB` per broker ([kafka-cluster.yaml.j2](roles/kafka/templates/kafka-cluster.yaml.j2))
- **Exposed Ingestion Domains:**
  - `s3.seang.shop` → MinIO S3 API (`minio:9000`)
  - `otlp.seang.shop` → `otel-collector` (`/loki/api/v1/push` → `:3100`, `/` → `:4318`)

---

## 3. Cloudflare Tunnel & Security Setup

1. In **Cloudflare Zero Trust Dashboard → Networks → Tunnels → Public Hostnames**, ensure these hostnames route to Traefik inside this cluster (matching `grafana.seang.shop`):
   - `s3.seang.shop`
   - `otlp.seang.shop`
2. **Protect ingestion & admin endpoints:**
   - Create a **Cloudflare Access Service Token** (`CF-Access-Client-Id` + `CF-Access-Client-Secret`) and attach an Access policy to `otlp.seang.shop` so only your clusters can push logs/traces.
   - Attach **Cloudflare Access (SSO/OTP)** policies to admin UIs (`prometheus.seang.shop`, `alertmanager.seang.shop`, `jaeger.seang.shop`, `kafka.seang.shop`, `minio.seang.shop`, `opensearch.seang.shop`).

---

## 4. Configuring External Clusters to Push Data

### A. Metrics (Prometheus + Thanos Sidecar → MinIO `s3.seang.shop`)
Give each external cluster a unique `externalLabels.cluster` (e.g. `cluster-02`), and configure its Thanos Sidecar `objstore.yml`:

```yaml
type: S3
config:
  bucket: thanos-metrics
  endpoint: s3.seang.shop
  insecure: false
  access_key: "<minio_root_user>"
  secret_key: "<minio_root_password>"
```

*(To query all clusters together in Grafana, point your Thanos Store Gateway + Thanos Query at `s3.seang.shop` / `thanos-metrics` and add Thanos Query as a Prometheus datasource in Grafana.)*

### B. Logs (External Alloy → `https://otlp.seang.shop/loki/api/v1/push`)
In the external cluster's Alloy configuration:

```alloy
loki.write "central_kafka" {
  endpoint {
    url = "https://otlp.seang.shop/loki/api/v1/push"
    headers = {
      "CF-Access-Client-Id"     = "<client-id>",
      "CF-Access-Client-Secret" = "<client-secret>",
    }
  }
}
```

### C. Traces (External Alloy / OTel Collector → `https://otlp.seang.shop`)
In the external cluster's Alloy (`otlphttp` automatically posts to `/v1/traces`):

```alloy
otelcol.exporter.otlphttp "central_kafka" {
  client {
    endpoint = "https://otlp.seang.shop"
    headers = {
      "CF-Access-Client-Id"     = "<client-id>",
      "CF-Access-Client-Secret" = "<client-secret>",
    }
  }
}
```

Or if using a standard **OpenTelemetry Collector** on the external cluster:

```yaml
exporters:
  otlphttp/central:
    endpoint: "https://otlp.seang.shop"
    headers:
      CF-Access-Client-Id: "<client-id>"
      CF-Access-Client-Secret: "<client-secret>"
```

---

## 5. Verification Checklist

Run these on the central cluster after `ansible-playbook -i inventory.ini site.yml`:

```bash
# 1. Verify OTel Gateway, Consumer, Kafka, and MinIO are Running
kubectl get pods -n monitoring -l 'app.kubernetes.io/name in (opentelemetry-collector,opentelemetry-collector-consumer)'
kubectl get pods -n kafka
kubectl get pods -n minio

# 2. Verify HTTPRoutes are attached to traefik-gateway
kubectl get httproute -A

# 3. Check Kafka topics are receiving messages
kubectl exec -n kafka kafka-1-itp-0 -- kafka-topics --bootstrap-server localhost:9090 --list
```

---

## 6. Expected HTTPS Endpoints After Deployment

Once `site.yml` finishes (and these hostnames are added to your **Cloudflare Tunnel Public Hostnames**), you will have HTTPS (`*.seang.shop` via Let's Encrypt + Traefik + Cloudflare Tunnel) for:

### Dashboards & UIs
- `https://grafana.seang.shop` — Grafana
- `https://prometheus.seang.shop` — Prometheus
- `https://alertmanager.seang.shop` — Alertmanager
- `https://opensearch.seang.shop` — OpenSearch Dashboards
- `https://jaeger.seang.shop` — Jaeger UI
- `https://kafka.seang.shop` — Kafka UI
- `https://minio.seang.shop` — MinIO Console

### Cross-Cluster Ingestion APIs
- `https://s3.seang.shop` — MinIO S3 API (Thanos Sidecar metric blocks)
- `https://otlp.seang.shop` — OTLP HTTP & Loki push (external Alloy / OTel agents)
