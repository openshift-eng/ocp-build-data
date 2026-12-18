# DECISIONS.md — SUB 0.23 ocp-build-data Branch

Product decisions and rationale for the `sub-0.23` branch configuration.
Created as part of JIRA ticket [HYPBLD-916](https://redhat.atlassian.net/browse/HYPBLD-916).

## Product identity

- **Decision**: `product: submariner`, `name: sub-0.23`, `csv_namespace: rhacm2`, group prefix `sub`.
- **Rationale**: Submariner is a new product in the ART catalog. It shares the `art-acm-tenant` namespace, kubeconfig, and ACM Enterprise Contract policies with ACM and MCE. The application name is `sub-0-23` and component names are `sub-0-23-{image key}`. The file-based catalog application is `fbc-sub-0-23`. Do not reuse `submariner-0-23`.
- **Version**: `group.yml` `version` is `0.23.5`, the operator version. Advisory `product_version` stays `2.16`. `vars.CPE_VERSION` is `2.16` so image CPE labels render `cpe:/a:redhat:acm:2.16::el9`. The catalog `cpe_product_name` is `acm`.

## Where the release lives

- **Decision**: Reuse `registry-art-acm-stage`, `registry-art-acm-prod`, `fbc-art-acm-stage`, `fbc-art-acm-prod`, and ReleasePlan `acm-images-base-silent`. No new Enterprise Contract policy. No `sub-0.23` entry in `acm-base-images-silent-prod-rhel9.yaml`. No new cluster namespace. Delivery repos are already under `rhacm2/`, so Submariner is not added to the art-acm registry constraint.
- **Admissions**: `sub-advisory-stage-0-23`, `sub-advisory-stage-auto-0-23`, `sub-advisory-prod-0-23`, `sub-fbc-stage-0-23`, `sub-fbc-prod-0-23`.
- **FBC stage plan**: `fbc_stage_release_plans[(0, 23)]` is `sub-advisory-stage-auto-0-23`. The tuple is the Submariner version. The auto admission uses pipeline revision `development`. The manual stage admission uses revision `production`.
- **Advisory identity**: product id `[609]`, product name `Red Hat Advanced Cluster Management for Kubernetes`, product version `2.16`. ProdSec annotations are `stream_name: rhacm`, `cpe_name: acm`, `rhel_target: el9`. No new prodsec file. File-based catalog admissions use product version `fbc`.

## OCP range

- **Decision**: `OCP_TARGET_VERSIONS` is `4.14` through `4.21`. `MAJOR` is `4` and `MINOR` is `21`, the same Brew branch as ACM 2.16.
- **Rationale**: Those are the Submariner 0.23 catalogs. The product tenant also builds catalogs for 4.22 and 5.0, and those catalogs on main contain stable-0.24 and stable-0.25 only. Leaving them out stops a later pass from adding them back because the Konflux admission lists `submariner-fbc-4-22` and `submariner-fbc-5-0`.
- **Bundle annotation**: `com.redhat.openshift.versions=v4.15-v4.19` stays on `bundle.Dockerfile.konflux`.

## Images

- **Decision**: Nine images from the Submariner 0.23 Konflux stage admission, plus `base-rhel9` with `for_release: false` and `base_image_release.enabled: false`.
- **Git**: `git@github.com:submariner-io/<repo>.git` on `release-0.23`. The public URL is only the web link. `public_upstreams` keeps only the `openshift-priv/ocp-build-data` to `openshift-eng/ocp-build-data` mapping used by `base-rhel9`.
- **Dockerfiles**: The `*.konflux` Dockerfiles. Konflux component URLs that point at Fedora or the plain shipyard Dockerfile are not the ART build inputs.
- **Streams**: `rhel-9-golang` and `rhel-9-golang-1.26` are `registry.redhat.io/openshift/golang-builder:golang-builder-v1.26-rhel9`. `rhel9` is `registry.redhat.io/ubi9/ubi-minimal:9.7` and is the operator runtime and the base-rhel9 parent. `ubi9` is `registry.redhat.io/ubi9/ubi:9.7` for every full `ubi9` or `ubi9/ubi` stage, including nettest. The bundle parent is `scratch`. ACM 2.16 `streams.yml` and `releases.yml` are not copied. There is no `releases.yml` on this branch until an assembly is cut.
- **Parents**: Gateway, globalnet, route-agent, lighthouse-agent, lighthouse-coredns, and subctl have the Go 1.26 builder stream and then stream `ubi9`. Nettest has only stream `ubi9`. The operator has the Go 1.26 builder stream and then stream `rhel9`. The from-entry count matches the Dockerfile FROM count.
- **Bundle**: `update-csv` is only on `submariner-bundle`. `manifests-dir` is `bundle`, `bundle-dir` is `manifests`, and the registry is `image-registry.openshift-image-registry.svc:5000`. `valid-subscription-label` is the existing annotation. `bundle_delivery_repo_name` is `rhacm2/submariner-operator-bundle`. `bundle_name_override` is not set. The bundle is in both the stage and prod advisory admissions. The bundle image has no enabled RPM repos because its only parent is scratch.
- **Dependents**: Every image that appears in the CSV has `dependents: [submariner-bundle]`. `subctl` does not, and it is not in `bundle/image-references`.
- **Names**: The filename and image key stay `submariner-bundle`. `distgit.component` is the Brew label, such as `submariner-operator-bundle-container`, with no `sub-` prefix. Doozer checks the image key against `dependents`.
- **Owners**: `multi-cluster-networking@redhat.com`. No `jira` block.
- **Arches**: `x86_64`, `aarch64`, `ppc64le`, `s390x`.

## Generated bundle component

- **Decision**: Leave `sub-0-23-submariner-bundle-bundle` out of the advisory mapping.
- **Rationale**: Doozer can create that Konflux component because the bundle image has `update-csv`. If a release fails because it is missing, add it with its own tag, not a second `v0.23` on `rhacm2/submariner-operator-bundle`.

## Catalogs and channels

- **Decision**: Do not clone `stolostron/submariner-operator-fbc` and do not add per-OpenShift catalog images to this branch. ART builds catalogs from `OCP_TARGET_VERSIONS`.
- **Package**: `submariner`. The channel list and the default channel are both `stable-0.23`. `metadata.name` stays `submariner.v0.23.5`, `spec.version` stays `0.23.5`, and `metadata.namespace` stays `placeholder`.
- **Pullspecs**: `bundle/image-references` has one tag per CSV image. The placeholder is `image-registry.openshift-image-registry.svc:5000/rhacm2/<tag>:latest`. Related image names are not renamed. `quay.io/submariner` in `alm-examples` stays, because that is sample CR text. There is no `art.yaml`.
- **Shared package**: `tests/test_fbc.py` allows `submariner` for `submariner-tenant` and `art-acm-tenant`.

## Advisories

- **Decision**: Stage tags are `v0.23`, `{{ release_timestamp }}`, and `sha-{{ digest_sha }}`. Prod tags are `v0.23` and `sha-{{ digest_sha }}`.
- **Text**: The 0.23 Konflux ReleasePlan description, solution, synopsis, and topic are copied onto the stage, stage-auto, and prod ReleasePlans. The solution URL is `https://docs.redhat.com/documentation/en-us/red_hat_advanced_cluster_management_for_kubernetes/2.16/`.
- **Signing**: Stage admissions have no sign block. Prod uses `hacbs-signing-pipeline-config-redhatrelease2` and `konflux-cosign-signing-production`.

## Scaffold

- **Decision**: The branch is created from `main`, which has no `group.yml` and no `images/` directory. ACM 2.16 supplies the `group.yml` shape and the Konflux file layout. MCE 2.11 supplies the FBC map shape. Neither image list is copied. `art-migration` is not run.
