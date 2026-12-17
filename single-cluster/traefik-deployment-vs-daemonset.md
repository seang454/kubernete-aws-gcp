# Traefik: `Deployment` vs `DaemonSet` (Architecture Note)

This note explains when to run **Traefik** as a Kubernetes `Deployment` versus a `DaemonSet`, and why this cluster uses **`Deployment` (`ClusterIP`)** with **Cloudflare Tunnel**.

---

## 1. How Traffic Flows in Both Modes

```mermaid
flowchart LR
    subgraph DaemonSetMode["Option A: DaemonSet (Direct Node / Bare-Metal / NodePort)"]
        U1["Client / External LB"] -->|"Port 80/443 (Node IP)"| T_DS["Traefik Pod (on EVERY node)"]
        T_DS --> App1["Backend Service / Pod"]
    end

    subgraph DeploymentMode["Option B: Deployment + Cloudflare Tunnel (This Cluster)"]
        U2["Client (HTTPS)"] -->|"*.seang.shop"| CF["Cloudflare Edge"]
        CF <-->|"Outbound Tunnel"| CFD["cloudflared (2 replicas)"]
        CFD -->|"ClusterIP :443"| T_DEP["Traefik Deployment (1–2 replicas)"]
        T_DEP --> App2["Backend Service / Pod"]
    end
```

---

## 2. Advantages of `DaemonSet`

Running Traefik as a `DaemonSet` puts **one Traefik pod on every schedulable node**. This is best when traffic enters directly through your nodes' public IPs or a TCP LoadBalancer without a tunnel:

1. **Direct Node Entry (`hostPort` / `NodePort`):**
   - Every node listens on ports `80`/`443` locally.
   - An external DNS round-robin or L4 LoadBalancer can hit *any* node and land directly on a local Traefik pod with **zero extra cross-node network hop**.
2. **Real Client IP Preservation (`externalTrafficPolicy: Local`):**
   - Because Traefik is already on the node receiving the packet, kube-proxy does not need to SNAT/forward the packet to another node, preserving the client's true source IP.
3. **Automatic Node-Level High Availability:**
   - If a node crashes or reboots, Traefik remains available on all other nodes without waiting for the Kubernetes scheduler to reschedule a pod.

**Tradeoff:** On a 5-node cluster (or 4 untainted nodes), a `DaemonSet` runs 4–5 Traefik pods even if traffic is light, consuming extra RAM/CPU on every node.

---

## 3. Why `Deployment` Is Better with Cloudflare Tunnel (Our Setup)

In this cluster (`single-cluster/site.yml`), Traefik is deployed as a **`Deployment`** with `service.type: ClusterIP`:

1. **`cloudflared` Routes Internally via `ClusterIP`:**
   - `cloudflared` (2 replicas) connects **outbound** to Cloudflare and forwards incoming requests to `https://traefik.traefik.svc.k8scluster:443`.
   - Traffic never hits node `hostPort`s (`80`/`443`), so having a Traefik pod on every node gives no routing benefit.
2. **Client IP Comes from Cloudflare Headers:**
   - Cloudflare passes the real client IP in HTTP headers (`CF-Connecting-IP` / `X-Forwarded-For`), so `externalTrafficPolicy: Local` is not needed.
3. **Saves RAM & CPU on 8 GB Nodes:**
   - Running `replicas: 1` (or `replicas: 2` for HA) uses a fraction of the memory/CPU compared to running Traefik on every node, leaving more headroom for Prometheus, Loki, Kafka, OpenSearch, and MinIO.

---

## 4. Quick Comparison

| Feature | `Deployment` (Current) | `DaemonSet` |
| :--- | :--- | :--- |
| **Pods running** | Fixed count (`1` or `2` replicas) | 1 per node (4–5 pods) |
| **Best used with** | Cloudflare Tunnel / Cloud L7 LB | Direct NodePort / `hostPort` / Bare-Metal L4 LB |
| **Resource usage** | Lowest | Higher (scales with node count) |
| **HA option** | Set `replicas: 2` | Automatic across all nodes |
| **Client IP** | From `CF-Connecting-IP` header | From `externalTrafficPolicy: Local` |

---

## 5. How to Switch Later (If Needed)

In [site.yml](site.yml), under `Install or upgrade Traefik with Gateway API enabled`:
- **For HA `Deployment` (recommended if you want zero-downtime Traefik restarts):**
  ```yaml
  values:
    deployment:
      replicas: 2
  ```
- **For `DaemonSet` (if you later expose nodes directly without Cloudflare Tunnel):**
  ```yaml
  values:
    deployment:
      kind: DaemonSet
  ```
