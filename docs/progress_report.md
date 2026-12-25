# Progress report

## 2026-12-25: Repo layout for lab and production decided

Files under `infrastructure/` and `apps/` hold the production versions, fields and config. The lab patches them inline through `patches:` in `clusters/lab/*.yaml`. Promoting a change means moving the lab patch into the shared file. Both clusters follow `main`, so an edit in a shared file reaches production once pushed, for every component listed in `clusters/production/kustomization.yaml`. Design: `docs/superpowers/specs/2026-12-23-fleet-layout-design.md`. Not rolled out yet.

- `source-watcher` is not in the bootstrapped Flux components, so `ArtifactGenerator` and `ExternalArtifact` do not work on these clusters.
- Gateway API CRDs are applied from upstream before Traefik. `Gateway` objects and `ClusterIssuer` go in `infrastructure/configs/<component>/`, applied after their controller.
- Commit 8fcf894, which is on `origin/main`, enables Longhorn in the lab. Removing `storage.yaml` from `clusters/lab/kustomization.yaml` makes Flux uninstall it, which can get stuck while `deletingConfirmationFlag` is `false`.
