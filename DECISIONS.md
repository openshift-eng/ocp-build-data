# GAT 3.20 ART build-data decisions

Recorded for HYPBLD-925. This branch was created from `main` (no `group.yml` and no `images/`). ACM 2.16 supplied the file shape. MCE 2.11 supplied the single-entry FBC release-plan map. Neither image list was copied. There is no `gat-3.19` ART branch.

## Identity

- Group name `gat-3.20`. Konflux application `gat-3-20`. Components `gat-3-20-{image key}`.
- Catalog product id `gatekeeper`. `group.yml` `product` is `gatekeeper`. Errata product id is 727, product name Gatekeeper.
- CPE product name `gatekeeper`, from `cpe:/a:redhat:gatekeeper:3.20::el9`.
- `csv_namespace` is `gatekeeper`. The CSV `metadata.namespace: placeholder` is left as the unfilled operator-sdk field.
- Distgit components are `gat-gatekeeper-container`, `gat-gatekeeper-operator-container`, and `gat-gatekeeper-operator-bundle-container`.
- The file-based catalog application is `fbc-gat-3-20`. `gatekeeper-operator-3-20` is not reused.

## Version

- `group.yml` `version` is `3.20.2`, matching `VERSION` and the CSV.
- Advisory `product_version` is `3.20.2`. The Konflux stage and prod admissions say `"3.20"`; that value was not copied.
- `MAJOR` is 4 and `MINOR` is 21, so the distgit branch is `rhaos-4.21-rhel-9`.
- The operand stays at Gatekeeper v3.20.1 (`GATEKEEPER_VERSION`). It is not bumped to 3.20.2.
- Advisory tags follow current ACM, with `v3.20` in place of the Konflux `{{ labels.version }}` tags. Stage: `v3.20`, `{{ release_timestamp }}`, `sha-{{ digest_sha }}`. Prod: `v3.20`, `sha-{{ digest_sha }}`.

## OpenShift targets

Catalogs that contain channel 3.20: 4.14, 4.16, 4.18, 4.19, 4.20, 4.21, 4.22, 4.23, 5.0, 5.1. There is no 4.15 or 4.17 catalog. 5.0 and 5.1 are OpenShift catalog versions. `com.redhat.openshift.versions: v4.14` stays the minimum and is not replaced by this list.

## Images

The component list is the three entries in `gatekeeper-operator-3-20-stage`:

| Image key | Git | Revision | Dockerfile | Delivery repo |
| --- | --- | --- | --- | --- |
| gatekeeper | stolostron/gatekeeper | release-3.20 | build/Dockerfile.rhtap | gatekeeper/gatekeeper-rhel9 |
| gatekeeper-operator | stolostron/gatekeeper-operator | release-3.20 | build/Dockerfile.rhtap | gatekeeper/gatekeeper-rhel9-operator |
| gatekeeper-operator-bundle | stolostron/gatekeeper-operator | release-3.20 | build/bundle.Dockerfile.rhtap | gatekeeper/gatekeeper-operator-bundle |

Git URLs are `git@github.com:openshift-priv/stolostron-<repo>.git`. The public URL is only the web link. All three revisions are `release-3.20`.

`bundle_name_override` is not set. `bundle_delivery_repo_name` is `gatekeeper/gatekeeper-operator-bundle`. The bundle is in both the stage and prod advisory admissions.

`update-csv` is only on the bundle image: `manifests-dir: bundle`, `bundle-dir: manifests`. The operand and the operator list `dependents: [gatekeeper-operator-bundle]` and have no `update-csv`. The CSV lives in `stolostron/gatekeeper-operator`.

The operand and operator Dockerfiles are `golang-builder-v1.26-rhel9` then `ubi9/ubi-minimal`. The bundle Dockerfile is `ose-cli-rhel9` then `scratch`, so its `from` list is the `ose-cli` stream plus literal `scratch`.

## Streams and base image

This release is not in the PQC era. Streams are Go 1.26 (`golang-builder-v1.26-rhel9`), `ubi9/ubi-minimal:9.7`, and `openshift4/ose-cli-rhel9:v4.21`.

`images/base-rhel9.yml` is the in-group parent (`for_release: false`). `base_image_release.enabled` is false so Doozer does not admit `gat-3-20-base-rhel9` through `acm-images-base-silent`. That ReleasePlan is reused and has no GAT line. RHEL 9.9 BaseOS and AppStream repo definitions follow ACM 2.16.

## Where the release lives

Gatekeeper is a new product in `art-acm-tenant`, the same namespace MCE shares with ACM. Policies are `registry-art-acm-stage` and `fbc-art-acm-stage`. There is no new Enterprise Contract policy and no new cluster namespace. `fbc_stage_release_plans` maps `(3, 20)` to `gat-advisory-stage-auto-3-20`.

Kubeconfig env is `ACM_KONFLUX_SA_KUBECONFIG`.

The product-tenant policies `registry-standard-stage` and `fbc-stage` are not copied. `gatekeeper-operator-3-20-stage` is the source admission for the component list, not the ART admission name.

## Catalogs and advisory text

Upstream `gatekeeper-operator-fbc` is not an ocp-build-data image. ART replaces it with application `fbc-gat-3-20`. File-based catalog admissions allow package `gatekeeper-operator-product`.

Auto-stage admission `gat-advisory-stage-auto-3-20` uses pipeline revision `development`. Manual stage `gat-advisory-stage-3-20` and prod `gat-advisory-prod-3-20` use `production`.

The ReleasePlan description, solution, synopsis, and topic are the Konflux 3.20 release-note body, including the 3.20 parameter list. The documentation URL in that body is `https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/2.16/html/governance/gk-operator-overview`.

## Bundle source

`bundle/image-references` names `gatekeeper-rhel9` and `gatekeeper-rhel9-operator` at `image-registry.openshift-image-registry.svc:5000/gatekeeper/...:latest`. Those placeholders are used for `RELATED_IMAGE_GATEKEEPER`, the operator container image, and `relatedImages`. The operator is added to `relatedImages`. `metadata.name` stays `gatekeeper-operator-product.v3.20.2`. No new package file. Channel annotations stay `3.20` / `stable` / `gatekeeper-operator-product`.

`build/konflux-patch.sh` remains. If the CSV pullspecs are already `registry.redhat.io/gatekeeper/...@sha256:...` digests, the script exits and leaves the ART rebase in place. It does not rename `gatekeeper-operator-product`.

No `art.yaml`. Neither pullspec is external. The Global Hub `postgresql-16` entry is not copied.

## Not in this branch

- No `releases.yml`. Assemblies are enabled, and the first assembly is created after builds exist.
- No `gat-3.20` entry in `acm-base-images-silent-prod-rhel9.yaml`.
- GLO 1.7 is not a scaffold and is not waited on.
- `art-migration` was not run. There is no Gatekeeper profile.
