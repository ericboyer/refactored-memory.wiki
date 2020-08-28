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
pipeline {
    environment {
        frontendImageName = "refactored-memory-frontend"
        backendImageName = "refactored-memory-backend"
        devProject = "refactored-memory-dev"
        prodProject = "refactored-memory-prod"
        // TODO Fix devTag to start with the most recent successful build
        devTag = "0.0-0"
        prodTag = ""
        destApp = "${imageName}-green"
        activeApp = ""
    }
    agent {
        kubernetes {
            cloud "openshift"
            label "build-pod"
            serviceAccount "jenkins"
            yamlFile "src/resources/openshift/build-pod.yaml"
        }
    }
    stages {
        stage('Configure Prereqs') {
            steps {
                container('python') {
                    script {
                        def version = sh(returnStdout: true, script: "python3 setup.py --version | cut -f1,2 -d.")
                        // Set the tag for the development image: version + build number
                        def withExtraChars = "${version}-" + currentBuild.number
                        devTag = withExtraChars.replaceAll("[\r\n|\n\r|\n|\r]", "")

                        // Set the tag for the production image: version
                        prodTag = "${version}"

                        echo "devTag: ${devTag}"
                        echo "prodTag: ${prodTag}"
                    }

                    sh 'python3 --version'
                    sh 'python3 -m pip install --user --upgrade setuptools wheel twine'
                    sh 'python3 -m pip install --user --upgrade -r requirements.txt'
                }
            }
        }
        stage('Package') {
            steps {
                container('python') {
                    sh 'python3 setup.py sdist bdist_wheel'
                }
            }
        }
        stage('Unit Test') {
            steps {
                sh 'echo Placeholder for unit tests'
            }
        }
        stage('Archive') {
            steps {
                container('python') {
                    sh 'python3 -m twine upload --config-file /etc/config/.pypirc -r pypi-internal dist/*'
                }
            }
        }
        stage('Tag') {
            steps {
                sh 'echo Placeholder for git tagging'
            }
        }
        stage('Build App Container(s)') {
            parallel {
                stage("Build backend") {
                    steps {
                        container('python') {
                            timestamps {
                                // build backend container and tag with current version
                                sh "oc -n ${devProject} start-build bc/${backendImageName} --wait"
                                sh "oc -n ${devProject} tag ${devProject}/${backendImageName}:latest ${devProject}/${backendImageName}:${devTag}"
                            }
                        }
                    }
                }
                stage("Build frontend") {
                    steps {
                        container('python') {
                            timestamps {
                                // build frontend container and tag with current version
                                sh "oc -n ${devProject} start-build bc/${frontendImageName} --wait"
                                sh "oc -n ${devProject} tag ${devProject}/${frontendImageName}:latest ${devProject}/${frontendImageName}:${devTag}"
                            }
                        }
                    }
                }
            }
        }
        stage('Deploy App(s) to Dev') {
            steps {
                container('python') {
                    // deploy backend
                    sh "oc -n ${devProject} set image dc/${backendImageName} ${backendImageName}=${devProject}/${backendImageName}:${devTag} --source=imagestreamtag"
                    sh "oc -n ${devProject} set env dc/${backendImageName} VERSION=\"${devTag} (${backendImageName}-dev)\""
                    rollout(devProject, backendImageName)

                    // deploy frontend
                    sh "oc -n ${devProject} set image dc/${frontendImageName} ${frontendImageName}=${devProject}/${frontendImageName}:${devTag} --source=imagestreamtag"
                    sh "oc -n ${devProject} set env dc/${frontendImageName} VERSION=\"${devTag} (${frontendImageName}-dev)\""
                    rollout(devProject, frontendImageName)
                }
            }
        }
        stage('Integration Test') {
            steps {
                container('python') {
                    sh 'echo Placeholder for integration testing with robotframework'
                }
            }
        }
    }
}

void rollout(String project, String name) {
    script {
        // Use the OpenShift Plugin to rollout and wait for at least 1 pod in "Running" state
        openshift.withCluster() {
            openshift.withProject(project) {
                def rm = openshift.selector("dc", "${name}").rollout()
                timeout(5) {
                    openshift.selector("dc", "${name}").related('pods').untilEach(1) {
                        return (it.object().status.phase == "Running")
                    }
                }
            }
        }
    }
}
          type: JenkinsPipeline
   ")
   ```

