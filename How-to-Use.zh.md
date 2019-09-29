* ### RFC服务端与客户端自动配置
  * #### 在`application.yml`中配置RFC服务端属性
```yml
jco:
  servers:
    test-server1:
      # 服务端地址
      ashost: 192.168.0.50
      # 系统编号
      sysnr: 00
      # 系统环境
      client: 120
      # 用户名
      user: ZCALLRFC
      # 密码
      password: 123456789
      # 最大连接数
      pool-capacity: 20
      # 最大连接线程数
      peak-limit: 10
      # 语言
      language: ZH

      # 网关地址
      gateway-host: 192.168.0.50
      # 网关监听服务
      gatewayService: sapgw00
      # 连接标识，必须和SM59程序汇中的programId设置一样
      programId: JAVA_JCO_SRM

      # 
      # connectionCount: 20
```
  * #### 在`application.yml`中配置RFC客户端属性
```yml
jco:
  clients:
    test-client1:
      # 服务端地址
      ashost: 192.168.0.50
      # 系统编号
      sysnr: 00
      # 系统环境
      client: 120
      # 用户名
      user: ZCALLRFC
      # 密码
      password: 123456789
      # 最大连接数
      pool-capacity: 20
      # 最大连接线程数
      peak-limit: 10
      # 语言
      language: ZH
```

