# Database Connection Pool

## Status
🟡 In Progress

## 1. Definition

A Connection Pool is a mechanism that manages a collection of reusable database connections.

Instead of creating a new physical database connection for every request, an application can borrow an existing connection from the pool and return it after completing its database operations.

The main purpose is to reduce connection establishment overhead and manage database connections efficiently.

## 2. Why Do We Need Connection Pooling?

Creating a database connection is relatively expensive.

It may involve:

- DNS resolution
- TCP handshake
- Database authentication
- TLS negotiation (when configured)
- Database session initialization

Imagine an application receiving 1,000 requests.

Without connection pooling:

```text
Request 1   → Create Connection → Query → Close
Request 2   → Create Connection → Query → Close
Request 3   → Create Connection → Query → Close
...
Request 1000 → Create Connection → Query → Close
```

This can produce significant overhead.

With connection pooling:

```text
                 Application
                      |
                      v
               Connection Pool
                      |
          +-----------+-----------+
          |           |           |
       Conn 1       Conn 2       Conn 3
          |           |           |
          +-----------+-----------+
                      |
                      v
                  Database
```

Connections are reused instead of repeatedly created and destroyed.

## 3. Connection Pool Lifecycle

A typical connection lifecycle:

```text
          Application Request
                   |
                   v
            Request Connection
                   |
                   v
             Pool Checkout
                   |
                   v
         Execute Database Query
                   |
                   v
          Commit / Rollback
                   |
                   v
             Pool Checkin
                   |
                   v
          Connection Available
             for Reuse
```

Important terminology:

### Checkout

The process of obtaining a connection from the pool.

### Checkin

Returning a connection to the pool after its use.

### Connection Reuse

Using an existing connection for multiple database operations over time.

## 4. Important Pool Components

### Pool Size

The number of connections that the pool can retain as its normal pool capacity.

For SQLAlchemy QueuePool, pool_size represents the number of connections that can remain in the pool when they are not currently checked out.

### Max Overflow

The maximum number of additional connections that may be created temporarily beyond the configured pool size.

### Pool Timeout

The maximum time a request waits to obtain a connection when the pool has no available connections.

### Pool Recycle

A configuration that replaces connections after a specified age when they are next checked out.

It does not periodically close connections in the background.

### Pool Pre-Ping

A mechanism that checks whether a connection is still alive before handing it to the application.

If the connection is detected as invalid, SQLAlchemy attempts to replace it.

### Pool Exhaustion

A situation where all available pool connections are checked out and new requests cannot obtain a connection immediately.

New requests must wait for a connection to become available or encounter a timeout.

## 5. SQLAlchemy Connection Pool

SQLAlchemy provides connection pooling through its Engine.

Example:

```python
from sqlalchemy import create_engine

engine = create_engine(
    DATABASE_URL,
    pool_size=5,
    max_overflow=10,
    pool_timeout=30,
    pool_recycle=1800,
    pool_pre_ping=True
)
```

Explanation:

- `pool_size=5`: Retain up to five normal connections in the pool.
- `max_overflow=10`: Allow up to ten additional temporary connections.
- `pool_timeout=30`: Wait up to 30 seconds for a connection.
- `pool_recycle=1800`: Recycle connections older than 30 minutes when they are next checked out.
- `pool_pre_ping=True`: Test connection liveness before checkout.

For QueuePool, the theoretical maximum number of simultaneous connections for this Engine is:

```text
pool_size + max_overflow

5 + 10 = 15
```

This is not necessarily the number of connections opened immediately.

Important:

When an overflow connection is returned to the pool, SQLAlchemy normally closes it instead of retaining it.

The pool retains up to `pool_size` idle connections.

## 6. Connection Pool and SQLAlchemy Session

A Session and a Connection Pool have different responsibilities.

```text
FastAPI Request
      |
      v
SQLAlchemy Session
      |
      v
SQLAlchemy Engine
      |
      v
Connection Pool
      |
      v
Database Connection
      |
      v
Database Server
```

The Session manages ORM operations and transaction state.

The Engine manages database connectivity.

The Pool manages reusable physical connections.

A Session generally acquires a connection when it first needs database access.

