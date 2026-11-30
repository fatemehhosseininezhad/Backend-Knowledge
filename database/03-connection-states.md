
# 03 — Database Connection States

## Status
🟡 In Progress

## 1. What Is a Connection State?

A Connection State represents the current condition of a database connection and determines whether it is available, currently in use, or no longer usable.

A database connection can move through different states during its lifetime.

Note: There is no single universal state machine shared by every database driver and connection pool. The states below describe a conceptual connection lifecycle.

## 2. Main Connection States

### Created

A physical connection to the database server has been established.

### Idle

The connection is open and available in the pool, but it is not currently being used by an application request.

### Checked Out (In Use)

The application has borrowed the connection from the pool.

Other requests cannot use that same connection simultaneously through the pool.

### Executing Query

The connection is being used to send a SQL statement to the database and retrieve its result.

This is an activity performed while the connection is checked out, rather than necessarily a separate driver-level state.

### Transaction Active

A transaction is in progress on the connection and has not yet been committed or rolled back.

### Returned to Pool (Checkin)

The application has finished using the connection and returns it to the pool.

The pool may perform cleanup, such as rolling back an unfinished transaction, before making it available again.

### Invalidated

The pool or driver has determined that the connection is no longer safe to reuse.

This may happen because of a network failure or database disconnection.

An invalidated connection is discarded and may be replaced when a later checkout requires one.

### Closed

The physical connection has been closed and can no longer communicate with the database.

## 3. Conceptual Connection Lifecycle

```text
       Physical Connection Created
                  |
                  v
                 Idle
                  |
                  | Checkout
                  v
             Checked Out
                  |
                  v
           Execute SQL Query
                  |
                  v
          Transaction Active
             /          \
            /            \
        Commit          Rollback
            \            /
             \          /
                  |
                  v
                Checkin
                  |
                  v
                 Idle
                  |
                  | Pool disposal / recycle
                  v
                Closed
```

A connection can also become invalid while it is checked out:

```text
Checked Out
     |
     | Network failure / disconnect
     v
 Invalidated
     |
     v
 Discarded / Replaced
```

The exact transitions depend on the database driver, database, and pool implementation.

## 4. Connection State vs. Pool State

A Connection State describes one individual connection.

A Pool State describes the overall condition of the collection of connections.

For example:

```text
Connection Pool
|
|-- Connection 1 → Checked Out
|-- Connection 2 → Idle
|-- Connection 3 → Checked Out
|-- Connection 4 → Idle
|-- Connection 5 → Invalidated
```

A pool can contain multiple connections in different states at the same time.

## 5. Transaction States

A transaction groups database operations into one logical unit of work.

Example:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

The transaction begins with `BEGIN` and finishes with `COMMIT`.

If an operation fails and the transaction should be cancelled, the application can use:

```sql
ROLLBACK;
```

Important distinction:

A Transaction State and a Connection State are related but different concepts.

A connection can be checked out without currently having an active transaction.

A transaction, when active, runs on a database connection.

## 6. Connection Failure and Invalidation

A connection can become unusable for several reasons:

- Database server restart
- Network failure
- Connection termination by the database server
- Connection timeout or disconnection
- Certain driver or protocol errors

When a connection is detected as disconnected, the pool can invalidate it so that it is not handed to another request.

A later checkout may create a replacement connection.

`pool_pre_ping=True` helps detect stale connections before they are handed to the application.

It does not prevent every possible disconnection during query execution.

## 7. Practical Example — SQLAlchemy

```python
from sqlalchemy import create_engine, text

engine = create_engine(
    DATABASE_URL,
    pool_size=5,
    max_overflow=0,
    pool_pre_ping=True
)

with engine.connect() as connection:

    result = connection.execute(
        text("SELECT * FROM users")
    )

    users = result.fetchall()

# The SQLAlchemy Connection object is closed here.
# Its underlying DBAPI connection is normally returned
# to the pool for reuse.
```

Explanation:

1. `engine.connect()` requests a connection from the pool.
2. The pool checks out an available connection or creates one if allowed.
3. `connection.execute()` executes the SQL statement.
4. `fetchall()` retrieves the result rows.
5. Exiting the `with` block closes the SQLAlchemy Connection object.
6. If the underlying connection is still valid, it is normally returned to the pool.

Calling `Connection.close()` does not necessarily close the physical database connection.

With a pooled Engine, it normally returns the underlying connection to the pool.

## 8. Connection Cleanup and Rollback

A connection may be returned while a transaction is still unfinished.

SQLAlchemy's pool normally performs a rollback when a connection is returned, to ensure that unfinished transactional state does not leak into the next use.

This is commonly called **Reset on Return**.

Applications should explicitly commit or roll back transactions according to their intended business logic.

## 9. Connection State and SQLAlchemy Session

A SQLAlchemy Session is not itself a database connection.

- `Session`: Manages ORM operations and transaction state.
- `Engine`: Manages database connectivity and provides access to the pool.
- `Connection`: Represents SQLAlchemy's connection-level interface.
- `DBAPI Connection`: The underlying connection object supplied by the database driver.
- `Connection Pool`: Manages reusable DBAPI connections.

A Session generally acquires a connection when it first needs database access.

When its transaction ends, the connection is normally returned to the pool.

The Session object can remain open and may acquire another connection for a later transaction.

## 10. Best Practices

1. Always close Sessions or use context managers.
2. Commit successful transactions explicitly.
3. Roll back failed transactions when necessary.
4. Keep transactions reasonably short.
5. Avoid sharing one Session across concurrent threads or asyncio tasks.
6. Use `pool_pre_ping` when stale connections are a concern.
7. Monitor checked-out connections and pool timeouts.
8. Treat invalidated connections as unusable.
9. Remember that returning a connection to the pool is different from physically closing it.

## 11. Important Terminology

| Term | Meaning |
|---|---|
| Created | Physical connection established |
| Idle | Available in the pool |
| Checked Out | Borrowed by the application |
| Executing Query | SQL operation is running |
| Transaction Active | Transaction has not finished |
| Checkin | Connection returned to the pool |
| Invalidated | Connection is no longer safe to reuse |
| Closed | Physical connection has been closed |
| Reset on Return | Pool cleanup performed before reuse |

## 12. Key Takeaways

1. A connection moves through different conditions during its lifetime.
2. Idle means available in the pool; Checked Out means borrowed by the application.
3. A connection can be checked out while a transaction is active or inactive.
4. Commit and Rollback finish a transaction; they do not necessarily close the physical connection.
5. Checkin returns a reusable connection to the pool.
6. Invalidated connections must not be reused.
7. `Connection.close()` in SQLAlchemy normally returns a pooled connection rather than physically closing it.
8. Connection states and pool states describe different levels of the system.

**Core Concept:**

A database connection has a lifecycle. The connection pool manages its availability and reuse, while the application and transaction manager control how it is used.
