## Overview
There are many, many ways to build and deploy our creations within OpenShift. In this example, we'll use a `Template` to define the objects required to get us up and running. Since our application in this example includes both frontend and backend, we'll have a template that defines each application and an additional template that will define shared objects between the two apps. Here's a quick rundown of the objects described within our templates:

- `ImageStream` - Stores a mapping of tags to images, metadata overrides that are applied when images are tagged in a stream, and an optional reference to a container image repository on a registry.
- `BuildConfig` - Defines a build process for new container images.
- `Service` - A named abstraction of software service consisting of the local port that the proxy listens on, and the selector that determines which pods will answer requests sent through the proxy.
- `DeploymentConfig` - Defines the template for a pod and manages deploying new images or configuration changes. A single deployment configuration is usually analogous to a single micro-service. 
- `Route` - Allows developers to expose services through an HTTP(S) aware load balancing and proxy layer via a public DNS entry.
- `ConfigMap` - Holds configuration data for pods to consume.
- `RoleBinding` - An RBAC construct that users to roles.

> Further documentation on each object can be obtained by running `oc explain <object>`; dot notion can be used to access fields (ex: `oc explain DeploymentConfig.spec.template`)

## Prerequisites
- Access to OpenShift and `oc` command-line interface tool
- Export shell environment variable DEV_PROJECT=refactored-memory-dev

## Deploy frontend and backend applications

1. Create 3 projects: dev, test, and prod

   ```
   oc new-project refactored-memory-dev
   oc new-project refactored-memory-test
   oc new-project refactored-memory-prod
   ```

2. Create shared resources (i.e., configmap, rolebinding, etc.)

   ```
   oc process -f https://raw.githubusercontent.com/ericboyer/refactored-memory/master/src/resources/openshift/shared-template.yaml \
      | oc -n $DEV_PROJECT create -f -
   ```

3. Create resources for the backend app

   ```
   oc process -f https://raw.githubusercontent.com/ericboyer/refactored-memory/master/src/resources/openshift/backend-template.yaml \
      -p NAMESPACE=$DEV_PROJECT \
     | oc -n $DEV_PROJECT create -f -
   ```

4. Create resources for the frontend app

   ```
   oc process -f https://raw.githubusercontent.com/ericboyer/refactored-memory/master/src/resources/openshift/frontend-template.yaml \
      -p NAMESPACE=$DEV_PROJECT \
      | oc -n $DEV_PROJECT create -f -
   ```

5. Wait for **refactored-memory-backend-n-build** and **refactored-memory-frontend-n-build** pods to transition to `Completed`

   ```
   oc get pods --watch -n $DEV_PROJECT
   ```

6. Rollout latest deployment configuration(s)

   ```
   oc rollout latest refactored-memory-backend -n $DEV_PROJECT
   oc rollout latest refactored-memory-frontend -n $DEV_PROJECT
   ```

7. Verify pod status is "Running"

   ```
   oc get pods -n $DEV_PROJECT --watch
   ```
