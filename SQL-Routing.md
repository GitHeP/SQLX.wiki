
# SQL Routing

SQL routing is a core feature of the `SQLX` framework. It allows you to route SQL statements to different data sources or clusters based on specific rules. With flexible routing configurations, you can optimize database access and improve your application's performance and scalability.

---

## Configuring SQL Routing

You can configure SQL routing rules in `application.yml` or `application.properties`. Here is an example:

```yaml
sqlx:
  enabled: true
  pointcuts:
    - expression: "execution(* com.example.service.UserService.getUserById(..))"
      cluster: userCluster
      nodes:
        - read_0
        - read_1
      propagation: true
```


---

## Annotated SQL Routing

You can also use the `@SqlRouting` annotation (`com.github.sqlx.annotation.SqlRouting`) to define SQL routing rules directly in your code.

> ⚠️ **Note:** This approach introduces code-level intrusiveness. We recommend using configuration-based routing instead unless absolutely necessary.

### Example with `@SqlRouting`

```java
package com.example.service;

import lombok.extern.slf4j.Slf4j;
import com.github.sqlx.annotation.SqlRouting;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.beans.factory.annotation.Autowired;

@Service
@Slf4j
public class UserService {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    /**
     * This method retrieves a user by ID and uses the @SqlRouting annotation
     * to specify that the SQL operation should be routed to a specific cluster
     * and nodes.
     */
    @SqlRouting(cluster = "userCluster", nodes = {"read_0", "read_1"}, propagation = true)
    public Map<String, Object> getUserById(Long userId) {
        String sql = "SELECT * FROM users WHERE id = ?";
        Map<String, Object> user = jdbcTemplate.queryForMap(sql, userId);
        log.info("User: {}", user);
        return user;
    }

    /**
     * This method updates a user's information and specifies a different routing
     * configuration using the @SqlRouting annotation.
     */
    @SqlRouting(cluster = "userCluster", nodes = {"write_0"}, propagation = false)
    public void updateUser(Long userId, String newName) {
        String sql = "UPDATE users SET name = ? WHERE id = ?";
        int rowsAffected = jdbcTemplate.update(sql, newName, userId);
        log.info("Rows affected: {}", rowsAffected);
    }
}
```


Both annotation-based and configuration-based routing are functionally equivalent.

---

## Transaction Scenarios

`SQLX` is compatible with Spring’s transaction management. It automatically detects active transactions — if a method is marked as transactional, all SQL executed within it will be routed to the same writable data source and share the same `Connection`.

### Example Using `@Transactional`

```java
package com.example.service;

import com.github.sqlx.annotation.SqlRouting;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.transaction.annotation.Transactional;
import lombok.extern.slf4j.Slf4j;

@Service
@Slf4j
public class UserService {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    /**
     * This method performs a series of database operations within a transaction.
     * All SQL operations will be routed to the same writable data source.
     */
    @Transactional
    @SqlRouting(cluster = "userCluster", nodes = {"write_0"})
    public void performTransactionalOperations(Long userId, String newName) {
        // Retrieve user information
        String selectSql = "SELECT * FROM users WHERE id = ?";
        Map<String, Object> user = jdbcTemplate.queryForMap(selectSql, userId);
        log.info("User before update: {}", user);

        // Update user information
        String updateSql = "UPDATE users SET name = ? WHERE id = ?";
        int rowsAffected = jdbcTemplate.update(updateSql, newName, userId);
        log.info("Rows affected by update: {}", rowsAffected);

        // Insert a new log entry
        String insertSql = "INSERT INTO user_logs (user_id, action) VALUES (?, ?)";
        jdbcTemplate.update(insertSql, userId, "Updated user name to " + newName);

        // Retrieve updated user information
        user = jdbcTemplate.queryForMap(selectSql, userId);
        log.info("User after update: {}", user);
    }
}
```


---

### Transaction Propagation

When using Spring transaction propagation features, ensure your SQL routing propagation settings match them.

```java
package com.example.service;

import com.github.sqlx.annotation.SqlRouting;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.transaction.annotation.Propagation;
import org.springframework.transaction.annotation.Transactional;
import lombok.extern.slf4j.Slf4j;

@Service
@Slf4j
public class UserService {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Autowired
    private LogService logService;

    /**
     * This method starts a transaction and calls another method with a different
     * transaction propagation setting.
     */
    @Transactional(propagation = Propagation.REQUIRED)
    @SqlRouting(cluster = "cluster_0", nodes = {"write_0"})
    public void updateUserAndLog(Long userId, String newName) {
        String updateSql = "UPDATE users SET name = ? WHERE id = ?";
        int rowsAffected = jdbcTemplate.update(updateSql, newName, userId);
        log.info("Rows affected by update: {}", rowsAffected);

        String selectSql = "SELECT * FROM users WHERE id = ?";
        Map<String, Object> user = jdbcTemplate.queryForMap(selectSql, userId);
        log.info("User after update: {}", user);

        logService.logUserUpdate(userId, newName);
    }
}

@Service
@Slf4j
class LogService {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    /**
     * This method logs the user update action with a REQUIRES_NEW propagation setting,
     * meaning it will run in a new transaction.
     */
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    @SqlRouting(cluster = "cluster_0", nodes = {"write_1"}, propagation = false)
    public void logUserUpdate(Long userId, String action) {
        String insertSql = "INSERT INTO user_logs (user_id, action) VALUES (?, ?)";
        jdbcTemplate.update(insertSql, userId, "Updated user name to " + action);
        log.info("Logged user update for userId: {}", userId);
    }
}
```


