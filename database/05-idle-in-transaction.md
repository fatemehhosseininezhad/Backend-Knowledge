
# Idle in Transaction

## Status
🟡 In Progress

## 1. Definition

Idle in Transaction is a database connection state in which a transaction has started but the database connection is currently not executing a query.

The transaction remains open and has not been committed or rolled back.

In PostgreSQL, this state appears as:

```text
idle in transaction
```

## 2. Why It Matters

An open transaction can hold resources even when no SQL query is running.

Long-running idle transactions can cause:

- Lock contention.
- Delayed VACUUM cleanup.
- Table and row version accumulation.
- Increased database storage usage.
- Connection pool exhaustion.
- Reduced database performance.

## 3. Connection States

PostgreSQL exposes several connection states through pg_stat_activity.

### active

The connection is executing a query.

### idle

The connection is waiting for the next client command and has no active transaction.

### idle in transaction

The connection is waiting for the next client command while a transaction is still open.

### idle in transaction (aborted)

A query failed inside a transaction, and the transaction is in an aborted state.

A ROLLBACK is required before normal transaction processing can continue.

## 4. How It Happens

Consider this example:

```sql
BEGIN;

SELECT *
FROM users
WHERE id = 10;
```

Now imagine the application:

1. Starts a transaction.
2. Executes a SELECT query.
3. Receives the result.
4. Performs some unrelated work.
5. Forgets to commit or rollback.

The database connection becomes:

```text
idle in transaction
```

The database is waiting for the next command, but the transaction is still open.

## 5. Why It Is Dangerous

### 5.1 Locks

A transaction may retain locks acquired by earlier statements.

Other transactions may have to wait for conflicting locks.

### 5.2 MVCC and VACUUM

PostgreSQL uses MVCC to maintain multiple row versions.

An old transaction snapshot may prevent VACUUM from removing row versions that could still be visible to that transaction.

This can lead to table bloat.

### 5.3 Connection Pool Exhaustion

Imagine:

- Pool size: 10
- Active requests: 10
- All connections are stuck in open transactions.

New requests cannot acquire a connection until one becomes available.

The application may experience connection pool timeouts.

## 6. Practical PostgreSQL Monitoring

```sql
SELECT
    pid,
    usename,
    application_name,
    state,
    xact_start,
    now() - xact_start AS transaction_duration,
    query
FROM pg_stat_activity
WHERE state LIKE 'idle in transaction%';
```

This query identifies idle transactions and their duration.

## 7. How to Prevent It

### Always Close Transaction Boundaries

Every transaction should end with either:

```sql
COMMIT;
```

or:

```sql
ROLLBACK;
```

### Keep Transactions Short

Do not perform slow external API calls while holding a database transaction open.

Bad approach:

1. Begin transaction.
2. Update database.
3. Call external payment API.
4. Wait for several seconds.
5. Commit.

Better approach:

Keep database transactions short and separate external operations where consistency requirements allow.

For workflows requiring coordination across systems, consider patterns such as the Saga Pattern or Transactional Outbox.

### Use Context Managers

SQLAlchemy supports transaction context managers:

```python
with SessionLocal() as db:
    with db.begin():
        db.add(user)
        db.add(order)
```

The transaction is committed when the block succeeds and rolled back if an exception occurs.

The session is also closed when its context exits.

### Configure Timeouts

PostgreSQL provides:

```sql
SHOW idle_in_transaction_session_timeout;
```

You can configure it:

```sql
SET idle_in_transaction_session_timeout = '60s';
```

This terminates sessions that remain idle inside a transaction longer than the configured duration.

Be careful: terminating a session rolls back its open transaction.

## 8. SQLAlchemy Session Considerations

A SQLAlchemy Session is not automatically equivalent to an open PostgreSQL transaction at every moment.

SQLAlchemy commonly uses autobegin behavior.

A database transaction may start when the Session first performs an operation requiring database access.

Therefore:

- Creating a Session does not necessarily immediately acquire a database connection.
- Executing a query can acquire a connection and begin a transaction.
- Leaving a transaction open can keep the connection checked out from the pool.
- Closing the Session releases its connection resources and rolls back unfinished transactional work.

## 9. Common Problems

### Session Is Never Closed

The application forgets to close a database Session.

### Missing Commit or Rollback

The transaction remains open after database operations.

### External API Calls Inside Transactions

The database transaction stays open while the application waits for another service.

### Incorrect Dependency Lifecycle

A FastAPI dependency does not properly manage the Session lifecycle.

## 10. Debugging

Check long-running transactions:

```sql
SELECT
    pid,
    state,
    now() - xact_start AS duration,
    query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL
ORDER BY xact_start;
```

Check the timeout:

```sql
SHOW idle_in_transaction_session_timeout;
```

## 11. Interview Questions

1. What does idle in transaction mean?
2. What is the difference between idle and idle in transaction?
3. Why can idle transactions cause table bloat?
4. How does an open transaction affect connection pools?
5. What is the relationship between MVCC and VACUUM?
6. How can you identify idle transactions in PostgreSQL?
7. How does SQLAlchemy manage transaction boundaries?

## 12. Review Checklist

- [ ] Understand idle and idle in transaction.
- [ ] Understand why open transactions are dangerous.
- [ ] Understand the relationship with MVCC.
- [ ] Understand VACUUM's role.
- [ ] Monitor transactions using pg_stat_activity.
- [ ] Implement proper Session lifecycle management.
- [ ] Configure transaction-related timeouts.

## Related Topics

- Database Transactions
- Connection Pool
- Connection States
- MVCC
- PostgreSQL VACUUM
