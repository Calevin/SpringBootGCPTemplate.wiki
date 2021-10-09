# 1. Enable the API
[Link to console.cloud](https://console.cloud.google.com/marketplace/product/google/secretmanager.googleapis.com?project=spring-boot-gcp-template)

command
```
gcloud services enable secretmanager.googleapis.com
```

# 2. List Secrets
And test permission
```
gcloud secrets list
```

# 3. Create a secret
```
echo HOlA MUNDO SECRET | gcloud secrets create greeting --data-file=- --replication-policy=automatic
```