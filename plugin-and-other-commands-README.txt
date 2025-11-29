#####Plugin & Other Advanced Commands#####

Helm allows plugins, registry login, etc. Useful when using OCI charts or private registries:

helm plugin [install \| list \| update \| uninstall \| verify] — manage Helm plugins. Plugins can extend Helm capability (e.g. pushing charts, interacting with registries). 

helm registry login <registry-url> / helm registry logout — login/logout from chart registries (especially OCI-based registries) if you pull/push charts from private registries. 

helm push <chart.tgz> <repo> — push a packaged chart to a remote chart repository (if you have permissions / publishing rights)
