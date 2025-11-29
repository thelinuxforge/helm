#####Repository Management Commands#####

These deal with managing Helm chart repositories (where charts are stored/fetched from).

helm repo add <name> <repo-url> — add a new chart repository to your local Helm config. 

helm repo list — list all chart repositories you have configured locally. 

helm repo update — fetch the latest index/list of charts from all configured repos (so you can see newest charts/versions). 

helm repo remove <name> — remove a repo from your configuration. 

helm repo index <dir> — generate an index file (useful when you're hosting your own repository locally or privately).
