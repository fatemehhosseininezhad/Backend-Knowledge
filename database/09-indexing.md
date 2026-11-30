
# Database Indexing

## Status
🟡 In Progress

## 1. Definition

A Database Index is a data structure that helps the database find rows more efficiently without scanning the entire table.

An index stores searchable key values and references to corresponding table rows or data locations.

Indexes are primarily used to improve query performance.

## 2. Why It Matters

Consider a table containing 10 million users.

```sql
SELECT *
FROM users
WHERE email = 'user@example.com';
```

Without a suitable index, the database may need to inspect a large number of rows.

With an appropriate index, it can locate matching entries more efficiently.

The actual execution strategy is selected by the query planner.

## 3. How an Index Works

Conceptually, an index contains:

```text
Indexed Key          Row Reference

alice@example.com    -> Row A
bob@example.com      -> Row B
sara@example.com     -> Row C
```

The database searches the index and uses the result to locate the corresponding table row.

This is a conceptual representation, not the exact physical layout of every index type.

## 4. B-Tree Index

B-Tree is PostgreSQL's default index method.

It is suitable for:

- Equality comparisons.
- Range queries.
- Sorting.
- Ordered comparisons.
- Prefix matching under suitable conditions.

Example:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Query:

```sql
SELECT *
FROM users
WHERE email = 'user@example.com';
```

The planner may choose an Index Scan or another suitable plan.

## 5. B-Tree Structure

A B-Tree index is organized in multiple levels.

Conceptually:

```text
              Root Page
             /         \
       Internal Page  Internal Page
          /   \           /   \
       Leaf  Leaf       Leaf  Leaf
```

The root and internal pages guide the search toward the appropriate leaf page.

Leaf pages contain index entries and references used to locate table data.

This structure reduces the amount of data that must be examined compared with scanning every entry.

## 6. Common Index Types in PostgreSQL

### B-Tree

Default index type.

Suitable for equality and range comparisons.

### Hash

Designed for equality comparisons.

It does not provide the ordered behavior of B-Tree indexes.

### GIN

Generalized Inverted Index.

Useful for:

- Arrays.
- JSONB containment queries.
- Full-text search.

### GiST

Generalized Search Tree.

Useful for specialized search operations, including geometric and spatial workloads.

### BRIN

Block Range Index.

Useful for very large tables where values correlate with physical row order.

It stores summaries for ranges of table blocks.

## 7. Creating Indexes

Single-column index:

```sql
CREATE INDEX idx_users_email
ON users(email);
```

Composite index:

```sql
CREATE INDEX idx_orders_user_created
ON orders(user_id, created_at);
```

Unique index:

```sql
CREATE UNIQUE INDEX idx_users_email_unique
ON users(email);
```

A UNIQUE constraint also creates a unique index automatically in PostgreSQL.

Partial index:

```sql
CREATE INDEX idx_active_users
ON users(email)
WHERE active = true;
```

The partial index contains only rows satisfying the specified predicate.

## 8. Composite Indexes

A composite index contains multiple columns.

Example:

```sql
CREATE INDEX idx_orders_user_status
ON orders(user_id, status);
```

This index is especially useful for queries filtering by the leading column:

```sql
SELECT *
FROM orders
WHERE user_id = 10;
```

It can also help with:

```sql
SELECT *
FROM orders
WHERE user_id = 10
AND status = 'pending';
```

However, it is generally less useful for a query filtering only on status.

This is related to the leftmost-prefix behavior of B-Tree indexes.

## 9. Index Scan vs Sequential Scan

### Sequential Scan

The database scans table pages and examines rows.

It may be efficient when:

- The table is small.
- A large percentage of rows is required.
- Sequential access is cheaper than index access.

### Index Scan

The database uses an index to locate matching rows.

It may be efficient when:

- A small percentage of rows is required.
- A suitable index exists.
- The cost of accessing matching table rows is acceptable.

### Index Only Scan

The database can retrieve required values from the index without needing to access the table for every row, when the index contains the required columns and visibility information allows it.

## 10. Index Costs

Indexes are not free.

They introduce:

- Additional disk storage.
- Extra work during INSERT.
- Extra work during DELETE.
- Extra work during UPDATE when indexed values or index-relevant row versions change.
- Maintenance overhead.

Too many indexes can reduce write performance.

## 11. Query Analysis

PostgreSQL provides:

```sql
EXPLAIN
SELECT *
FROM users
WHERE email = 'user@example.com';
```

For actual execution statistics:

```sql
EXPLAIN ANALYZE
SELECT *
FROM users
WHERE email = 'user@example.com';
```

EXPLAIN ANALYZE actually executes the query.

Be careful when using it with queries that modify data.

Important fields include:

- Scan type.
- Estimated rows.
- Actual rows.
- Execution time.
- Planning time.
- Index conditions.
- Filter conditions.

## 12. Index Statistics

PostgreSQL exposes index statistics through:

```sql
SELECT
    indexrelname,
    idx_scan,
    idx_tup_read,
    idx_tup_fetch
FROM pg_stat_user_indexes;
```

These statistics help investigate index usage.

Statistics are cumulative within their tracking period and may be reset.

A low scan count does not automatically mean an index should be removed.

## 13. Common Problems

### Missing Index

Frequently executed queries perform expensive sequential scans.

### Over-indexing

Too many indexes increase write overhead.

### Incorrect Composite Index Order

The index columns do not match common filtering and ordering patterns.

### Unused Indexes

Indexes consume storage and maintenance resources without providing meaningful benefits.

### Non-sargable Conditions

Applying certain functions or transformations to indexed columns may prevent ordinary index usage.

Example:

```sql
SELECT *
FROM users
WHERE LOWER(email) = 'user@example.com';
```

An ordinary index on email may not support this condition efficiently.

An expression index can help:

```sql
CREATE INDEX idx_users_lower_email
ON users(LOWER(email));
```

## 14. Interview Questions

1. What is a database index?
2. How does a B-Tree index work?
3. Why are indexes useful?
4. What are the costs of indexes?
5. What is a composite index?
6. What is the leftmost-prefix principle?
7. What is the difference between Index Scan and Sequential Scan?
8. What is an Index Only Scan?
9. What is the difference between GIN and GiST?
10. How do you analyze query performance in PostgreSQL?

## 15. Review Checklist

- [ ] Understand index structure.
- [ ] Understand B-Tree.
- [ ] Understand index types.
- [ ] Create single-column indexes.
- [ ] Create composite indexes.
- [ ] Understand partial indexes.
- [ ] Understand Index Scan.
- [ ] Understand Sequential Scan.
- [ ] Understand Index Only Scan.
- [ ] Use EXPLAIN ANALYZE.
- [ ] Understand index maintenance costs.

## Related Topics

- Query Optimization
- Database Schemas
- Normalization
- PostgreSQL Storage
- Query Execution
