Welcome. 

Here are some short how-tos that you can use as a starting point when building out your (Jenkins) pipeline(s) in OpenShift. These brief demos are meant to be followed in order. You are encouraged to follow along on your own cluster or locally with [CodeReady Containers](https://developers.redhat.com/products/codeready-containers/overview).

> Insert **big picture**

## Prerequisites
- OpenShift CLI `oc` (4.4.x) (insert link to installation instructions here)
- OpenShift 4.4+
```
Client Version: openshift-clients-4.4.0-202006211643.p0
Server Version: 4.4.10
Kubernetes Version: v1.17.1+9d33dd3
```
- Clone [refactored-memory](https://github.com/ericboyer/refactored-memory.git)

## I want to...
1. [Deploy](https://github.com/ericboyer/refactored-memory/wiki/01_Deploy-CICD-Toolset) `CI/CD` tools
2. [Deploy](https://github.com/ericboyer/refactored-memory/wiki/02_Deploy-Applications) `refactored-memory` applications
3. [Build](https://github.com/ericboyer/refactored-memory/wiki/03_Build-Pipeline) basic `refactored-memory` pipeline
4. [Trigger](https://github.com/ericboyer/refactored-memory/wiki/04_Add-webhook) pipeline builds, automatically
5. [Add](https://github.com/ericboyer/refactored-memory/wiki/05_Deploy-CICD-Toolset) stages to `refactored-memory` pipeline