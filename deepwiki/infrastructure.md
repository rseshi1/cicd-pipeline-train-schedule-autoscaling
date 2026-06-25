# Infrastructure

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

**Repository:** [`rseshi1/cicd-pipeline-train-schedule-autoscaling`](https://github.com/rseshi1/cicd-pipeline-train-schedule-autoscaling)  
**Default branch:** `master`  
**Generated:** 2026-06-25 01:19 UTC

## Infrastructure-as-Code

_No Terraform detected._

## Kubernetes

- `train-schedule-kube.yml`

## Containers

- `Dockerfile`

## Configuration files

- `.gitignore`
- `Jenkinsfile`
- `gradle/wrapper/gradle-wrapper.properties`

## Topology

```mermaid
graph TD
    Dev["Developer"] --> Repo["Git repository"]
    Repo --> Img["Container image"]
    Img --> K8s["Kubernetes cluster"]
```
