# Argo CD Central Hub Ansible Role

Ansible role to install and configure a dedicated **Argo CD Central Management Hub** on Ubuntu/Debian, powered by lightweight **K3s**.

This role allows this machine to manage and deploy to multiple target Kubernetes clusters (EKS, GKE, Kubespray, on-prem) via GitOps, with native integration for Jenkins pipelines.

---

## Features
- **Lightweight Engine:** Installs K3s configured with minimum memory overhead (`--disable traefik --disable local-storage`).
- **Argo CD Core & Server:** Deploys official Argo CD manifests and configures `--insecure` mode for reverse proxies.
- **Argo CD CLI:** Downloads and installs `/usr/local/bin/argocd`.
- **Jenkins Integration:** Automatically shares `kubeconfig` with the `jenkins` user so Jenkins pipelines can interact with Argo CD and clusters out of the box.
- **Service Exposure:** Configurable via `NodePort` (default `30080` HTTP / `30443` HTTPS) or Nginx reverse proxy with Let's Encrypt SSL.
- **Credentials Output:** Automatically fetches and displays the initial admin password from the Kubernetes secret.

---

## Role Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `argocd_install_k3s` | `true` | Install K3s if not present. Set `false` if host already runs Kubernetes. |
| `k3s_extra_args` | `"--disable traefik --disable local-storage --write-kubeconfig-mode 644"` | Flags to pass to K3s installer. |
| `argocd_version` | `"v2.12.6"` | Version of Argo CD manifests to deploy. |
| `argocd_namespace` | `"argocd"` | Target Kubernetes namespace. |
| `argocd_admin_enable_apikey` | `true` | Enable `apiKey` (alongside `login`) for the `admin` account in `argocd-cm`. |
| `argocd_service_type`| `"NodePort"` | Service type (`NodePort`, `ClusterIP`, `LoadBalancer`). |
| `argocd_nodeport_http` | `30080` | NodePort for HTTP. |
| `argocd_nodeport_https`| `30443` | NodePort for HTTPS. |
| `argocd_agent_principal_enabled` | `true` | Deploy `argocd-agent-principal` (SA, RBAC, Deployment, Services) in the Argo CD namespace. |
| `argocd_agent_principal_auto_generate_pki` | `true` | Auto-generate `argocd-agent-ca`, `argocd-agent-principal-tls`, `argocd-agent-resource-proxy-tls`, and `argocd-agent-jwt` secrets if missing. |
| `argocd_agent_principal_image` | `"ghcr.io/argoproj-labs/argocd-agent/argocd-agent:latest"` | Container image for `argocd-agent-principal`. |
| `argocd_agent_principal_auth` | `"mtls:subject:CN=([^,]+)"` | Authentication method passed to `argocd-agent principal --auth`. |
| `argocd_agent_principal_allowed_namespaces` | `"cluster-*"` | Allowed namespaces pattern for incoming agents. |
| `argocd_agent_principal_service_type` | `"NodePort"` | Service type for `argocd-agent-principal` (`NodePort`, `ClusterIP`, or `LoadBalancer`). |
| `argocd_agent_principal_nodeport` | `30843` | NodePort when `argocd_agent_principal_service_type` is `NodePort`. |
| `argocd_cli_install` | `true` | Install `/usr/local/bin/argocd` binary. |
| `argocd_configure_jenkins_access` | `true` | Provide `jenkins` user with `~/.kube/config`. |
| `argocd_enable_https`| `false` | Enable Nginx reverse proxy with Let's Encrypt SSL. |
| `argocd_domain` | `"argocd.example.com"` | Domain for Let's Encrypt certificate. |
| `certbot_email` | `"pengseangsim210@gmail.com"` | Contact email for Let's Encrypt. |

---

## Quick Usage

### Standalone Playbook:
```bash
ansible-playbook -i inventories/dev/hosts.ini playbooks/argocd.yml
```

### Install onto the Jenkins VM:
```bash
ansible-playbook -i inventories/dev/hosts.ini playbooks/argocd.yml -e "argocd_target_hosts=jenkins"
```
