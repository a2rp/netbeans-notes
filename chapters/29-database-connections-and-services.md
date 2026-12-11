# Chapter 29: Database Connections and Services

NetBeans can help you register database connections and inspect schemas, but a desktop tool connection is not automatically the same as your application's production configuration. Learn to connect safely, keep credentials private, and use JDBC from application code only through a clear data-access layer.

## 1. Register a database connection in the IDE

Open the Services window and locate Databases. Depending on the installed database driver and NetBeans version, you can add a JDBC driver, create a connection, and browse tables. Supply the correct JDBC URL, user, and password. Do not commit a password or export a connection file containing credentials.

An example URL shape for a local PostgreSQL database is:

```text
jdbc:postgresql://localhost:5432/sampledb
```

Use the database vendor's current JDBC documentation for the exact URL, driver, and authentication options. The example assumes a local database and is not a production configuration.

## 2. JDBC connection basics

Application code should use a JDBC driver dependency and a `DataSource` or managed connection provider when appropriate. A small learning example may use `DriverManager`:

```java
String url = System.getenv("APP_DB_URL");
String user = System.getenv("APP_DB_USER");
String password = System.getenv("APP_DB_PASSWORD");

try (Connection connection = DriverManager.getConnection(url, user, password)) {
    System.out.println("Connected: " + !connection.isClosed());
}
```

Imports omitted: `java.sql.Connection` and `java.sql.DriverManager`. The try-with-resources block closes the connection. Environment variables are one local-development option; production secrets should come from a suitable secret manager or platform configuration.

## 3. Query safely with prepared statements

Never build SQL by concatenating user input:

```java
String sql = "SELECT id, name FROM customers WHERE email = ?";
try (PreparedStatement statement = connection.prepareStatement(sql)) {
    statement.setString(1, email);
    try (ResultSet results = statement.executeQuery()) {
        while (results.next()) {
            System.out.println(results.getLong("id") + " " + results.getString("name"));
        }
    }
}
```

Prepared statement parameters help separate values from SQL syntax and reduce injection risk. They do not replace authorization, input validation, or careful query design.

## 4. Manage transactions

By default, JDBC connections commonly use auto-commit. For a group of operations that must succeed together, disable auto-commit, commit on success, and roll back on failure:

```java
connection.setAutoCommit(false);
try {
    // execute related updates
    connection.commit();
} catch (SQLException ex) {
    connection.rollback();
    throw ex;
} finally {
    connection.setAutoCommit(true);
}
```

In production, restore connection state carefully, especially when connections come from a pool. Framework transaction managers are often safer for larger applications.

## 5. Separate data access

Keep JDBC code in a repository/DAO or service layer, not inside a button click handler or UI component. This separation makes queries testable and keeps UI code focused on presentation. Use migrations or versioned SQL scripts for schema changes instead of relying on undocumented manual edits.

## 6. Troubleshoot connection errors

- **Connection refused:** database may be stopped or host/port is wrong.
- **Authentication failed:** check user, password source, and database permissions without printing secrets.
- **Driver not found:** verify the JDBC dependency and project synchronization.
- **Unknown database/schema:** check URL, database name, and initialization.
- **Timeout:** check networking, firewall, TLS, and server availability.

Capture the SQLState and safe error context. Never log the password or full connection string if it embeds credentials.

## Exercises

### Exercise 1: Identify sensitive data

What should not be committed in a database connection configuration?

**Answer:** Passwords, tokens, private host details when sensitive, and any embedded credentials. Commit a safe example template instead.

### Exercise 2: Avoid injection

Why is `"... WHERE email='" + email + "'"` unsafe?

**Answer:** User input can change the SQL structure. Use a parameterized `PreparedStatement` and bind the email as a value.

### Exercise 3: Connection refused

Name two checks for a local “connection refused” error.

**Answer:** Confirm the database service is running and verify the host and port in the JDBC URL.

## Challenges

### Challenge 1: Query a customer

Write a parameterized query that finds a customer by ID and prints their name.

**Answer:**

```java
String sql = "SELECT name FROM customers WHERE id = ?";
try (PreparedStatement ps = connection.prepareStatement(sql)) {
    ps.setLong(1, customerId);
    try (ResultSet rs = ps.executeQuery()) {
        if (rs.next()) System.out.println(rs.getString("name"));
        else System.out.println("Customer not found");
    }
}
```

### Challenge 2: Keep UI responsive

Plan how a desktop form should run a slow database search without freezing.

**Answer:** Move query work to a background worker, show a loading state, disable duplicate submission if appropriate, then update the UI on the Swing/JavaFX UI thread and display a safe error if it fails.

## Key takeaways

- IDE database connections are for development and should not expose credentials.
- Use JDBC drivers through the build system and close resources reliably.
- Parameterize SQL values with prepared statements.
- Use transactions for related updates and a data-access layer for queries.
- Keep database work off the UI thread and report safe diagnostics.

## Further reading

- [JDBC Basics](https://docs.oracle.com/javase/tutorial/jdbc/basics/)
- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
