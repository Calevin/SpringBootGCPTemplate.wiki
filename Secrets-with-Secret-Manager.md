### 1. Enable the API
[Link to console.cloud](https://console.cloud.google.com/marketplace/product/google/secretmanager.googleapis.com?project=spring-boot-gcp-template)

command
```
gcloud services enable secretmanager.googleapis.com
```

### 2. List Secrets
And test permission
```
gcloud secrets list
```

### 3. Create a secret
```
echo HOlA MUNDO SECRET | gcloud secrets create greeting --data-file=- --replication-policy=automatic
```
This command uses STDIN to provide the value to the command line. However, you can also simply put the secret value in a file, an specify the filename for the --data-file argument.

### 4. Add the Spring Cloud GCP starter dependency
```XML
    <dependency>
      <groupId>com.google.cloud</groupId>
      <artifactId>spring-cloud-gcp-starter-secretmanager</artifactId>
    </dependency>
```
### 5. Uses
Using a property value, with the prefix of ```sm://```, for example
```java
  @Value("${sm://greeting}")
  String greeting;
```

Using property in ```application.properties```
```
greeting_prop=${sm://greeting}
```
and
```java
  @Value("${greeting_property}")
  String greeting;
```

### 6. Using different Spring Boot application profiles
 Create a another secret, example greeting-prod
```
echo HOlA MUNDO SECRET | gcloud secrets create greeting-prod --data-file=- --replication-policy=automatic
```
Create an application-prod.properties file (src/main/resources/application-prod.properties)
```
greeting=${sm://greeting-prod}
```
Run with prod profile
```
mvnw -DskipTests spring-boot:run -Dspring-boot.run.profiles=prod
```

### Link

https://codelabs.developers.google.com/codelabs/cloud-spring-cloud-gcp-secret-manager