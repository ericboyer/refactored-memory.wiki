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
   oc start-build refactored-memory -n $CICD_NAMESPACE
   ```


## Add Static Analysis - PyLint and SonarQube


## Add Integration Testing

