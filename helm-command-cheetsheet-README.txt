Helm Commands Cheat Sheet (Full + Printable)

#####Repository Management#####
helm repo add <name> <url>
helm repo list
helm repo update
helm repo remove <name>
helm repo index <directory>

#####Installing / Deploying Charts#####
helm install <release> <chart>
helm install <release> <chart> --namespace <ns>
helm install <release> <chart> -f values.yaml
helm install <release> <chart> --set key=value
helm install <release> <chart> --dry-run --debug
helm upgrade <release> <chart>
helm upgrade --install <release> <chart>
helm rollback <release> [revision]
helm uninstall <release>

#####Listing & Status#####
helm list
helm list -A
helm status <release>
helm history <release>

#####Inspect Chart#####
helm show chart <chart>
helm show values <chart>
helm show readme <chart>
helm show all <chart>
helm pull <chart>
helm pull <chart> --untar

#####Debugging / Testing#####
helm lint <chart directory>
helm template <release> <chart>
helm test <release>

#####Get Release Details#####
helm get all <release>
helm get manifest <release>
helm get values <release>
helm get notes <release>
helm get hooks <release>

#####Chart Development#####
helm create <chart-name>
helm package <chart-directory>
helm dependency update <chart-directory>
helm dependency build <chart-directory>
helm dependency list <chart-directory>

#####Registry Commands#####
helm registry login <registry>
helm registry logout <registry>
helm push <chart.tgz> <registry>

#####Plugin Commands#####
helm plugin list
helm plugin install <url>
helm plugin update <plugin-name>
helm plugin uninstall <plugin-name>

#####Utility / Info Commands#####
helm version
helm env
helm search repo <keyword>
helm search hub <keyword>
helm help

#####Most Common Flags#####
--namespace <ns>
--values, -f <file.yaml>
--set key=value
--atomic
--wait
--timeout 5m
--dry-run
--debug
-A, --all-namespaces
