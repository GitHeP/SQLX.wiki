

# Introduction

`SQLX` is an extension of JDBC, primarily supporting multiple data sources.  
It provides a more flexible and efficient way to manage and operate multiple database connections, simplifying the routing and switching logic of database access in systems.

SQLX is implemented in a lightweight and non-intrusive manner. While fulfilling user requirements, it does not impose any changes on user code, avoiding deep technical dependencies on any single technology.  
This makes it easier for users, reducing development and replacement costs.

## How It Works

![Working Principle](https://github.com/user-attachments/assets/b3cddcba-7f28-4f11-b8e5-f0a172eb11b2)


- SQL statement parsing
- The `RouteRule` routing rules within the `RouteGroup` determine which data source the SQL statement will be routed to for execution

## How to Contribute

- If you encounter bugs or have new feature requests while using SQLX, feel free to submit an issue. Please follow the standard template so we can quickly understand and address your problem or implement your request.
- If you'd like to contribute to the codebase, welcome to submit a pull request (Learn how to use [pull request](https://help.github.com/articles/using-pull-requests)).
- If SQLX has helped your business and you think it's a great product, please recommend it to your friends and colleagues — thank you!

## Contact

- You can send emails to [dawn.hexingmo@gmail.com](mailto:dawn.hexingmo@gmail.com)
