### 添加依赖
````java
<!-- https://mvnrepository.com/artifact/com.github.virtualcry/sapjco-spring-boot-starter -->
<dependency>
    <groupId>com.github.virtualcry</groupId>
    <artifactId>sapjco-spring-boot-starter</artifactId>
    <version>3.1.3</version>
</dependency>
````

### 获取RFC连接工厂
```java
/**
 *  get connectionFactory. Also you can get it from `JCoConnectionFactoryProvider.class`.
 *  e.g. `JCoConnectionFactoryProvider.getSingleton().getIfAvailable()`
 */
@Resource
private JCoConnectionFactory connectionFactory; 
```

### 获取RFC服务端实例
  * #### 根据`application.yml`中配置的服务端的别名获取
```java
// server
JCoServer server = connectionFactory.getServer("test-server1");
```
  * #### 根据服务端连接参数`网关地址`, `网关监听服务`, `连接标识`获取
```java
// unique key.
String uniqueKey = KeyGenerator.generateServerKey(gatewayHost, gatewayService, programID);
// server name
String serverName = connectionFactory.getServerName(uniqueKey);
// server
JCoServer server = connectionFactory.getServer(serverName);
```

### 获取RFC客户端实例
  * #### 根据`application.yml`中配置的客户端的别名获取
```java
// client
JCoClient client = connectionFactory.getClient("test-client1");
```
