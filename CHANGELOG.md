# Changelog


## 2026-12-30

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/210)
- Add a reminder about stale PRs to the Mergeable rules (`.github/mergeable.yml`)

## 2026-12-17

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/205)
- Update Tekton pipelines chart to 2.2.29-dev.1
- Disable `set -x` command tracing in the `git-clone` task by default (`verbose` param now defaults to `false`), so clone output (e.g. `git-clone-gitops-repository`) is as clean as other tasks
- When `verbose: "true"` is set explicitly, tracing is limited to the git commands (`set -x` ... `set +x`) instead of the whole script

## 2026-12-07

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/209)
- update `eol-prometheus-exporter` chart to use the `v1.2.1` image

## 2026-11-25

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/208)
- Add `buildkit_env_vars_secret` to the BuildKit pipeline

## 2026-11-16

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/207)
- Add `wordpress.podAnnotations` pass-through to the WordPress Argo CD application
- Update Tekton apps chart to 2.1.14

## 2026-11-11

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/206)
- Switch WordPress apache-exporter sidecar from archived `bitnamilegacy/apache-exporter` to upstream `quay.io/lusitaniae/apache-exporter:v1.1.1` pinned by digest
- Update Tekton apps chart to 2.1.13

## 2026-11-06

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/203)
- Update Tekton apps chart to 2.1.12

## 2026-10-14

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/202)
- Update Tekton pipelines chart to 2.2.26
- Add `NPM_REGISTRY_GITHUB_ORG` to configure the frontend GitHub Packages scope, defaulting to `saritasa-nest` for existing token-only builds
- Configure the GitHub Packages scope independently of `NPM_REGISTRY_GITHUB_TOKEN` authentication

## 2026-09-25

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/201)
- Add per-component `pipelineImagePullPolicy` override to `tekton-apps` chart

## 2026-07-31

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/197)
- Update EOL chart to 1.0.7
- Update EOL app to 1.2.0 with ARM64 and dynamic discovery

## 2026-07-22

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/196)
- Add Git LFS support to git-clone

## 2026-07-15

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/194)
- Update how the buildpack-django pipeline handles uv
- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/195)
- Update update-frontend-pipeline

## 2026-06-08

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/193)
- Fix `eol-exporter` PrometheusRule annotation templating (drop stray Helm escape that broke Prometheus label substitution)

## 2026-06-103

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/192)
- Update copy-requirements step for Django pipeline

## 2026-03-16

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/189)
- Add terminate-concurrent-runs task

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/188)
- Fix yamlfix step in tekton-pipelines

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/187)
- Add ingressClass for tekton dashboard and webhook

## 2026-02-04

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/186)
- Update `eol-exporter` chart to 1.0.4

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/185)
- Add support for public ECR repositories in BuildKit pipeline

## 2025-12-16

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/184)
- Add `secondaryIngress` to wordpress tekton-apps template

## 2025-12-15

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/183)
- Fix `terraform-pod` Helm syntax.

## 2025-12-02

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/182)
- Update `eol-exporter` chart

## 2025-11-10

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/181)
- Update terraform-pod to not use terraform token secret

## 2025-11-06

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/180)
- Extend image configuration options for WordPress apps

## 2025-10-23

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/179)
- Update `post-deploy` task to be optional via `postDeployTaskSteps` in values.yaml
- Remove `argo-events` task (not used anymore)

## 2025-10-16

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/178)
- Update slack-notification `get-failed-info` step

## 2025-10-14

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/177)
- Add NPM_REGISTRY_GITHUB_TOKEN to frontend vars

## 2025-10-06

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/176)
- Specify allowInsecureImages for WordPress application to allow bitnamilegacy images

## 2025-10-01

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/175)
- Update metrics server image in Wordpress chart to use bitnamilegacy
- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/174)
- Bump chart versions
- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/172)
- Adding labels settings for tekton argocd apps

## 2025-09-26

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/171)
- Add `buildkit`

## 2025-09-17

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/169)
- Migrate bitnami kubectl to bitnamilegacy

## 2025-09-15

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/170)
- Release new `saritasa-tekton-apps` chart version `2.1.2`

## 2025-09-05

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/168)
- Update default repository for wordpress to `bitnamilegacy/wordpress`
- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/167)
- Added secret to terraform-pod for delmar rds instance

## 2025-08-28

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/166)
- Update kustomize `update-image` step to use yq selecting the element of the array by name

## 2025-08-14

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/165)
- Update kustomize `update-image` step to use yq, instead of kustomize edit
- Update kustomize `yamlfix` step to look for `.yamlfix.values.toml` config

## 2025-08-06

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/164)
- Add `git-clone-sentry` task to dotnet pipelines (fixes error dotnet sentry release)

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/163)
- Add when condition `buildpack_env_vars=DISABLE_GIT_VERSION` for `git-fetch-tags` step in Dotnet pipeline

## 2025-08-04

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/162)
- Add external-secrets/allow label to argocd applications

## 2025-08-02

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/161)
- Add step `set-env-vars` to set environment variables for buildpack

## 2025-08-01

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/160)
- Remove shell code injection from slack-notification task in tekton-pipelines chart

## 2025-07-16

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/159)
- Use tag: latest for terraform image in `terraform-pod`

## 2025-07-10

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/158)
- Hotfix: change gcr to ghcr image repository in tekton-pipeline
- Fix: add prepare step to Sentry task to fix permission errors
- Move git clone gitops output to: `/workspace/app/gitops`

