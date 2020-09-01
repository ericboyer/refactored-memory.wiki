## Overview
A CI/CD pipeline helps automate the software delivery process. In this example, we'll create a CI/CD pipeline that produces 2 applications - `refactored-memory-frontend` and `refactored-memory-backend`. Both applications are Python-based and packaged as a [wheel](https://pythonwheels.com). The `refactored-memory` wheel will be installed in a Python 3.8 variant of a Red Hat UBI (Universal Base Image) and deployed to OpenShift under the `refactored-memory-dev` project. 

![Big Picture](https://github.com/ericboyer/refactored-memory/blob/master/images/initial-pipeline.png)

The initial cut of this pipeline includes the following tasks:
- Build Python source and binary distribution (i.e., wheel)
- Run unit tests
- Archive distribution in PyPI (hosted in our Nexus deployed as part of our CI/CD tooling)
- Tag source repository
- Static source analysis [TODO]
- Build a container for each application
- Deploy each application in OpenShift
- Integration testing [TODO]

![Full Pipeline](https://github.com/ericboyer/refactored-memory/blob/master/images/pipeline_1.png)

## Prerequisites
- [CI/CD toolset](https://github.com/ericboyer/refactored-memory/wiki/01_Deploy-CICD-Toolset) is deployed
- [Application](https://github.com/ericboyer/refactored-memory/wiki/02_Deploy-Applications) is deployed
- `$CICD_PROJECT` environment variable is set to your CI/CD tools project

## Build an initial pipeline

1. Create `BuildConfig` with `pipeline` strategy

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
            jenkinsfilePath: src/resources/pipeline/Jenkinsfile
          type: JenkinsPipeline
   ")
   ```

2. Open Jenkins in a browser and login using your OpenShift credentials. Use the following command to get the URL to your Jenkins:

   ```
   oc get route -n $CICD_PROJECT | grep jenkins | awk '{print $2}'
   ```

3. Start the pipeline build

   ```
   oc start-build refactored-memory -n $CICD_PROJECT
   ```

4. Observe how OpenShift manages pipeline build workloads (i.e., build, `build-pod`, etc.)

   ```
   oc get pods -n $CICD_PROJECT --watch
   ```

5. Run a quick check on the app

   ```
   export FRONTEND_URL=$(oc get route -n $DEV_PROJECT | grep frontend | awk '{print $2}')
   curl "http://${FRONTEND_URL}/hello?name=World"
   curl "http://${FRONTEND_URL}/text?value=Hi"
   ```

6. Walk-through the steps involved in this pipeline and reference the big picture above.

7. Discussion of what comes next.
- Enable Jenkins multi-branch pipeline(s)
- Add webhook to trigger pipeline build on commit
- Add static scanning (sonarqube)
- Add integration testing (robotframework)
- Promote to `test` and eventually to `production`
- And more ...

## References
- Jenkins Pipeline [documentation](https://www.jenkins.io/doc/book/pipeline/)
- Jenkins' directive-generator https://${JENKINS_ROUTE}/directive-generator/