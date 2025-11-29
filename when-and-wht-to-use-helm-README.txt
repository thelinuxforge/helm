#####When & Why to Use — Quick Context (Given Your Background)#####

Given you've used AWS (EKS), GCP (GKE), Terraform, Kubernetes, CI/CD pipelines etc., here’s how you’ll use many Helm commands in practice:

Use repo management (helm repo add/update/list) when you want to pull standard charts (e.g. Bitnami, cert-manager) or add your org’s private repo.

Use install/upgrade/uninstall when deploying microservices, infra components (databases, exporters), or upgrading via CI/CD pipelines.

Use template / dry-run / get manifest when you want to inspect generated Kubernetes manifests (especially when integrating with GitOps or Helm-as-code).

Use rollback / history / status / get when things go wrong (bad deploy, config drift) — helps for disaster recovery / debugging. This matches well with your disaster-recovery / infrastructure automation experience.

Use chart management / dependency / packaging when building your own Helm charts (for custom applications or internal tooling) — given you already use Terraform + Helm + GitOps, these will be helpful when you want reusable internal charts.
