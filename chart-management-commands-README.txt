#####Chart Management Commands#####

These are commands you use when developing a chart (i.e. package for deploying apps) or preparing charts to share.

helm create <chart-name> — scaffold a new Helm chart with boilerplate (chart structure, templates, values.yaml etc.). 

helm package <chart-dir> — package a chart directory into a packaged chart archive (e.g. .tgz). Useful for distributing or publishing charts. 

helm lint <chart-dir> — examine a chart for possible issues (syntax, schema validation, best-practice warnings). Good before packaging or deploying. 

helm dependency [build \| update \| list] <chart-dir> — handle chart dependencies: build (download dependencies per Chart.lock), update based on Chart.yaml, list existing dependencies.