After the transaction ends, the connection can be returned to the pool while the Session itself remains open.

### Important: Session and Connection Are Not the Same Thing

A Session is a logical ORM unit of work.

A Connection represents an active database connection.

A Session does not necessarily hold a connection throughout its entire lifetime.

For example:

```python
session = SessionLocal()

# No database connection necessarily acquired yet.

users = session.query(User).all()

# A database connection is acquired here.

session.commit()

# The transaction ends and the connection is normally returned
# to the connection pool.

session.close()

# The Session is closed and any remaining resources are released.
```

### Session Lifecycle in FastAPI

A common dependency pattern:

```python
def get_db():
    db = SessionLocal()

    try:
        yield db
    finally:
        db.close()
```

FastAPI uses this dependency to provide a Session to the endpoint.

When the request finishes, the cleanup code closes the Session.

Calling `db.close()` releases its checked-out connection back to the pool, if one is being held.

It does not necessarily close the underlying physical database connection.

The connection can be reused by another request.

## 7. What Happens When the Connection Pool Is Full?

Imagine the following configuration:

```python
engine = create_engine(
    DATABASE_URL,
    pool_size=5,
    max_overflow=0,
    pool_timeout=30
)
```

Now imagine 100 requests arriving simultaneously.

### Step 1: First Five Requests

The first five requests obtain connections.

```text
Request 1 → Connection 1
Request 2 → Connection 2
Request 3 → Connection 3
Request 4 → Connection 4
Request 5 → Connection 5
```

All five connections are checked out.

### Step 2: Remaining Requests

The remaining requests cannot obtain a connection immediately.

They must wait until a checked-out connection is returned.

```text
Connection Pool:

Conn 1 → Busy
Conn 2 → Busy
Conn 3 → Busy
Conn 4 → Busy
Conn 5 → Busy

Waiting Requests:

Request 6
Request 7
Request 8
...
Request 100
```

### Step 3: Connection Checkin

When one request finishes its transaction and returns a connection:

```text
Request 1 → Connection 1 → Checkin
```

Another waiting request can obtain that connection.

```text
Request 6 → Connection 1 → Checkout
```

### Step 4: Pool Timeout

If a request cannot obtain a connection within 30 seconds, SQLAlchemy raises:

```python
sqlalchemy.exc.TimeoutError
```

Important:

This is a connection acquisition timeout, not necessarily an HTTP request timeout or a database query execution timeout.

## 8. Where Do Waiting Requests Actually Wait?

Connection Pool waiting and request scheduling are two different concepts.

The location and behavior of waiting depend on the application's execution model.

### Synchronous Execution

Example:

```python
@app.get("/users")
def get_users(db: Session = Depends(get_db)):
    return db.query(User).all()
```

FastAPI runs normal synchronous endpoint functions in a thread pool.

If a thread requests a connection and the pool is exhausted, that thread can block while waiting.

```text
Request
   |
   v
Thread Pool
   |
   v
Connection Pool
   |
   +---- Connection Available? ---- No
   |
   v
Thread waits (Blocking)
```

The thread is occupied even though it has not obtained a database connection.

### Asynchronous Execution

Example:

```python
@app.get("/users")
async def get_users(session: AsyncSession = Depends(get_async_db)):
    result = await session.execute(select(User))
    return result.scalars().all()
```

With an asynchronous SQLAlchemy engine and compatible connection pool, waiting for a connection can suspend the coroutine without blocking the Event Loop thread.

```text
Request
   |
   v
Coroutine
   |
   v
Async Connection Pool
   |
   +---- Connection Available? ---- No
   |
   v
Coroutine suspends
   |
   v
Event Loop executes other tasks
```

Important:

Using `async def` alone does not make synchronous database operations asynchronous.

The database driver, engine, session and pool must support asynchronous execution.

## 9. Connection Pool and Multiple Workers

A particularly important concept in production systems is that each application process generally has its own Engine and Connection Pool.

Imagine:

```text
4 Application Workers

Worker 1 → Pool (5 connections)
Worker 2 → Pool (5 connections)
Worker 3 → Pool (5 connections)
Worker 4 → Pool (5 connections)
```

If each worker uses:

```python
pool_size=5
max_overflow=