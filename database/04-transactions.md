
# Database Transactions

## Status
🟡 In Progress

## 1. Definition

A Database Transaction is a logical unit of work that consists of one or more database operations.

A transaction ensures that a group of operations is treated as a single unit.

Either all operations succeed, or none of them are permanently applied.

## 2. Why It Matters

Without transactions, partial updates can leave the database in an inconsistent state.

For example, consider transferring money between two bank accounts:

1. Subtract $100 from Account A.
2. Add $100 to Account B.

If the application crashes after step 1, money is lost.

A transaction guarantees that both operations succeed or both are rolled back.

## 3. ACID Properties

Transactions are commonly described through four properties.

### Atomicity

All operations succeed or none of them are applied.

### Consistency

A transaction must preserve database constraints and rules.

For example, an account balance must not violate a defined constraint.

### Isolation

Concurrent transactions should not interfere with each other in ways that violate the configured isolation guarantees.

### Durability

Once a transaction is committed, its changes survive failures according to the database's durability guarantees.

## 4. Transaction Lifecycle

A typical transaction follows this lifecycle:

1. Begin
2. Execute SQL statements
3. Validate operations
4. Commit or Rollback

### COMMIT

Makes the transaction's changes permanent.

### ROLLBACK

Cancels the transaction's uncommitted changes.

## 5. How It Works

Consider the following SQL example:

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

If an error occurs before COMMIT:

```sql
ROLLBACK;
```

The database discards the transaction's uncommitted changes.

## 6. Transactions in PostgreSQL

PostgreSQL uses MVCC (Multi-Version Concurrency Control).

MVCC allows transactions to work with different versions of rows.

Instead of making every reader wait for a writer, PostgreSQL can provide readers with an appropriate row version based on their transaction snapshot.

PostgreSQL also uses locks to coordinate conflicting operations.

MVCC does not mean that PostgreSQL never uses locks.

## 7. Isolation Levels

Isolation levels define how much one transaction can observe the effects of other concurrent transactions.

Common isolation levels:

### Read Uncommitted

Allows dirty reads in database systems that implement this behavior.

PostgreSQL treats READ UNCOMMITTED as READ COMMITTED.

### Read Committed

Each statement sees data committed before that statement began.

This is PostgreSQL's default isolation level.

### Repeatable Read

A transaction works with a consistent snapshot established by its first non-transaction-control statement.

In PostgreSQL, this prevents non-repeatable reads and phantom reads through its MVCC implementation, although serialization anomalies can still occur.

### Serializable

Provides the strongest standard isolation guarantee.

Concurrent transactions behave as if they had executed in some serial order.

PostgreSQL may abort transactions when it detects serialization conflicts. The application must retry those transactions.

## 8. Practical Example: SQLAlchemy

```python
from sqlalchemy.orm import Session

def transfer_money(
    db: Session,
    source_id: int,
    destination_id: int,
    amount: float
):
    try:
        source = db.get(Account, source_id)
        destination = db.get(Account, destination_id)

        if source is None or destination is None:
            raise ValueError("Account not found")

        if source.balance < amount:
            raise ValueError("Insufficient balance")

        source.balance -= amount
        destination.balance += amount

        db.commit()

    except Exception:
        db.rollback()
        raise
```

The two balance updates belong to one transaction.

If an exception occurs before commit, rollback cancels the pending changes.

Note: This simplified example does not yet solve every concurrent withdrawal problem. Production implementations may need row-level locking or atomic SQL updates.

## 9. Common Problems

### Long-running Transactions

Transactions that remain open for a long time can hold locks and retain old row versions.

### Deadlocks

Two transactions may wait for locks held by each other.

The database detects deadlocks and aborts one transaction.

### Missing Rollback

After a failed transaction, the application may try to execute more queries without rolling back.

In SQLAlchemy, the session generally needs rollback before it can continue using the failed transaction.

### Transaction Too Large

Putting too many unrelated operations in one transaction increases lock duration and resource consumption.

## 10. Debugging

Useful PostgreSQL query:

```sql
SELECT
    pid,
    state,
    xact_start,
    query
FROM pg_stat_activity
WHERE xact_start IS NOT NULL;
```

This helps identify active transactions and their duration.

## 11. Interview Questions

1. What is a database transaction?
2. Explain ACID properties.
3. What is the difference between COMMIT and ROLLBACK?
4. What is MVCC?
5. What are transaction isolation levels?
6. What is a dirty read?
7. What is a deadlock?
8. Why might a transaction need to be retried?
9. What happens when a database connection is lost during a transaction?

## 12. Review Checklist

- [ ] Understand transaction lifecycle.
- [ ] Understand ACID.
- [ ] Understand COMMIT and ROLLBACK.
- [ ] Understand MVCC.
- [ ] Understand isolation levels.
- [ ] Understand deadlocks.
- [ ] Implement transactions using SQLAlchemy.
- [ ] Understand transaction failure handling.

## Related Topics

- Connection Pool
- Connection States
- Idle in Transaction
- Database Locks
- MVCC
- ORM Query Builders
