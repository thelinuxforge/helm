#####Template / Dry-Run / Debug / Inspection Commands#####

These help when you want to preview what Helm will deploy, validate charts, or test before actual deployment.

helm template <release-name> <chart> — render the chart templates locally as plain Kubernetes YAML (without installing). Good to inspect what will get created. 

helm install ... --dry-run --debug — simulate an installation without applying changes. Useful to validate chart config, hooks, manifests, etc., before real deployment.
