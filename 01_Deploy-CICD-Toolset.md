## Overview
We have a lot of options here in regards to deploying our toolset on OpenShift. Hopefully, you've walked thru the [Manual Menace](https://github.com/rht-ccsd/enablement-docs/tree/master/exercises/1-the-manual-menace). This approach uses a slightly outdated method of deployment using the OpenShift Applier to automate tool deployment. In this exercise, we'll use `helm` to bootstrap our `CI/CD` toolset using charts from [redhat-cop](https://github.com/redhat-cop/helm-charts). 

> Add **big picture**

## Prerequisites
- `helm` command-line interface tool (3.3.0)

## Install CI/CD tools (i.e., Jenkins, Nexus, Sonarqube, etc)
1. Add the Red Hat Community of Practice helm repository:

   ```
   helm repo add redhat-cop https://redhat-cop.github.io/helm-charts
   ```

2. Install Jenkins, and update git password (if applicable) in jenkins/values.yaml:

   ```
   helm template -f jenkins/values.yaml jenkins | oc apply -f - -n ${cicd-project} 
   ```

3. Install SonarQube:

   ```
   helm install sonarqube redhat-cop/sonarqube -n ${cicd-project}
   ```
  
4. Install Nexus:

   ```
   helm install nexus redhat-cop/sonatype-nexus -n ${cicd-project}
   ```

5. Configure Nexus:
- Update admin password (optional)
- Add pypi repository
- Add docker registry (optional)