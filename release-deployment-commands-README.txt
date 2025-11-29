#####Release / Deployment Commands — install / upgrade / uninstall etc.#####

These are most commonly used when you want to deploy or manage applications in your cluster (release = deployed chart).

helm install <release-name> <chart> — install a chart (from a repo or local path) as a release with the given name. This deploys the resources defined in the chart to your cluster. 

helm install <release-name> <chart> --namespace <ns> — install into a specific Kubernetes namespace (not default). 

helm install <release-name> <chart> --values values.yaml (or -f values.yaml) — install with custom configuration (override defaults) by passing a values file. 

helm upgrade <release-name> <chart> — upgrade an existing release to a new chart version (or same chart but new values), applying changes without needing full delete + install. 

helm upgrade --install <release-name> <chart> — “install or upgrade”: if release doesn’t exist, installs; else upgrades. Convenient for automation / CI/CD when you may or may not have release present. 

helm uninstall <release-name> (or helm delete <release-name> — older alias) — delete/uninstall a release, removing deployed resources from cluster. 

helm list (or helm ls) — list all current releases in current namespace. Using -A (or --all-namespaces) lists across all namespaces.
