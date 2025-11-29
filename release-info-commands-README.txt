#####Rollback / History / Release Info Commands#####

When you want to inspect or revert releases:

helm history <release-name> — show revision history for a release (past installs/upgrades, with timestamps/status) so you can know which revision to roll back to. 

helm rollback <release-name> [revision] — roll back a release to a previous revision. If you omit revision number, defaults to previous one. Useful if a new upgrade caused issues. 

helm status <release-name> — display current status of the named release (deployed, failed, pending, etc.), including info about when and how it was deployed. 

helm get [all \| manifest \| values \| hooks \| notes \| metadata] <release-name> — fetch various info about an existing release: full info, manifest (YAML deployed), values used, release notes, hooks, metadata. Very useful for debugging / audit / introspection.
