# DECISIONS.md — MCE 5.2 ocp-build-data Branch

Product decisions and rationale for the `mce-5.2` branch configuration.
Scaffolded from the MCE 5.1 configuration and updated for 5.2 as part of
[ACM-52816](https://redhat.atlassian.net/browse/ACM-52816).

## Product Identity

- **Decision**: `product: multicluster-engine`, `name: mce-5.2`, `csv_namespace: multicluster-engine`, `version: auto`, `MAJOR: 5`, `MINOR: 2`
- **Rationale**: `version: auto` derives 5.2.0. Distgit branch pattern remains `rhaos-{MAJOR}.{MINOR}-rhel-9`.

## OCP Target Versions

- **Decision**: `OCP_TARGET_VERSIONS: ["4.22", "4.23", "5.0", "5.1", "5.2"]`.
- **Rationale**: MCE 5.2 is the first 5.x ELC release and supports OCP 4.22 and 4.23. The OCP 5.3 target is omitted until its catalog is available.

## Git Source Branches

- **Decision**:
  - Available stolostron images: `backplane-5.2`
  - `hypershift-cli`, `hypershift-release`, `cluster-api-provider-kubevirt`, and `kube-rbac-proxy`: `release-5.2`
  - `hive`: `master`
  - `base-rhel9`: `openshift-base-rhel9`
- **Decision**: Keep the five assisted image configs, `cluster-api-provider-agent`, and `image-based-install-operator` on their current `backplane-5.1` targets pending confirmation of the intended MCE 5.2 ART source branches.
- **Rationale**: Public `release-5.2` refs exist for assisted-installer, assisted-installer-agent, and assisted-service, but currently alias the same commits as `backplane-5.1`. The intended ART branch mapping has not been confirmed. `assisted-image-service` has a SaaS Konflux 5.2 branch, `cluster-api-provider-agent` has a Konflux MCE 5.2 branch whose Dockerfile labels CPE 5.0, and `image-based-install-operator` has no MCE 5.2 branch; none has a clearly matching ART source target.

## Automation

- **Decision**: Keep `freeze_automation: true`.
- **Rationale**: Several source refs still await MCE 5.2 branches; keep the group frozen until release readiness is confirmed.

## MCE 5.1 Baseline (Retained as Reference)

The following 5.1 decisions remain in the copied config. Revalidate them against
MCE 5.2 sources before enabling automation; this bootstrap changes release
metadata and source branch targets only.

## Removed Components

- **Decision**: Drop `maestro` and `cloudevents-conductor`. Leave `cluster-proxy-addon` out.
- **Rationale**: Konflux `mce/5.1/operands/component-removal.yaml` deletes maestro and cloudevents-conductor. `cluster-proxy-addon` was already absent from ART 5.0. No components are added in 5.1. The shared Konflux base images that ART 5.0 already omitted (`cluster-api`, `cluster-api-aws-controller`, `apiserver-network-proxy`, `aws-encryption-provider`, `postgresql-12-centos7`, discovery test images) stay omitted.

## PQC Base Images and Go

- **Decision**: Keep the 5.0 streams. `rhel9` is `registry.redhat.io/ubi9/ubi-minimal-pqc:latest`. `rhel-9-golang` and `GO_LATEST` stay on Go 1.26. `ose-cli` stays `registry.redhat.io/openshift4/ose-cli-rhel9:v4.22` until `openshift5/ose-cli-rhel9:v5.0` is published.
- **Rationale**: 5.1 Dockerfiles that name a Go builder name `rhel_9_golang_1.26`. Do not switch any image back to standard `ubi-minimal`.

## Console Parents

- **Decision**: `console-mce.yml` builders are `rhel-9-nodejs-24` then `rhel-9-golang`, and the final stage is stream `rhel9`. The `rhel9-ubi` stream is removed.
- **Rationale**: `backplane-5.1` `Containerfile.mce` no longer has the 5.0 `ubi9/ubi` crypto-policy stage. Its three non-stage parents are `nodejs-24-minimal`, `golang-builder` 1.26, and `ubi-minimal-pqc`, in that order. `FROM build-base` is a same-stage reference and is not a fourth parent.
- **Decision**: Cachito npm paths are `.` and `frontend`. The Go module at `backend` is a `gomod` package, and `pkg_managers` lists `npm` and `gomod`.
- **Rationale**: `backplane-5.1` replaced the npm backend with `backend/go.mod`. Prefetch still looked for `backend/package-lock.json`. Package-manager detection only inspects the repository root, so the backend module has to be declared.

## Hypershift-cli Parents

- **Decision**: Keep the 5.0 parent list: builder `rhel-9-golang`, builder `rhel9`, final stream `rhel-9-nginx-124`. Do not use `member: base-rhel9`.
- **Rationale**: `release-5.1` `Containerfile.cli` has those three parents: the Go 1.26 builder, `ubi-minimal-pqc` as the policy stage, and `nginx-124` as the final stage.

## Must-gather Parents

- **Decision**: Builders `ose-cli` and `rhel-9-golang`, final stream `rhel9` (not `member: base-rhel9`).
- **Rationale**: `backplane-5.1` `build/Dockerfile.rhtap` has those three parents, and the final stage is `ubi-minimal-pqc`. The go-toolset stage still has `COPY --chown=default`. ART replaces that stage with `openshift/golang-builder`, which has no user `default`, so the upstream Dockerfile needs `USER 0` before `COPY`. That edit is on `backplane-must-gather`, not in this image config. The 5.0 Dockerfile already has the fix; `backplane-5.1` does not.

## Backplane-operator Parents

- **Decision**: Keep builder `rhel9`, builder `rhel-9-golang-1.26`, and final `member: base-rhel9`.
- **Rationale**: `backplane-5.1` `build/Dockerfile.rhtap` still has three non-stage `FROM` lines (cloner, Go 1.26 builder, `ubi-minimal-pqc`). The cloner line in git names standard `ubi-minimal`; Doozer substitutes the `rhel9` PQC stream for that parent.

## Azure Service Operator Build VM

- **Decision**: `azure-service-operator.yml` sets `konflux.vm_override` to `linux-m2xlarge/amd64` for `x86_64` and `linux-m2xlarge/arm64` for `aarch64`.
- **Rationale**: The 5.1 controller compile exceeds the default 8Gi hosts. On `aarch64` that default is the `linux/arm64` VM (`m6g.large`, 8Gi). On `x86_64` the default `linux/x86_64` build runs in-cluster with an 8Gi step limit, even when the node has more memory. `linux-m2xlarge` is the 32Gi memory-optimized flavor (`m6a.2xlarge` / `m6g.2xlarge`). Konflux documents it as the larger replacement for the default arm64 host, other `ocp-build-data` branches select hosts with `konflux.vm_override`, and both flavors are available on `kflux-ocp-p01`. `ppc64le` and `s390x` already build on larger hosts and stay on those defaults.

## Azure Service Operator Dockerfile

- **Decision**: `azure-service-operator.yml` no longer rewrites `COPY` lines.
- **Rationale**: `backplane-5.1` `stolostron/Dockerfile.stolostron` already copies `v2/` and `stolostron/crds`. The 5.0 replacements do not match `COPY v2/ ./`, which fails the rebase, and `v2/stolostron/crds` does not exist. The Go module path stays `v2`.

## Assisted Image Service Parents

- **Decision**: `assisted-image-service.yaml` keeps builder `rhel-9-golang` and final `member: base-rhel9`. The extra builder `member: base-rhel9` is removed.
- **Rationale**: `backplane-5.1` commit `4cbecce` removes the `AS packages` stage from `Dockerfile.image-service-mce`. The file now has two non-stage `FROM` lines: `ubi9/go-toolset:1.26` and final `ubi-minimal-pqc`. Doozer requires one parent entry per non-stage `FROM`. The remaining entries match the other assisted images.

## Assisted Images

- **Decision**: The five assisted images stay in the ART image set and stay out of `bundle/art.yaml` `external-images`.
- **Rationale**: ART 5.0 builds them and Konflux 5.1 still has them. Doozer fills those references from the ART builds. `postgresql_16` is an external digest pin. `ip_address_manager` is a chart key, not an image pin. The baremetal OSE image is an external pin.

## External OSE Images

- **Decision**: Pin both OSE images on the stage registry at the 5.1 tags: `registry.stage.redhat.io/openshift5/ose-cluster-api-rhel9:v5.1` and `registry.stage.redhat.io/openshift5/ose-baremetal-cluster-api-controllers-rhel9:v5.1`.
- **Rationale**: Same registry and `openshift5` namespace as the 5.0 stage pins, with the tag bumped to `v5.1`, until OCP 5 is published on the production registry.

## Bundle Metadata

- **Decision**: Package channel and `defaultChannel` are `stable-5.1`, `currentCSV` is `multicluster-engine.v5.1.0`. `bundle/metadata/annotations.yaml` channels and the default channel are also `stable-5.1`. `OPERATOR_VERSION` is `5.1.0`. `olm.maxOpenShiftVersion` is `5.2`. `olm.skipRange` is `>=2.17.0-0 <5.1.0`. The `art.yaml` updates entry searches `5.1.0` and replaces `5.1.0`.
- **Rationale**: The package file does not set the annotation channels. The updates block exists so the FBC build can move the channel head. The community CSV on `backplane-5.1` is still `multicluster-engine.v0.0.1`; product metadata is applied in place and the 5.1 CRDs are kept. `relatedImages` and `OPERAND_IMAGE_*` follow the 5.1 chart keys plus the operator images ART still builds, without `maestro`, `cloudevents_conductor`, or `postgresql_15`.

## Operator Bundle in Advisory RPAs

- **Decision**: `mce-operator-bundle` is in both the stage and prod advisory RPAs.
- **Rationale**: Live ART 2.9 through 5.0 put it in both. Prod delivery of the catalog still also goes through the FBC pipeline. The FBC stage ReleasePlan is `mce-advisory-stage-auto-5-1`, admitting through `mce-advisory-stage-5-1`.

## Scan Schedule

- **Decision**: `--group=mce-5.1` is added immediately after `--group=mce-5.0` in the layered-products scan schedule.
- **Rationale**: That schedule now lives in GitLab `art-config` (`argocd/project/art-acm-tenant/18_pipeline-schedule-layered-products-scan.yaml`) after ART-24826 moved the Argo CD config out of `art-tools`. `aos-cd-jobs` `nonOCPGroups` is not the scan source. The same art-config FBC release pipeline allowlist includes `mce-5.1` next to `mce-5.0`, or `release-from-fbc` rejects the group.

## Historical 5.1 branch-setup notes

- It rewrites only `images/*.yml`, so `assisted-*.yaml` stayed on `backplane-5.0` until patched.
- It copied `maestro` and `cloudevents-conductor` forward.
- It kept the 5.0 console parents (`rhel9-ubi` plus two Node streams) and the must-gather `member: base-rhel9` final stage.
- `ruamel` dropped the leading `---` in `streams.yml`; that marker was restored. `rhel9.image` was already the PQC pullspec, so the `--rhel-stream` write did not change the image.
- It collapsed `OCP_TARGET_VERSIONS` onto one line and left the 5.0 version comment in place. The list is `4.22, 4.23, 5.0, 5.1, 5.2`, restored as a multi-line array.
- It does not edit Konflux release data, `backplane-operator`, Tide, or `art-tools`.
