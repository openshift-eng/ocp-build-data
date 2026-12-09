# DECISIONS.md — ACM 5.2 ocp-build-data Branch

Product decisions and rationale for the `acm-5.2` branch configuration.
Created for [ACM-52816](https://redhat.atlassian.net/browse/ACM-52816), using
the ACM 5.1 and MCE 5.1 ART bootstraps as references.

## Release Metadata

- **Decision**: Keep `version: auto`, set `MAJOR: 5` and `MINOR: 2`, and retain `operator_stable_channel_name: stable-5.2`.
- **Rationale**: Derives the 5.2.0 version and uses the 5.2 stable channel.

## OCP Target Versions

- **Decision**: `OCP_TARGET_VERSIONS` includes `5.0`, `5.1`, `5.2`, and `5.3` (N−2 through N+1).
- **Rationale**: The ACM 5.2 release targets OCP 5.0–5.3.

## Image Sources and Bundle

- **Decision**: Retarget ACM image sources from `release-5.1` to `release-5.2`; keep base image sources on `openshift-base-rhel9`.
- **Rationale**: The corresponding public release branches exist for the configured image sources.
- **Decision**: Set the operator bundle component override to `acm-5-2-acm-operator-bundle`.
- **Rationale**: Keeps the Konflux bundle component name aligned with the 5.2 group.

## Automation

- **Decision**: Keep `freeze_automation: true`.
- **Rationale**: The branch remains frozen until release readiness is confirmed.
