## Overview
A CI/CD pipeline helps automate the software delivery process. In this example, we'll create a CI/CD pipeline that produces 2 applications - `refactored-memory-frontend` and `refactored-memory-backend`. Both applications are Python-based and packaged as a [wheel](https://pythonwheels.com). The `refactored-memory` wheel will be installed in a Python 3.8 variant of a Red Hat UBI (Universal Base Image) and deployed to OpenShift under the `refactored-memory-dev` project. 

The initial cut of this pipeline includes the following tasks:
- Build Python source and binary distribution (i.e., wheel)
- Run unit tests
- Archive distribution in PyPI (hosted in our Nexus deployed as part of our CI/CD tooling)
- Tag source repository
- Build a container for each application
- Deploy each application in OpenShift

## Prerequisites

## Build an initial pipeline

1. Create `BuildConfig` with strategy=pipeline

   ```
   oc create -n $CICD_PROJECT -f <(
   echo "---
      apiVersion: build.openshift.io/v1
      kind: BuildConfig
      metadata:
        name: refactored-memory
        labels:
          build: refactored-memory
      spec:
        source:
          git:
            ref: master
            uri: https://github.com/ericboyer/refactored-memory.git
          type: Git
        strategy:
          jenkinsPipelineStrategy:
            jenkinsfile: |-

          type: JenkinsPipeline
   ")
   ```

