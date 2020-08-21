## Prerequisites
- GitHub repo with source
- OpenShift project with `BuildConfig`
- `oc` command line interface tool

## Overview
Webhooks allow developers to trigger builds automatically on each commit (i.e., merge to dev, etc.). In OpenShift, 
this connects the source repository (e.g., GitHub, GitLab, etc.) to the `BuildConfig` object via webhook. So when we 
refer to terms like Continuous Integration (CI), this is one of the foundational steps that enable checks throughout development. **clean up and add
info here**

> ADD high-level graphic

## Now let's add a webhook!
1. Describe the `BuildConfig` object that represents the application build that we want our webhook to trigger
    `oc describe bc <name>`
    > ADD screen shot of terminal output

2. Add a trigger for GitHub on this `BuildConfig`:
  
    `oc set triggers bc/<name> --from-github`

3. Describe the `BuildConfig` again, only this time you should see a GitHub URL (remember this value):
  
    `oc describe bc <name>`

4. Open GitHub repo in browser and go to the repos Settings > Webhooks and click `Add webhook`.
    > ADD screenshot

5. Grab `Secret` from `BuildConfig`:

    `oc get bc <name> -o json -n <project> | jq .spec.triggers`
    
6. Enter `Payload URL` and `Secret`

7. Click `Add webhook`

8. Verify green check next to the webhook indicating successful connection.
    
    
*oc set triggers bc/python-builder --from-webhook -n ebo-python-builder* this may not be necessary