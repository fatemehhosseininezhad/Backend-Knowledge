# Database Connection

## Status
🟡 Review Required

## 1. Definition

A Database Connection is a communication channel between an application and a database server.

It allows the application to:
- Send SQL queries.
- Receive query results.
- Execute database operations.
- Manage transactions.

## 2. Architecture

```text
Application
     |
     v
Database Driver
     |
     v
Database Connection
     |
     v
Database Server
```

## 3. Main Components

### Application
The application that needs to access database data.

### Database Driver
A software component that implements the database communication protocol and allows the application to communicate with the database.

Examples:
- psycopg (PostgreSQL)
- mysqlclient (MySQL)
- python-oracledb (Oracle)
- sqlite3 (SQLite)

### Database Connection
The communication channel used to exchange commands and results between the application and database server.

### Database Server
The database management system that receives and executes database operations.

## 4. Connection vs Session

These concepts are related but not identical.

### Connection
Represents the communication channel between the application and database.

### Session
In SQLAlchemy, Session is an object that manages ORM operations and transaction state.

A Session can acquire a database connection when it needs to communicate with the database.

Important:
A Session does not necessarily create a new physical database connection every time it is created.

## 5. Connection Lifecycle

A simplified lifecycle:

```text
Application Request
       |
       v
Create / Obtain Session
       |
       v
Acquire Connection
       |
       v
Execute SQL
       |
       v
Commit / Rollback
       |
       v
Release Connection
       |
       v
Close Session
```

## 6. FastAPI Example

```python
def get_db():
    db = SessionLocal()

    try:
        yield db
    finally:
        db.close()
```

This dependency:
- Creates a SQLAlchemy Session.
- Provides it to the request handler.
- Closes the Session after the request finishes.

The Session may acquire a connection from the configured connection pool.

## 7. Common Problems

- Connection leaks
- Connection timeout
- Too many connections
- Database unavailable
- Connection pool exhaustion
- Unclosed transactions

## 8. Important Distinctions

| Concept | Responsibility |
|---|---|
| Driver | Database communication implementation |
| Connection | Communication channel |
| Session | ORM and transaction management |
| Transaction | Logical unit of database work |
| Connection Pool | Reuses and manages connections |

## 9. Review Questions

1. What is a database connection?
2. What is the responsibility of a database driver?
3. What is the difference between Session and Connection?
4. Does creating a Session always create a physical connection?
5. What happens when `db.close()` is called?
6. Why do applications use connection pools?

## 10. Review Checklist

- [ ] I understand Database Connection.
- [ ] I understand Database Driver.
- [ ] I can explain Session vs Connection.
- [ ] I understand Connection Lifecycle.
- [ ] I understand how FastAPI manages a Session.
- [ ] I can explain why Connection Pool is needed.

## 11. Related Topics

- Connection Pool
- Connection States
- Transactions
- Idle in Transaction
- ORM & Query Builders