#####Chart Inspection / Info Commands#####

If you just want to check what a chart contains before using it:

helm show chart <chart> — show chart metadata (name, version, description, dependencies, etc.). 

helm show values <chart> — show default values (i.e. the values.yaml) of a chart. Useful to see config you can override. 

helm show all <chart> — show all info about the chart (metadata, values, README, etc.). 

helm pull <repo/chart> (or helm fetch for older versions) — download a chart from a repository to your local filesystem (optionally --untar to extract). Useful if you want to inspect or customize it before installing.
