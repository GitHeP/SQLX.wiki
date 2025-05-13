
# Quick Start

This quick start guide will walk you through how to quickly integrate and use `sqlx-spring-boot-starter` to implement multi-data-source management and intelligent SQL routing.

---

## 1. Environment Preparation

Before getting started, ensure your development environment meets the following requirements:
- **Java Version**: Java 8 or higher.
- **Spring Boot Version**: Spring Boot 2.x.
- **Dependency Management Tool**: Maven or Gradle.

---

## 2. Add Dependency

Add `sqlx-spring-boot-starter` to your Maven project by including the following dependency in your `pom.xml` file:

```xml
<dependency>
    <groupId>com.github.sqlx</groupId>
    <artifactId>sqlx-spring-boot-starter</artifactId>
    <version>${version}</version>
</dependency>
```


If you're using Gradle, add this to your `build.gradle` file:

```gradle
implementation 'com.github.sqlx:sqlx-spring-boot-starter:${version}'
```


---

## 3. Add SQLX Configuration

Add the following SQLX configuration in your `application.yml` or `application.properties` file:

```yaml
sqlx:
  enabled: true # Whether to enable SQLX
  sql-parsing:
    sql-parsing-fail-behavior: warning # Behavior when SQL parsing fails: WARNING (warn), FAILING (throw error), IGNORE (ignore)
  metrics:
    enabled: true # Enable monitoring
    username: admin # Monitoring username
    password: adminpw # Monitoring password
    collect-scope: SLOW # Data collection scope: SLOW (only slow SQL and transactions), ALL (all data)
    enable-routing-metrics: true
    enable-sql-metrics: true
    enable-transaction-metrics: true
    slow-sql-millis: 300 # Threshold for slow SQL (in milliseconds)
    slow-transaction-millis: 3000 # Threshold for slow transactions (in milliseconds)
    # collect-mode: ASYNC # Collection mode: SYNC (synchronous), ASYNC (asynchronous)
    # collect-core-pool-size: 10
    # collect-max-pool-size: 30
    # collect-keep-alive-millis: 10000
    # collect-queue-capacity: 3000
    file-directory: /usr/local/sqlx-metrics # Directory to store collected data
    data-retention-duration: 2h # Data retention duration (supports s, m, h, d, w, M, y)
  data-sources: # Data source configurations
    - name: write_0 # Unique data source name
      weight: 99 # Weight used for load balancing
      defaulted: true
      data-source-class: com.zaxxer.hikari.HikariDataSource
      init-method: init # Initialization method
      destroy-method: close # Destruction method
      init-sql-script: classpath:init.sql # SQL script for initialization
      props: # Data source properties, must match field names of the data source implementation
        driverClassName: org.h2.Driver
        jdbcUrl: jdbc:h2:mem:~/test1;FILE_LOCK=SOCKET;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=TRUE;AUTO_RECONNECT=TRUE;IGNORECASE=TRUE;
        username: sa
        password: pwd
        minIdle: 5
        maxPoolSize: 30
        connectionTimeout: 30000
        isAutoCommit: false
        isReadOnly: false
    - name: read_0
      weight: 6
      data-source-class: com.zaxxer.hikari.HikariDataSource
      init-method: init
      destroy-method: close
      init-sql-script: classpath:init.sql
      props:
        driverClassName: org.h2.Driver
        jdbcUrl: jdbc:h2:mem:~/test2;FILE_LOCK=SOCKET;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=TRUE;AUTO_RECONNECT=TRUE;IGNORECASE=TRUE;
        username: sa
        password: pwd
        minIdle: 10
        maxPoolSize: 30
        connectionTimeout: 40000
        isAutoCommit: false
        isReadOnly: true
    - name: read_1
      weight: 10
      data-source-class: com.zaxxer.hikari.HikariDataSource
      init-method: init
      destroy-method: close
      init-sql-script: classpath:init.sql
      props:
        driverClassName: org.h2.Driver
        jdbcUrl: jdbc:h2:mem:~/test3;FILE_LOCK=SOCKET;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=TRUE;AUTO_RECONNECT=TRUE;IGNORECASE=TRUE;
        username: sa
        password: pwd
        minIdle: 15
        maxPoolSize: 30
        connectionTimeout: 60000
        isAutoCommit: false
        isReadOnly: true
  clusters: # Cluster configurations
    - name: cluster_0 # Unique cluster name
      defaulted: true # Whether it's the default cluster when multiple clusters exist
      writable-nodes:
        - write_0
      readable-nodes:
        - read_0
        - read_1
        - write_0
    - name: cluster_1
      writable-nodes:
        - write_0
      readable-nodes:
        - read_1
  pointcuts: # SQL routing pointcut configurations
    - expression: "execution(* com.foo.ServiceA.fun1())" # AOP expression, supports Spring AOP syntax
      cluster: cluster_0 # Target cluster name
      nodes: # Target node names
        - write_0
        - read_0
      propagation: true # Whether to accept transaction propagation from upper methods
    - expression: "execution(* com.foo.ServiceA.fun2())"
      cluster: cluster_0
      nodes:
        - write_0
        - read_0
        - read_1
      propagation: true
```


---

## 4. Start the Project

Once all configurations are correct, start your Spring Boot application using one of the commands below:

For Maven:
```bash
mvn spring-boot:run
```


For Gradle:
```bash
./gradlew bootRun
```


---

## 5. Access the Embedded Monitoring Page

After starting the application, visit the SQLX monitoring page at:

```
http://{ip}:{port}/sqlx/index.html
```

![Monitoring Page](https://github.com/user-attachments/assets/ffc5a4c0-a6f1-40e3-ade7-5d6a7b3f45b9)

