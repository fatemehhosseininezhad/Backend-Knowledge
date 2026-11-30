
# N+1 Query Problem

## Status
🟡 In Progress

## 1. Definition

The N+1 Query Problem occurs when an application executes:

- One query to retrieve a collection of records.
- N additional queries to retrieve related data for each record.

As a result, retrieving N records may require N+1 database queries.

## 2. Why It Matters

Excessive database round trips increase:

- Network latency.
- Database workload.
- Connection usage.
- Request response time.
- Overall application resource consumption.

The problem becomes more noticeable when the number of records increases.

## 3. Practical Example

Consider two tables:

### users

| id | name |
|---|---|
| 1 | Ali |
| 2 | Sara |
| 3 | Reza |

### orders

| id | user_id | total |
|---|---|---|
| 101 | 1 | 200 |
| 102 | 2 | 300 |
| 103 | 3 | 150 |

The application wants to retrieve users and their orders.

## 4. How N+1 Happens

First query:

```sql
SELECT *
FROM users;
```

Then, for every user:

```sql
SELECT *
FROM orders
WHERE user_id = 1;
```

```sql
SELECT *
FROM orders
WHERE user_id = 2;
```

```sql
SELECT *
FROM orders
WHERE user_id = 3;
```

Total:

1 query + 3 queries = 4 queries.

For 100 users, this could become 101 queries.

## 5. ORM Example

Problematic SQLAlchemy code:

```python
users = db.scalars(select(User)).all()

for user in users:
    print(user.orders)
```

If the relationship is configured with lazy loading, accessing user.orders may execute an additional query for each user.

## 6. Solution: Eager Loading

Eager loading retrieves related data as part of the planned loading operation.

SQLAlchemy provides several loading strategies.

### 6.1 selectinload

```python
from sqlalchemy import select
from sqlalchemy.orm import selectinload

statement = select(User).options(
    selectinload(User.orders)
)

users = db.scalars(statement).all()
```

Typical behavior:

Query 1:

```sql
SELECT *
FROM users;
```

Query 2:

```sql
SELECT *
FROM orders
WHERE user_id IN (1, 2, 3);
```

Instead of one query per user, related records are loaded in a separate batched query.

For larger result sets, SQLAlchemy may split loading into batches.

### 6.2 joinedload

```python
from sqlalchemy import select
from sqlalchemy.orm import joinedload

statement = select(User).options(
    joinedload(User.orders)
)

users = db.scalars(statement).unique().all()
```

This strategy uses a JOIN to retrieve related data.

For collection relationships, joined rows may contain repeated parent data, which is why unique() is generally required when consuming ORM entities.

## 7. selectinload vs joinedload

| Feature | selectinload | joinedload |
|---|---|---|
| SQL strategy | Additional SELECT | JOIN |
| Number of queries | Usually multiple | Usually one |
| Parent row duplication | No | Possible |
| Large collections | Often suitable | Can become expensive |
| Simple many-to-one | Useful | Often efficient |

Neither strategy is universally better.

Choose based on relationship cardinality, data volume, and query execution cost.

## 8. Important Considerations

### Lazy Loading

Related data is loaded when the relationship is accessed.

It can be convenient, but may cause N+1 queries.

### Eager Loading

Related data is loaded according to an explicit loading strategy.

It reduces unexpected database round trips.

### Over-fetching

Loading every relationship eagerly can be inefficient.

Only load the data required by the current operation.

## 9. Debugging

Enable SQL logging:

```python
engine = create_engine(
    DATABASE_URL,
    echo=True
)
```

Look for repeated queries with similar SQL and different parameter values.

For production, use query monitoring and tracing to identify repeated database calls.

## 10. Common Problems

- Loading relationships inside loops.
- Serializing ORM objects without controlling relationship loading.
- Using eager loading for every relationship.
- Returning huge joined result sets.
- Forgetting pagination.

## 11. Interview Questions

1. What is the N+1 Query Problem?
2. Why does lazy loading cause N+1?
3. What is eager loading?
4. What is the difference between selectinload and joinedload?
5. Why can joinedload duplicate parent rows?
6. How do you identify N+1 queries?
7. Is eager loading always better?

## 12. Review Checklist

- [ ] Understand N+1.
- [ ] Understand lazy loading.
- [ ] Understand eager loading.
- [ ] Implement selectinload.
- [ ] Implement joinedload.
- [ ] Compare generated SQL.
- [ ] Understand over-fetching.

## Related Topics

- ORM and Query Builders
- Database Relationships
- Database Indexing
- Query Optimization
