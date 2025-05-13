

# Monitoring & Management

`SQLX` provides built-in monitoring and management capabilities to help you track and analyze the performance and status of database operations in real-time. Through the monitoring interface, you can view data source statuses, SQL routing details, SQL execution statistics, transaction performance, and more.


![Monitoring & Management](https://github.com/user-attachments/assets/285654b6-d107-4664-bc65-bd249f3e8842)


---

## Web Container Support

`SQLX` provides an embedded web UI and supports both `Servlet` and `Spring WebFlux`.  
When starting a Spring Boot application, specify the `WebApplicationType`.

### Servlet Container

```java
@SpringBootApplication
public class ServletApplication {

    public static void main(String[] args) {
        new SpringApplicationBuilder(ServletApplication.class)
                .web(WebApplicationType.SERVLET)
                .run(args);
    }
}
```


### Spring WebFlux

```java
@SpringBootApplication
public class ReactiveApplication {

    public static void main(String[] args) {
        new SpringApplicationBuilder(ReactiveApplication.class)
                .web(WebApplicationType.REACTIVE)
                .run(args);
    }
}
```


---

## Monitoring Features Overview

- **Dashboard**: Provides an overview of all data sources, including type and current status.
- **Datasource**: Displays detailed information about all configured data sources.
- **Cluster**: View cluster configurations and statuses.
- **Routing Metrics**: Track SQL routing performance metrics.
- **SQL Metrics**: Analyze SQL execution behavior.
- **Transaction Metrics**: Monitor transaction execution performance.
- **Table Metrics**: View operation statistics at the table level.
- **Configuration**: Display current `SQLX` configuration details.

---

## Management Features Overview

- **Add Data Source**: Add a new data source dynamically.
- **Modify Data Source Weight & Status**: Adjust weight or change the status of a data source.
- **Remove Data Source**: Delete an existing data source.
- **Manage Cluster Nodes**: Add or remove nodes from a cluster.

---

### Important Notes

#### Data Source Statuses

- **UP**: The data source is available.
- **DOWN**: The data source is unreachable or failed health checks.
- **OUT_OF_SERVICE**: The node is temporarily excluded from service.
- **UNKNOWN**: The status of the data source is unknown.

> If you need to remove a data source, we recommend first setting its status to `OUT_OF_SERVICE`, then observing the **Dashboard** to ensure no traffic is being routed to it before deletion.
