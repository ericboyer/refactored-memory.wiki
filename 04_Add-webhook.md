## Overview
Webhooks allow developers to trigger builds automatically on each commit (i.e., merge to dev, etc.). In OpenShift, 
this connects the source repository (e.g., GitHub, GitLab, etc.) to the `BuildConfig` object via webhook. So when we use terms like [Continuous Integration (CI)](https://enablement-docs.apps.ccsd4.na-1.rht-labs.com/ci-cd-cd.html#/2), this is one of the elements that help developers get feedback quickly. 

![Overview](https://spiritedengineering.net/wp-content/uploads/2019/10/arch-768x311.png)

## Prerequisites
- OpenShift project with `BuildConfig`

## Now let's add a webhook!
1. Describe the `BuildConfig` object that represents the application build that we want our webhook to trigger
    
   `oc describe bc <name>`

![bc describe](https://github.com/ericboyer/refactored-memory/blob/master/images/bc-describe.png)

2. Add a trigger for GitHub on this `BuildConfig`:
  
   `oc set triggers bc/<name> --from-github`

3. Describe the `BuildConfig` again, only this time you should see a GitHub URL (remember this value):
  
   `oc describe bc <name>`

![bc describe hook](https://github.com/ericboyer/refactored-memory/blob/master/images/bc-describe-hook.png)

4. Open GitHub repo in browser and go to the repos Settings > Webhooks and click `Add webhook`.

![screenshot add hook](https://github.com/ericboyer/refactored-memory/blob/master/images/add-webhook.png)

5. Grab `Secret` from `BuildConfig`:

   `oc get bc <name> -o json -n <project> | jq .spec.triggers`

![add hook secret](https://github.com/ericboyer/refactored-memory/blob/master/images/webhook-secret.png)
    
6. Enter `Payload URL` and `Secret`

7. Click `Add webhook`

8. Verify green check next to the webhook indicating a successful HTTP connection.

![success](https://github.com/ericboyer/refactored-memory/blob/master/images/webhook-success.png)
    
    
*oc set triggers bc/python-builder --from-webhook -n ebo-python-builder* this may not be necessary