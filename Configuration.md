
# Configuration

`SQLX` supports a non-intrusive usage model — all features can be controlled through configuration. Below is the detailed configuration guide and examples.

---

## Basic Configuration

Configuration is done in `application.yml` or `application.properties`.

### Enable SQLX

```yaml
sqlx:
  enabled: true
```


SQLX can be explicitly enabled or disabled. If you have included the `sqlx-spring-boot-starter` JAR but haven't explicitly set `sqlx.enabled=true`, it will be enabled by default.  
To disable SQLX, use:

```yaml
sqlx:
  enabled: false
```


You can retain the original Spring data source configuration for quick switching between SQLX and standard JDBC. For example:

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:~/test1;FILE_LOCK=SOCKET;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=TRUE;AUTO_RECONNECT=TRUE;IGNORECASE=TRUE;
    driver-class-name: org.h2.Driver
    username: sa
    password: pwd

sqlx:
  enabled: false
```


---

### SQL Parser

```yaml
sqlx:
  sql-parsing:
    sql-parser-class: com.github.sqlx.sql.parser.SimpleSqlParser
```


SQLX supports custom SQL parsers. You can specify the parser class via `sqlx.sql-parsing.sql-parser-class`.  
If not specified, it defaults to `com.github.sqlx.sql.parser.JSqlParser`.  
Custom implementations should implement `com.github.sqlx.sql.parser.SqlParser` or extend `com.github.sqlx.sql.parser.AbstractSqlParser`.

---

### Behavior on SQL Parsing Failure

```yaml
sqlx:
  sql-parsing:
    sql-parsing-fail-behavior: warning
```


When SQL parsing fails, you can choose one of the following behaviors (default is `WARNING`):

- **IGNORE**: Ignore the exception, treat the SQL as type `OTHER` (interpreted as a write operation).
- **WARNING**: Log a warning, treat the SQL as type `OTHER`.
- **FAILING**: Throw a `com.github.sqlx.exception.SqlParseException` and terminate execution.

SQL marked as `OTHER` will be treated as a write statement and routed to the write database by default.

---

### Load Balancing

```yaml
sqlx:
  clusters:
  - name: cluster_0
    defaulted: true
    read-load-balance-class: com.github.sqlx.loadbalance.WeightRandomLoadBalance
    write-load-balance-class: com.github.sqlx.loadbalance.WeightRandomLoadBalance
    writable-nodes:
      - write_0
    readable-nodes:
      - read_0
      - read_1
```


Different load balancing strategies can be configured per cluster.  
If not specified, it defaults to `com.github.sqlx.loadbalance.WeightRandomLoadBalance`.

---

## Data Source Configuration

You can configure any number of data sources flexibly based on your application needs. Here's an example:

```yaml
sqlx:
  enabled: true
  data-sources:
    - name: write_0 # Unique identifier for this data source
      weight: 99 # Weight used in load balancing
      defaulted: true # Whether it's the default data source
      data-source-class: com.zaxxer.hikari.HikariDataSource
      init-method: init # Initialization method
      destroy-method: close # Destruction method
      init-sql-script: classpath:init.sql # SQL script executed on initialization
      heartbeat-sql: select 1 # Heartbeat SQL for health check
      heartbeat-interval: 3000 # Interval for heartbeat checks in milliseconds
      props: # Connection properties, must match field names of the data source implementation
        driverClassName: org.h2.Driver
        jdbcUrl: jdbc:h2:mem:~/test1;FILE_LOCK=SOCKET;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=TRUE;AUTO_RECONNECT=TRUE;IGNORECASE=TRUE;
        username: sa
        password: pwd
        minIdle: 5
        maxPoolSize: 30
        connectionTimeout: 30000
        isAutoCommit: false
        isReadOnly: false
```


### Configuration Fields

- **name**: Unique identifier for the data source.
- **weight**: Weight for load balancing — higher weights mean higher probability of selection.
- **defaulted**: Whether this is the default data source (only one allowed).
- **data-source-class**: Implementation class of the data source (e.g., connection pool).
- **init-method**: Method called when initializing the data source.
- **destroy-method**: Method called when destroying the data source.
- **init-sql-script**: SQL script to execute during initialization.
- **heartbeat-sql**: SQL used for checking availability; unavailable data sources are marked as `DOWN` and excluded from load balancing.
- **heartbeat-interval**: Interval for heartbeat checks in milliseconds.
- **props**: Connection parameters that must match the field names of the data source class.

> **Note:**  
> The following fields are required in `props`:  
> - `driverClassName`
> - `jdbcUrl` (or `url`, `jdbc-url`)
> - `username`
> - `password`

Other parameter names should match those of the connection pool implementation. For example:

- **HikariCP**: `minIdle`, `maxPoolSize`, `connectionTimeout`, etc.
- **Druid**: `initialSize`, `minIdle`, `timeBetweenEvictionRunsMillis`, etc.

If your connection pool parameters are not properly set, you can implement `com.github.sqlx.integration.datasource.DataSourceInitializer` and register it into the Spring container.

---

## Cluster Configuration

You can configure multiple clusters flexibly. Clustering is optional unless your data sources are logically grouped.

Example:

```yaml
sqlx:
  clusters:
    - name: cluster_0
      defaulted: true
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
```


### Notes

- Each cluster must contain at least one **writable** and one **readable** data source.
- All data sources in a cluster must connect to the same **database type**.
- When multiple clusters exist, one must be designated as the **default cluster**.

---

## Metrics Configuration

SQLX provides rich monitoring capabilities. You can enable and manage them using the following configuration:

```yaml
sqlx:
  metrics:
    enabled: true
    username: admin
    password: adminpw
    collect-scope: SLOW
    slow-sql-millis: 300
    slow-transaction-millis: 3000
    file-directory: /usr/local/sqlx-metrics
    data-retention-duration: 2h
```


### Configuration Fields

- **enabled**: Whether to enable metrics.
- **username/password**: Credentials for accessing the metrics dashboard.
- **collect-scope**: Scope of collection — `SLOW` (slow SQL/transactions only) or `ALL`.
- **slow-sql-millis**: Threshold for marking SQL as "slow".
- **slow-transaction-millis**: Threshold for marking transactions as "slow".
- **file-directory**: Directory where collected metrics are stored.
- **data-retention-duration**: How long to keep the collected data (supports units: s, m, h, d, w, M, y).

### Optional Async Collection

```yaml
collect-mode: ASYNC
collect-core-pool-size: 10
collect-max-pool-size: 30
collect-keep-alive-millis: 10000
collect-queue-capacity: 3000
```


> **Note:**  
> By default, metrics are collected synchronously and only for `SLOW` cases. Full (`ALL`) collection is not recommended due to performance impact and increased disk usage.

---

## SQL Routing Configuration

SQLX provides flexible SQL routing functionality. You can define routing rules using AOP-style pointcuts.

Example:

```yaml
sqlx:
  pointcuts:
    - expression: "execution(* com.foo.ServiceA.fun1())"
      cluster: cluster_0
      nodes:
        - write_0
        - read_0
      propagation: true
```


### Configuration Fields

- **expression**: AOP-style expression to match method calls.
- **cluster**: Target cluster for routing.
- **nodes**: List of target nodes within the cluster.
- **propagation**: Whether to inherit routing rules from the calling method.

### Notes

- Ensure expressions are accurate to avoid unintended routing behavior.
- Nodes must belong to the specified cluster.
- Use `propagation: true` carefully to avoid unexpected inheritance in method chains.

---

With these configurations, you can flexibly manage multi-data-source and SQL routing features in SQLX. For further assistance, please refer to the official documentation or contact community support.