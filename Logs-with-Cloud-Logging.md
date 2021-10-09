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

# 4. Settings logback
```XML
<configuration>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <appender name="CLOUD_ERROR" class="com.google.cloud.logging.logback.LoggingAppender">
        <!-- Optional : filter logs at or above a level -->
        <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
            <level>INFO</level>
        </filter>
        <log>app.log</log> <!-- Optional : default java.log -->
        <resourceType>gae_app</resourceType> <!-- Optional : default: auto-detected, fallback: global -->
        <!--<enhancer>com.example.logging.logback.enhancers.ExampleEnhancer</enhancer> Optional -->
        <!-- <flushLevel>ERROR</flushLevel> Optional : default ERROR -->
    </appender>

    <root level="info">
        <appender-ref ref="STDOUT" />
        <appender-ref ref="CLOUD_ERROR" />
    </root>
</configuration>
```

# 5. Query logs example
 Filter request GET
```
resource.type="gae_app"
protoPayload.method: GET
```
 Filter severity ERROR
```
resource.type="gae_app"
severity=ERROR
```
