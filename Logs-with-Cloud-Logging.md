# 1. Enable API
[Enable the Cloud Logging API](https://console.cloud.google.com/flows/enableapi?apiid=logging.googleapis.com)

(Select a project where your application will be registered)

# 2. Installing the dependency

Using the Logback appender and Cloud Logging with the SLF4J logging facade. (default spring boot)
```xml
<dependency>
  <groupId>com.google.cloud</groupId>
  <artifactId>google-cloud-logging-logback</artifactId>
  <version>0.122.1-alpha</version>
</dependency>
```

# 3. Use @Slf4j (Lombok)
Causes lombok to generate a logger field.
```java
@Slf4j
public class ClaseExample {
	public void methodExample() {
		log.trace(" TRACE Message");
		log.debug(" DEBUG Message");
		log.info(" INFO Message");
		log.warn(" WARN Message");
		log.error(" ERROR Message");
	}
```