## 2025-07-01

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/157)
- Release new `terraform-pod` version with `1.12.2` terraform

## 2025-06-26

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/156)
- Add persistent logs for tekton:
  - Remember to first create S3 bucket and IAM role in infra-aws repo
  - Remember to first add logging-operator addon to cluster

## 2025-06-24

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/155)
- Update tekton-pipelines:
  - Removed resources blocks as they are deprecated
  - Add new git-clone task from tekton catalog
  - update all pipelines to use new versions and tasks

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/154)
- Update tekton:
  - Pipelines:    "1.1.0"
  - Triggers:     "0.32.0"
  - Interceptors: "0.32.0"
  - Dashboard:    "0.58.0"
- Breaking change: must also update tekton-pipelines to latest

## 2025-05-26

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/153)
- Release new `terraform-pod` version with `1.12.1` terraform

## 2025-05-07

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/152)
- Add UV support in Django Tekton pipeline

## 2025-04-16

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/150)
- Add PrometheusRule and ServiceMonitor support to eol-exporter

## 2025-04-11

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/151)
- Release new `terraform-pod` version with `terraform:1.11.3` (based on `python:3.12.10-alpine3.21`)

## 2025-03-13

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/149)
- Release new `terraform-pod` version with `1.11.2` terraform

## 2025-03-10

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/148)
- Release new `terraform-pod` version with postgres variable name fix

## 2025-03-05

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/147)
- Release new `terraform-pod` version with `1.11.0` terraform

## 2024-01-27

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/146)
- Release `eol-prometheus-exporter` version `1.0.0`

## 2025-01-24

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/145)
- Release new `terraform-pod` version with `1.10.5` terraform

## 2025-01-17

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/144)
- Release new `saritasa-rbac` chart version `0.1.13`

## 2024-12-05

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/142)
- Release new `terraform-pod` version with `1.10.1` terraform

## 2024-11-19

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/141)
- Release `eol-prometheus-exporter` version `0.1.1`

## 2024-11-11

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/140)
- Add option to select `priorityClass` in Wordpress components for tekton-apps

## 2024-10-21

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/139)
- Add option to select `kustomize-build-with-helm` plugin in tekton-apps

## 2024-10-11

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/138)
- Breaking change(!): move EventListener definition from "tekton-apps" to "tekton" helm chart.
  You must update both these charts for correct work.
- Define triggers as standalone entity, not part as EventListener definition.
  EventListener finds matching triggers by label selector.

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/137)
- Tekton pipeline prepare template fix

## 2024-10-08

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/136)
- Release new `terraform-pod` version with 1.9.7 terraform

## 2024-09-23

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/135)
- Add EOL exporter helm chart

## 2024-09-13

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/134)
- Fix RBAC definitions for developers and client roles

## 2024-09-09

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/132)
- update path for `readinessProbe` and `customLivenessProbe` in the wordpress helm chart

## 2024-09-02

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/131)
- Changed strategy type in wordpress helm chart to `Recreate`

## 2024-08-28

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/129)
- Release new `terraform-pod` version with 1.9.5 terraform

## 2024-08-21

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/128)
- Update wordpress helm chart to the latest version `23.1.4`

## 2024-08-08

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/126)
- Release new `terraform-pod` version with 1.9.3 terraform

## 2024-07-23

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/125)
- Release new `rbac` version 0.1.11 - fix developer permissions to compatible with Kubernetes 1.30: allow 'get pods/exec'

## 2024-07-08

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/123)
- Release new `terraform-pod` version with 1.9.1 terraform

## 2024-06-21

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/122)
- Release new `terraform-pod` version with 1.8.5 terraform

## 2024-06-04

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/121)
- Add `pre-deploy` step for buildpacks and Kaniko CI/CD

## 2024-05-20

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/120)
- Release new `terraform-pod` version with 1.8.3 terraform

## 2024-04-15

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/119)
- Release new `terraform-pod` version with 1.8.0 terraform

## 2024-03-22

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/117)
- Updated poetry version in tekton-pipelines: `1.5.1` -> `1.8.2`

## 2024-03-21

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/116)
- Fix typo in `tekton-pipeline` helm chart for `kaniko` image

## 2024-03-01

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/115)
- adding `mergeable` configuration

## 2024-02-29

[dev]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/114)
- removing `mergeable` configuration

## 2024-02-28

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/113)
- Release new `terraform-pod` version with 1.7.4 terraform

## 2024-01-31

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/112)
- Fix typo in `tekton-apps` helm chart for `build-pipeline-role` Role generation

## 2024-01-25

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/109)
- Changed ArgoCD slack notifications logic to remove notifications from AppProjects CRD and put them in Applications CRDs

## 2024-01-24

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/111)
- Added compability with new jammy paketo buildpacks for tekton-pipelines

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/110)
- Release terraform-pod chart with 1.7.0 terraform version `0.0.22`


## 2023-12-26

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/100)
- Added push image to registry with additional tag `latest`

## 2023-12-22

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/104)
- Release terraform-pod chart with 1.6.6 terraform version `0.0.21`

## 2023-10-27

[prod]

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/99)
- Added GitHub mergeable bot for checking PR  version `0.2.0`

- [associated PR](https://github.com/saritasa-nest/saritasa-devops-helm-charts/pull/98)
- Changed tekton-apps version to 0.2.15
