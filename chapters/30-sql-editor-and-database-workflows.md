# Chapter 30: SQL Editor and Database Workflows

The NetBeans Services window can expose database connections and an SQL editor, depending on installed drivers and version. Use it to explore schemas, run queries, and inspect results while learning. Treat destructive SQL with care: confirm the selected connection and database before executing updates or deletes.

## 1. Connect and select the correct database

Register a JDBC driver and connection using the database vendor's documented JDBC URL. Expand the connection to inspect schemas and tables. Before running SQL, confirm the active connection name and database. A development connection can look similar to a production connection, so use explicit names and separate credentials.

Do not put passwords in SQL scripts, screenshots, or committed project files. Use safe local configuration and least-privilege database users.

## 2. Start with read-only queries

Use `SELECT` to inspect data:

```sql
SELECT id, name, status
FROM tasks
WHERE status = 'OPEN'
ORDER BY id;
```

Limit results while exploring large tables, using syntax supported by your database. Select only the columns needed; `SELECT *` can return sensitive or unnecessary fields.

## 3. Use parameters in application code

The SQL editor is useful for manual exploration, but application SQL must use parameterized statements. Example SQL template:

```sql
SELECT id, name FROM customers WHERE email = ?
```

The Java application binds the email as data using `PreparedStatement`. Do not copy a query with concatenated user input into production code.

## 4. Insert, update, and delete carefully

An update without a `WHERE` clause may change every row. First preview the matching rows:

```sql
SELECT id, status FROM tasks WHERE id = 42;
```

Then apply a narrow update and inspect affected row count:

```sql
UPDATE tasks SET status = 'DONE' WHERE id = 42;
```

For important changes, use a transaction when supported, verify the result, and commit only when correct. For destructive practice, use a disposable database with sample data.

## 5. Schema and migrations

Tables, columns, indexes, and constraints define the schema. Prefer versioned migration scripts so new developers and deployment environments can recreate changes in order. A manual edit in an IDE database browser is hard to reproduce and can drift from the codebase.

## 6. Troubleshoot SQL execution

- Syntax errors are database-specific; check the dialect and reported position.
- Permission errors require the correct database role, not a broader account by default.
- Empty results can mean the wrong schema, filters, or environment.
- Slow queries may need indexes or query-plan investigation; do not add indexes blindly.
- Data type errors often indicate mismatched literals, parameters, or schema definitions.

## Exercises

### Exercise 1: Filter before changing

Why run a `SELECT` with the same `WHERE` clause before an `UPDATE`?

**Answer:** It confirms which rows match before changing them and can reveal a missing or overly broad condition.

### Exercise 2: Prefer specific columns

Why might `SELECT id, name` be preferable to `SELECT *`?

**Answer:** It retrieves only needed fields, can reduce data exposure and transfer, and makes the query's expectations clearer.

### Exercise 3: Manual SQL or application SQL

Where should user input be bound for an application query?

**Answer:** In a parameterized statement such as JDBC `PreparedStatement`, not concatenated into a SQL string.

## Challenges

### Challenge 1: Query overdue tasks

Write a query selecting task ID and due date for open tasks due before today, ordered by due date.

**Answer:**

```sql
SELECT id, due_date
FROM tasks
WHERE status = 'OPEN' AND due_date < CURRENT_DATE
ORDER BY due_date;
```

Date functions can differ by database; adjust to the vendor's SQL dialect.

### Challenge 2: Protect an update

Design a safe workflow to mark task 42 done.

**Answer:** Confirm the active development database, run a `SELECT` for ID 42, begin a transaction if appropriate, execute `UPDATE ... WHERE id = 42`, verify affected row count and new value, then commit. Roll back if the result is unexpected.

## Key takeaways

- Confirm the active database connection before running SQL.
- Explore with narrow read-only queries first.
- Preview target rows before updates and deletes.
- Use parameters in application code and migration scripts for schema changes.
- Practice destructive commands only in disposable data environments.

## Further reading

- [JDBC Basics](https://docs.oracle.com/javase/tutorial/jdbc/basics/)
- [PostgreSQL SQL documentation](https://www.postgresql.org/docs/current/sql.html)
- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
