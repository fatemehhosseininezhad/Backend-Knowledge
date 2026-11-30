
# ORM and Query Builders

## Status
🟡 In Progress

## 1. Definition

An ORM (Object-Relational Mapping) is a programming technique that maps database tables and rows to programming language objects.

It allows developers to interact with relational databases using objects and methods instead of writing SQL for every operation.

A Query Builder is a tool that helps construct SQL queries programmatically.

It provides a structured API for building SELECT, INSERT, UPDATE, and DELETE statements.

## 2. Why It Matters

Applications need to communicate with databases frequently.

Without abstraction, developers would need to write and manage SQL queries manually throughout the application.

ORMs and Query Builders help with:

- Code organization.
- Query construction.
- Data mapping.
- Relationship management.
- Parameterized queries.
- Database integration.

However, they do not eliminate the need to understand SQL.

## 3. Raw SQL

Raw SQL means writing database queries directly.

Example:

```sql
SELECT *
FROM users
WHERE age > 18;
```

Advantages:

- Full control over SQL.
- Explicit query behavior.
- Access to database-specific features.
- Easier inspection of complex SQL.

Disadvantages:

- More manual mapping.
- SQL may become scattered across the application.
- Developers must manage query construction carefully.

## 4. Query Builder

A Query Builder constructs SQL using programming language methods.

Example using SQLAlchemy Core:

```python
from sqlalchemy import select

query = select(users).where(users.c.age > 18)
```

The query is represented as a SQL expression.

It can be compiled into SQL and executed through a database connection.

A Query Builder does not necessarily map database rows to full ORM objects.

## 5. ORM

An ORM maps database records to application objects.

Example using SQLAlchemy ORM:

```python
from sqlalchemy import select

statement = select(User).where(User.age > 18)

users = db.scalars(statement).all()
```

Here:

- User represents an ORM-mapped class.
- select(User) creates a query.
- where() adds a condition.
- scalars() extracts ORM entities from the result.
- all() retrieves the results.

## 6. SQLAlchemy Architecture

SQLAlchemy provides multiple abstraction layers.

### SQLAlchemy Core

Provides:

- SQL expression language.
- Query construction.
- Database connections.
- Transactions.
- Schema definitions.

### SQLAlchemy ORM

Provides:

- Object-relational mapping.
- Session management.
- Identity Map.
- Relationship management.
- Unit of Work.

The ORM uses SQLAlchemy Core to construct and execute SQL.

## 7. How an ORM Query Works

Consider:

```python
users = db.scalars(
    select(User).where(User.age > 18)
).all()
```

Conceptually, the process is:

1. Application creates a SQLAlchemy expression.
2. SQLAlchemy builds an internal representation of the query.
3. The dialect converts the expression into database-specific SQL.
4. The DBAPI driver sends SQL to the database.
5. The database parses and executes the query.
6. The driver receives the result.
7. SQLAlchemy processes the returned rows.
8. ORM entities are created or retrieved through the Identity Map.
9. Application receives Python objects.

The ORM does not execute queries by itself. The database engine performs the actual SQL execution.

## 8. Identity Map

The Identity Map is a Session-level mechanism that maintains one ORM object instance for a particular database identity within that Session.

For example:

```python
user1 = db.get(User, 10)
user2 = db.get(User, 10)

print(user1 is user2)
```

Within the same Session, this will normally return True.

The Identity Map helps maintain object identity and coordinate changes.

It is not a general-purpose query cache.

## 9. Unit of Work

The Unit of Work tracks changes to ORM-managed objects.

Example:

```python
user = db.get(User, 10)

user.name = "Ali"

db.commit()
```

Conceptually:

1. ORM tracks the object.
2. The application modifies an attribute.
3. SQLAlchemy detects the change.
4. The Unit of Work schedules an UPDATE.
5. The UPDATE is executed during flush.
6. The transaction is committed.

## 10. Flush vs Commit

These operations are not the same.

### Flush

Flush sends pending ORM changes to the database within the current transaction.

It does not commit the transaction.

### Commit

Commit finalizes the transaction.

A commit normally triggers a flush first if there are pending changes.

Example:

```python
db.add(user)

db.flush()

# INSERT has been sent to the database.
# The transaction is still open.

db.commit()
```

## 11. Practical Comparison

| Feature | Raw SQL | Query Builder | ORM |
|---|---|---|---|
| SQL control | High | High | Abstracted |
| Object mapping | Manual | Usually manual | Built-in |
| Relationships | Manual | Manual | Built-in |
| Complex SQL | Excellent | Excellent | Possible |
| Learning curve | SQL knowledge | Moderate | Higher |

## 12. Common Problems

### Hidden Queries

ORM operations may execute SQL when developers do not expect it.

### N+1 Queries

Accessing relationships can trigger additional queries.

### Over-fetching

Loading unnecessary columns or relationships increases database and application workload.

### Complex ORM Queries

Some queries become harder to understand when expressed through deeply nested ORM constructs.

### Session Misuse

Sharing one SQLAlchemy Session between concurrent requests or independent threads can cause problems.

A Session is mutable stateful transaction-oriented machinery, not a thread-safe shared connection pool.

## 13. Debugging

Enable SQL logging:

```python
engine = create_engine(
    DATABASE_URL,
    echo=True
)
```

This displays SQL statements generated by SQLAlchemy.

For production, configure structured logging instead of enabling verbose SQL output indiscriminately.

## 14. Interview Questions

1. What is ORM?
2. What is the difference between ORM and Query Builder?
3. What is SQLAlchemy Core?
4. What is SQLAlchemy ORM?
5. What is the Identity Map?
6. What is the Unit of Work pattern?
7. What is the difference between flush and commit?
8. Does ORM eliminate the need to understand SQL?
9. How does SQLAlchemy translate Python expressions into SQL?

## 15. Review Checklist

- [ ] Understand Raw SQL.
- [ ] Understand Query Builders.
- [ ] Understand ORM.
- [ ] Understand SQLAlchemy Core.
- [ ] Understand SQLAlchemy ORM.
- [ ] Understand Identity Map.
- [ ] Understand Unit of Work.
- [ ] Understand flush vs commit.
- [ ] Inspect generated SQL.

## Related Topics

- Database Transactions
- Connection Pool
- N+1 Problem
- Database Indexing
- SQL Query Execution
