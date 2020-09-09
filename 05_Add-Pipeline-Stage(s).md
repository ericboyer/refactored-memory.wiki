Now that we have a basic functioning pipeline in place, we need to fill in the empty stages. We'll complete the following stages:

- tag 
- static analysis 
- integration testing
- promotion 

## Add Tagging
Git tagging will be used to track the unique commit ID to a delivered application. Only our dev and master branches will be decorated with tags as these are the only branches that will be used to build releases. 

1. Just after the `Archive` stage, add the following to your pipeline file:

   ```
   stage('Tag') {
       environment {
           repo="ericboyer/refactored-memory"
           token="fd8266e4e6a7b5134d82b2eceaf1ff4009e4435a"
       }
       when {
           branch 'dev'
       }
       steps {
           sh "git config --global hub.protocol https && \
             git remote set-url origin https://${token}:x-oauth-basic@github.com/${repo}.git && \
             git tag v${devTag} && \
             git remote -v && \
             git push origin --tags"
       }
   }
   ```

2. Invoke build and verify tag in GitHub.

   ```
   oc start-build refactored-memory -n $CICD_PROJECT
   ```


## Add Static Analysis 
PyLint and SonarQube will be used for static code analysis. 

1. Install SonarQube plugin: `Manage Jenkins` > `Manage Plugins` > `Available` tab and select checkbox for `SonarQube Scanner for Jenkins`

2. Click `Install without restart` button below to quickly install the plugin.

3. Configure SonarQube server: `Manage Jenkins` > `Configure System` > `SonarQube installations`
> `SERVER_URL=$(oc get route sonarqube -n $CICD_PROJECT | grep sonarqube | awk '{print $2}')`
- Name: sonarqube
- Server URL: $SERVER_URL
- Server authentication token: get this value from SonarQube

![sonarqube-server](https://github.com/ericboyer/refactored-memory/blob/master/images/sonarqube-server.png)

4. Add pipeline snippet to Jenkinsfile
    ```
    stage('Static Analysis (sonarqube)') {
        environment {
            scannerHome = tool name: 'sonarqube-scanner', type: 'hudson.plugins.sonar.SonarRunnerInstallation'
            pylintReportPath = "pylint-report"
            projectSettings="."
            sources="src/refactored_memory"
            tests="tests"
            sourceEncoding="UTF-8"
            token="b9e37fece5e12ade8326f2d455749090732f0a48"
        }
    
        steps {
            container('python') {
                script {
                    try {
                        sh "pylint ${WORKSPACE}/src/refactored_memory \
                                    -r n \
                                    --msg-template=\"{path}:{line} [{msg_id}({symbol}), {obj}] {msg}\" \
                                    2>&1 ${pylintReportPath}"
                    } catch (err) {
                        echo err.getMessage()
                        echo "Error detected but continuing on "
                    }
                }
            }
            container('jnlp') { // switch to container with a JVM
                withSonarQubeEnv('sonarqube') {
                    sh "${scannerHome}/bin/sonar-scanner \
                                -Dsonar.projectName=${appName} \
                                -Dsonar.projectKey=${devProject} \
                                -Dsonar.host.url=${env.SONAR_HOST_URL} \
                                -Dsonar.login=${token} \
                                -Dsonar.settings=${projectSettings} \
                                -Dsonar.sources=${sources} \
                                -Dsonar.tests=${tests} \
                                -Dsonar.sourceEncoding=${sourceEncoding} \
                                -Dsonar.python.pylint.reportPath=${pylintReportPath}"
                }
            }
        }
    }
    ```

5. Commit changes and trigger build.
> Tip: Enable multi-branch pipelines and work from a separate branch or whatever you prefer. 

## Add Integration Testing