In this example:
- SQL in `updateUserAndLog` is routed to `write_0` node under `cluster_0`.
- SQL in `logUserUpdate` runs inside a new transaction and is routed to `write_1` node under the same cluster.

---

## Nested Method Invocations

`SQLX` supports nested method calls. When nested, SQL will be routed based on the inner method's routing configuration, depending on whether propagation is allowed.

> ⚠️ **Important Notes**:
- `propagation` defaults to `true`. Set it to `false` to disable propagation.
- Ensure method calls go through Spring proxies; otherwise, routing won't take effect.

![Nested Method Invocation](https://github.com/user-attachments/assets/e78fab45-109c-431a-a40c-665db2cea5cd)


### Example

```java
package com.example.service;

import com.github.sqlx.annotation.SqlRouting;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.stereotype.Service;
import org.springframework.beans.factory.annotation.Autowired;
import lombok.extern.slf4j.Slf4j;

@Service
@Slf4j
public class UserService {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Autowired
    private LogService logService;

    @SqlRouting(cluster = "cluster_0", nodes = {"write_0"}, propagation = true)
    public void updateUser(Long userId, String newName) {
        String updateSql = "UPDATE users SET name = ? WHERE id = ?";
        jdbcTemplate.update(updateSql, newName, userId);
        log.info("Updated user: {}", userId);

        logService.logUserUpdate(userId, newName);
    }
}

@Service
@Slf4j
class LogService {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @Autowired
    private NotificationService notificationService;

    @SqlRouting(cluster = "cluster_0", nodes = {"write_1"}, propagation = true)
    public void logUserUpdate(Long userId, String action) {
        String insertSql = "INSERT INTO user_logs (user_id, action) VALUES (?, ?)";
        jdbcTemplate.update(insertSql, userId, action);
        log.info("Logged update for user: {}", userId);

        notificationService.sendNotification(userId, "Your account was updated.");
    }
}

@Service
@Slf4j
class NotificationService {

    @Autowired
    private JdbcTemplate jdbcTemplate;

    @SqlRouting(cluster = "cluster_1", nodes = {"write_0"}, propagation = false)
    public void sendNotification(Long userId, String message) {
        String insertSql = "INSERT INTO notifications (user_id, message) VALUES (?, ?)";
        jdbcTemplate.update(insertSql, userId, message);
        log.info("Sent notification to user: {}", userId);
    }
}
```


---

## Annotated SQL

`SQLX` supports embedding routing instructions directly in SQL queries via annotations.

> ⚠️ **Note**: Annotated SQL cannot be used inside transaction methods. It's best suited for single-database access scenarios like querying from multiple databases.

### Example: Route to Specific Node

```sql
/*!nodeName=read_0;*/ SELECT * FROM users WHERE id = 1;
```


---

## SQL Function Executor

`SQLX` provides a utility class `SqlExecutor`, which executes SQL functions and returns results. This is especially useful when working with ORM frameworks like JPA where raw SQL isn’t manually written.

### Example

```java
Employee result = SqlExecutor.execute(() -> employeeRepository.findById(1L), "write_0");
```


This achieves similar functionality to annotated SQL but works well with higher-level abstractions.

---

## Route Groups & Rules

A `RouteGroup` contains a set of `RouteRule` instances that determine how SQL is routed to data sources. You can customize both groups and rules to implement custom routing logic.

![Route Group](https://github.com/user-attachments/assets/53d2d1f0-1cf3-48b4-b3e9-a846854556a2)


### Built-in Route Rules

| Rule Class | Description |
|------------|-------------|
| `SingleDatasourceRouteRule` | Routes to a single specified data source |
| `TransactionRouteRule` | Handles SQL executed within a transaction |
| `ForceTargetRouteRule` | Forces SQL to a specific target |
| `RoutingNameSqlHintRouteRule` | Uses SQL annotations to determine routing |
| `ReadWriteSplittingRouteRule` | Implements read/write splitting |
| `NullSqlAttributeRouteRule` | Handles unparsable SQL |
| `DefaultDataSourceRouteRule` | Routes to the default data source |
| `RouteWritableRule` | Routes to a writable node |

You can find implementations in:
- `com.github.sqlx.rule.group.ClusterRouteGroupBuilder`
- `com.github.sqlx.rule.group.NoneClusterRouteGroupBuilder`

> ⚠️ **Note**: The order of rule execution matters. Conflicting rule orders may lead to incorrect routing behavior.

