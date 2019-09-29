### Add dependency
````java
<!-- https://mvnrepository.com/artifact/com.github.virtualcry/sapjco-spring-boot-starter -->
<dependency>
    <groupId>com.github.virtualcry</groupId>
    <artifactId>sapjco-spring-boot-starter</artifactId>
    <version>3.1.3</version>
</dependency>
````

### Get RFC connection factory
```java
/**
 *  get connectionFactory. Also you can get it from `JCoConnectionFactoryProvider.class`.
 *  e.g. `JCoConnectionFactoryProvider.getSingleton().getIfAvailable()`
 */
@Resource
private JCoConnectionFactory connectionFactory; 
```

### Get RFC server
  * #### Use alias name in `application.yml` to get it
```java
// server
JCoServer server = connectionFactory.getServer("test-server1");
```
  * #### Use `gatewayHost`, `gatewayService`, `programID` to get it
```java
// unique key.
String uniqueKey = KeyGenerator.generateServerKey(gatewayHost, gatewayService, programID);
// server name
String serverName = connectionFactory.getServerName(uniqueKey);
// server
JCoServer server = connectionFactory.getServer(serverName);
```

### Get RFC client
  * #### Use alias name in `application.yml` to get it
```java
// client
JCoClient client = connectionFactory.getClient("test-client1");
```
