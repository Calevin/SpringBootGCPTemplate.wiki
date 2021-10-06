### 1. Enable the Cloud Build API

[ENABLE](https://console.cloud.google.com/flows/enableapi?apiid=cloudbuild.googleapis.com)

Select a project where your application will be registered

### 2. Create Trigger
* Name (Required): Enter a name. Example: push-main
* Description (Optional): Enter a brief description of how the trigger will work. Example: Push to main
* Event: select Push to a branch
* Source: (drop-down list) select repository (Note: If this repository does not appear, click the Connect New Repository button-> Select source -> Authenticate -> Select repository -> Connect).
* Branch: Enter ^main$
* Configuration select Cloud Build configuration file (YAML or JSON)
* Cloud Build configuration file location: Enter cloudbuild.yaml (Note: Do not add an extra /)

Click create...

### 3. Config file for Cloud Build
(Repository must contain either a Dockerfile or a cloudbuild.yaml)

/cloudbuild.yaml
```yaml
steps:
  - name: maven:3-jdk-11
    entrypoint: mvn
    args: ["test"]
  - name: maven:3-jdk-11
    entrypoint: mvn
    args: ["package", "-Dmaven.test.skip=true","appengine:deploy"]
```

### 4. Required IAM permissions
Grant the App Engine Admin role and Service Account User to the Cloud Build service account:

1. [Open the Cloud Build Settings page](https://console.cloud.google.com/cloud-build/settings)
2. Set the status of the App Engine Admin role and the Service Account User role to Enabled.

NOTE: appengine.googleapis.com API enable required

[SOURCE](https://cloud.google.com/source-repositories/docs/quickstart-triggering-builds-with-source-repositories#grant_gae_name_access_to_the_builder_name_service_account)

### troubleshoot
Error: 
```
Step #1: [INFO] GCLOUD: File upload done.
Step #1: [INFO] GCLOUD: ERROR: (gcloud.app.deploy) PERMISSION_DENIED: You do not have permission to act as 'spring-boot-gcp-template@appspot.gserviceaccount.com'
Step #1: [INFO] GCLOUD: - '@type': type.googleapis.com/google.rpc.ResourceInfo
Step #1: [INFO] GCLOUD:   description: You do not have permission to act as this service account.
Step #1: [INFO] GCLOUD:   resourceName: spring-boot-gcp-template@appspot.gserviceaccount.com
Step #1: [INFO] GCLOUD:   resourceType: serviceAccount
```

Solution: Add role *Service Account User* to Account xxx@cloudbuild.gserviceaccount.com


### Links

https://cloud.google.com/build/docs/building/build-java
