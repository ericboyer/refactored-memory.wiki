## Overview
There are many, many ways to build and deploy our creations within OpenShift. In this example, we'll use a `Template` to define the resources required to get us up and running. This application is composed of 3 `Template`; one for shared resources, and one for each application, frontend, and backend. These templates

## Prerequisites

- DEV_PROJECT=refactored-memory-dev

## Deploy the application
1. Create 3 projects: dev, test, and prod

   `oc new-project refactored-memory{,-dev,-test}`

2. Create shared resources (i.e., configmap, rolebinding, etc.)

   ```
   oc process -f $REPO/src/resources/openshift/shared-template.yaml | oc -n $DEV_PROJECT create -f -
   ```

3. Create resources for the backend app

   ```
   oc process -f $REPO/src/resources/openshift/backend-template.yaml -p NAMESPACE=$DEV_PROJECT | oc -n $DEV_PROJECT create -f -
   ```

4. Create resources for the frontend app

   ```
   oc process -f $REPO/src/resources/openshift/frontend-template.yaml -p NAMESPACE=$DEV_PROJECT | oc -n $DEV_PROJECT create -f -
   ```

5. Verify pods

   `oc get pods -n $DEV_PROJECT`
