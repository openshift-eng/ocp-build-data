# DECISIONS.md — GLO 1.7 ocp-build-data Branch

Product decisions for the `glo-1.7` branch. Created for [HYPBLD-911](https://redhat.atlassian.net/browse/HYPBLD-911).

There is no `glo-1.6` ART branch. File shape comes from upstream `acm-2.16`. The FBC admission shape comes from `mce-2.11`. Neither product's image list is copied.

## Product Identity

- **Decision**: `product: multicluster-globalhub`, `name: glo-1.7`, `csv_namespace: multicluster-global-hub`
- **Rationale**: Delivery repos already use the `multicluster-globalhub/` namespace, matching how `product: rhacm2` and `product: multicluster-engine` follow their delivery namespaces. The group prefix stays `glo` via `build_data_group_prefix`, so Konflux applications are `glo-1-7` and `fbc-glo-1-7`. Those names must not reuse the product-tenant names `release-globalhub-1-7` and `*-globalhub-1-7`.
- **CPE**: `multicluster_globalhub`, taken from the bundle label `cpe:/a:redhat:multicluster_globalhub:1.7::el9`.

## Where it runs

- **Decision**: New product in `art-acm-tenant`, same namespace MCE already shares with ACM. Build-time and FBC policies are `registry-art-acm-stage` and `fbc-art-acm-stage`. Base images release through the existing `acm-images-base-silent` plan.
- **Rationale**: No new cluster namespace, and no copy of `registry-standard-stage` or `fbc-acm-multicluster-glo-stage`.

## Version

- **Decision**: `version: 1.7.5`. Advisory `product_version` is `"1.7.5"`. `MAJOR: 4`, `MINOR: 21`.
- **Rationale**: The stage Konflux RPA says `1.7.4`. The `release-1.7` CSV is `multicluster-global-hub-operator.v1.7.5` with `spec.version: 1.7.5`. Distgit is `rhaos-4.21-rhel-9`, the same Brew branch ACM 2.16 uses. Major and minor are the OCP stream, not 1 and 7.

## OCP Target Versions

- **Decision**: `4.16` through `4.21`.
- **Rationale**: `globalhub-catalog-1.7` publishes catalogs `4-16` through `4-21`. ACM 2.16's ART list (`4.19`–`4.22`) and MCE 2.11's list are not GLO's list.

## Images

Six components, from `acm-multicluster-glo-1-7-rpa-stage.yaml`. The default Konflux patch sets every revision to `release-2.16`. Grafana and the bundle override that to `release-1.7`.

| Image | Repository | Revision | Dockerfile | Delivery repo |
| --- | --- | --- | --- | --- |
| multicluster-global-hub-operator | stolostron/multicluster-global-hub | release-2.16 | operator/Containerfile.operator | multicluster-globalhub/multicluster-globalhub-rhel9-operator |
| multicluster-global-hub-manager | same | release-2.16 | manager/Containerfile.manager | multicluster-globalhub/multicluster-globalhub-manager-rhel9 |
| multicluster-global-hub-agent | same | release-2.16 | agent/Containerfile.agent | multicluster-globalhub/multicluster-globalhub-agent-rhel9 |
| glo-grafana | stolostron/glo-grafana | release-1.7 | Containerfile.konflux | multicluster-globalhub/multicluster-globalhub-grafana-rhel9 |
| postgres-exporter | stolostron/postgres_exporter | release-2.16 | Containerfile.konflux | multicluster-globalhub/multicluster-globalhub-postgres-exporter-rhel9 |
| multicluster-global-hub-operator-bundle | stolostron/multicluster-global-hub-operator-bundle | release-1.7 | Containerfile.bundle | multicluster-globalhub/multicluster-globalhub-operator-bundle |

Git URLs use `openshift-priv/stolostron-<repo>`. The public URL is only the web link. `public_upstreams` strips the `stolostron-` prefix. A longer mapping sends `ocp-build-data` to `openshift-eng`, because the generic stolostron mapping does not apply to that repository.

Konflux component names are `glo-1-7-<image key>`.

## Bundle

- **Decision**: `update-csv` is only on `multicluster-global-hub-operator-bundle`. `manifests-dir: bundle`, `bundle-dir: manifests`. The other five images list that bundle in `dependents` and do not carry `update-csv`.
- **Rationale**: Doozer reads the CSV from the same git checkout as the image that owns `update-csv`. The CSV is not in `multicluster-global-hub`.
- **Package**: `multicluster-global-hub-operator-rh`, channel `release-1.7`. The source annotations say `multicluster-global-hub-operator`. The FBC admission allows the Red Hat package name, which is also the package label already on `Containerfile.bundle`.
- **konflux-patch.sh**: The script stays in `Containerfile.bundle`. If the CSV still has ART placeholders, the script rewrites them to the existing Konflux digest pins. If the quay tags are still present, the old substitutions run. Registry pullspecs already written by an ART rebase are left alone. `relatedImages` is appended only when that block is absent, and the package annotation substitution is anchored so `multicluster-global-hub-operator-rh` is not rewritten to `multicluster-global-hub-operator-rh-rh`.

## External operand

- **Decision**: `postgresql-16` is the only `art.yaml` external image. Its replace pullspec is `registry.redhat.io/rhel8/postgresql-16:latest`, the ACM 2.16 pin. It is not an ocp-build-data image.
- **Rationale**: Operator, manager, agent, grafana, and postgres-exporter are ART builds even though the CSV currently pins a grafana snapshot tag and `quay.io/prometheuscommunity/postgres-exporter`.

## Streams

- **Decision**: Go 1.26 (`golang-builder-v1.26-rhel9`), `ubi9/ubi-minimal:9.7`, and `openshift4/ose-cli-rhel9:v4.21`, copied from upstream `acm-2.16`.
- **Rationale**: The five non-bundle Dockerfiles are `golang-builder-v1.26-rhel9` plus `ubi9/ubi-minimal`. This release is not in the PQC era, so the runtime parent is `images/base-rhel9.yml` on `ubi-minimal:9.7`, not a PQC base. `base-rhel9` is `for_release: false` and is not added to `acm-base-images-silent-prod-rhel9.yaml`. GLO reuses the existing `acm-images-base` silent ReleasePlan for the shared ART base.

## Catalogs

- **Decision**: No ocp-build-data images for `globalhub-catalog-1.7`. One Konflux application, `fbc-glo-1-7`, and one `fbc_stage_release_plans` entry, `(1, 7) → glo-advisory-stage-auto-1-7`.
- **Rationale**: ART FBC replaces the six Konflux catalog images built from `stolostron/multicluster-global-hub-operator-catalog`.

## Advisory

- **Decision**: Errata product id `849`, name `Multicluster Global Hub`. Solution URL is the ACM 2.16 Multicluster Global Hub documentation page already on the Konflux release plan.
- **Auto-stage RPA**: The December 2026 ACM layout (`!!26050`) gives the auto ReleasePlan its own admission, `glo-advisory-stage-auto-1-7`, whose pipeline revision is `development`. The manual plan still admits through `glo-advisory-stage-1-7`. The spec note that named only `glo-advisory-stage-1-7` matches the layout from before that split.

## Owners

- **Decision**: `acm-cicd@redhat.com` on every product image, matching the ACM and MCE ART bootstrap. `base-rhel9` stays owned by `aos-team-art@redhat.com`.
