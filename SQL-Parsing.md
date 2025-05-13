

# SQL Parsing

`SQLX` provides powerful SQL parsing capabilities and supports multiple SQL parsers to meet various application requirements. Through SQL parsing, SQLX can intelligently route SQL statements to appropriate data sources, enabling features such as read-write separation and load balancing.

---

## Configuring the SQL Parser

In `application.yml` or `application.properties`, you can specify the SQL parser class using the configuration key `sqlx.sql-parsing.sql-parser-class`.  
If not specified, SQLX defaults to using `com.github.sqlx.sql.parser.JSqlParser`.

```yaml
sqlx:
  enabled: true
  sql-parsing:
    sql-parser-class: com.github.sqlx.sql.parser.JSqlParser
```


If no value is set, it will default to `com.github.sqlx.sql.parser.JSqlParser`.

---

## Custom SQL Parser

You can also implement a custom SQL parser. A custom parser must implement the `com.github.sqlx.sql.parser.SqlParser` interface.

### Example of a Custom SQL Parser

```java
package com.example.sqlparser;

import com.github.sqlx.sql.parser.SqlParser;

public class CustomSqlParser implements SqlParser {
    @Override
    public SqlAttribute parse(String sql) {
        // Custom parsing logic
        return new DefaultSqlAttribute();
    }
}
```


When implementing a custom SQL parser, ensure that it works correctly — many features in SQLX rely on accurate SQL parsing.

---

## Behavior on SQL Parsing Failure

When SQL parsing fails, you can configure the behavior via `sqlx.sql-parsing.sql-parsing-fail-behavior`. The following options are available:

- **IGNORE**: Ignore the exception, mark the SQL type as `OTHER`, and treat it as a write statement.
- **WARNING**: Log a warning, mark the SQL type as `OTHER`, and treat it as a write statement.
- **FAILING**: Throw a `com.github.sqlx.exception.SqlParseException` and terminate the program.

```yaml
sqlx:
  sql-parsing:
    sql-parsing-fail-behavior: warning
```
