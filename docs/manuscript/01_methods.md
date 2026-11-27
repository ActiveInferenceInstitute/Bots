# Methods

Use unauthenticated, read-only GitHub APIs and a Git reference query to distinguish repository metadata from committed material. The metadata endpoint is `api.github.com/repos/ActiveInferenceInstitute/Bots`. Its `default_branch` field describes the configured name. The Git trees endpoint for `main` can show whether the name resolves to committed content. A comparison with `git ls-remote` over HTTPS provides a reference inventory independent of the tree request.

The audit covers only the reported public repository at the observation date. The repository name alone is insufficient evidence of domain, intent, planned methods, or ownership of material outside GitHub.
