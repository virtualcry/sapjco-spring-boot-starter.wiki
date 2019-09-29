* ### RFC server & client auto configure
  * #### Config RFC servers properties in `application.yml`
```yml
jco:
  servers:
    test-server1:
      # server address
      ashost: 192.168.0.50
      # system number
      sysnr: 00
      # system environment
      client: 120
      # user
      user: ZCALLRFC
      # password
      password: 123456789
      # max connections
      pool-capacity: 20
      # max connection threads
      peak-limit: 10
      # language
      language: ZH

      # gateway host
      gateway-host: 192.168.0.50
      # gateway service
      gatewayService: sapgw00
      # must same with SM59's programId
      programId: JAVA_JCO_SRM

      # 
      # connectionCount: 20
```
  * #### Config RFC clients properties in `application.yml`
```yml
jco:
  clients:
    test-client1:
      # server address
      ashost: 192.168.0.50
      # system number
      sysnr: 00
      # system environment
      client: 120
      # user
      user: ZCALLRFC
      # password
      password: 123456789
      # max connections
      pool-capacity: 20
      # max connection threads
      peak-limit: 10
      # language
      language: ZH
```

