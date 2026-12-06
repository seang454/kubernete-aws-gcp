Recommended Split

   Machine                               │ Services                             │ Est. RAM                  │ Est. Disk (initial)
  ───────────────────────────────────────┼──────────────────────────────────────┼───────────────────────────┼───────────────────────────
   VM 1 (Core CI/CD + GitOps)            │ jenkins, harbor, vault, argocd (K3s) │ ~6.0–6.5 GB / 8 GB        │ ~25–35 GB / 160 GB
   VM 2 (Security + Quality + Artifacts) │ sonarqube, nexus, defectdojo, trivy  │ ~6.0–7.0 GB / 8 GB        │ ~20–30 GB / 160 GB