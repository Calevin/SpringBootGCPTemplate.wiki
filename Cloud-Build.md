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

### Links

https://cloud.google.com/build/docs/building/build-java
