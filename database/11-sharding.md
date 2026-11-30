
# Database Sharding

## Status
🟡 In Progress

## 1. Definition

Database Sharding is a horizontal partitioning technique in which data is distributed across multiple independent database instances called shards.

Each shard stores a subset of the overall dataset.

The application or a routing layer determines which shard contains the required data.

## 2. Why It Matters

As an application grows, a single database server may become a bottleneck.

Possible limitations include:

- Storage capacity.
- CPU resources.
- Memory.
- Disk I/O.
- Write throughput.
- Network throughput.

Sharding distributes data and workload across multiple database servers.

## 3. Horizontal vs Vertical Scaling

### Vertical Scaling

Increasing the resources of a single database server.

Examples:

- More CPU.
- More RAM.
- Faster storage.

Advantages:

- Simpler architecture.
- Fewer distributed-system concerns.

Limitations:

- Hardware limits.
- Increasing infrastructure cost.
- A single primary database may remain a bottleneck.

### Horizontal Scaling

Adding more database servers and distributing workload across them.

Sharding is one approach to horizontal database scaling.

## 4. How Sharding Works

Imagine a users table containing 30 million users.

Instead of storing all users on one database server, we distribute them.

```text
                 Application
                      |
                Shard Router
                      |
          +-----------+-----------+
          |           |           |
       Shard 1     Shard 2     Shard 3
       Users       Users       Users
       1-10M       10-20M      20-30M
```

Each shard stores a subset of users.

This example uses ranges to illustrate distribution.

## 5. Shard Key

A Shard Key is the attribute used to determine where a record is stored.

Examples:

- user_id
- tenant_id
- region_id
- customer_id

Choosing a shard key is one of the most important design decisions.

A good shard key should:

- Distribute data relatively evenly.
- Avoid excessive write concentration.
- Match common query patterns.
- Minimize cross-shard operations.

## 6. Sharding Strategies

### 6.1 Range-Based Sharding

Records are assigned according to value ranges.

Example:

```text
Shard 1: user_id 1 - 100000
Shard 2: user_id 100001 - 200000
Shard 3: user_id 200001 - 300000
```

Advantages:

- Simple routing.
- Range queries can be efficient when aligned with shard boundaries.

Disadvantages:

- Uneven distribution.
- Hotspots when new data is concentrated in one range.

### 6.2 Hash-Based Sharding

A hash function determines the destination shard.

Conceptually:

```python
shard_id = hash(user_id) % number_of_shards
```

Example:

```text
user_id 101 -> Shard 2
user_id 102 -> Shard 1
user_id 103 -> Shard 3
```

Advantages:

- Can distribute records more evenly.
- Reduces sequential range hotspots.

Disadvantages:

- Range queries may require accessing multiple shards.
- Changing the shard count can require data redistribution.

The modulo example is a simplified illustration, not necessarily a production routing algorithm.

### 6.3 Directory-Based Sharding

A lookup service or mapping table determines which shard stores each record.

Example:

```text
user_id -> shard_id

101 -> Shard A
102 -> Shard C
103 -> Shard B
```

Advantages:

- Flexible mapping.
- Easier custom distribution.

Disadvantages:

- Requires maintaining the directory.
- Directory availability and performance become important.

## 7. Sharding vs Partitioning

These concepts are related but not identical.

### Partitioning

Divides a table into smaller logical or physical parts.

In PostgreSQL, table partitioning can keep partitions within the same database instance.

Example:

```sql
CREATE TABLE orders (
    id BIGINT,
    created_at DATE,
    total NUMERIC
)
PARTITION BY RANGE (created_at);
```

### Sharding

Distributes data across separate database instances or nodes.

Conceptually:

```text
Partitioning:
One Database
    |
    +-- Partition 1
    +-- Partition 2
    +-- Partition 3

Sharding:
Database Node 1
Database Node 2
Database Node 3
```

Partitioning does not automatically mean sharding.

## 8. Replication vs Sharding

These are different techniques.

### Replication

Copies data across multiple database instances.

Common purposes:

- High availability.
- Disaster recovery.
- Read scaling.

### Sharding

Distributes different subsets of data across multiple instances.

Common purpose:

- Distributing storage and workload.

A distributed database architecture may use both replication and sharding.

## 9. Challenges of Sharding

### Cross-Shard Queries

A query may need data from multiple shards.

This increases complexity and network communication.

### Distributed Transactions

A transaction involving multiple shards may require coordination across database instances.

This introduces additional failure and consistency considerations.

### Rebalancing

When a shard becomes overloaded, data may need to be moved.

### Hotspots

A poor shard key can concentrate requests on one shard.

### Global Uniqueness

Maintaining globally unique identifiers across shards requires an appropriate ID-generation strategy.

### Joins

Joining data stored on different shards is more complicated than joining tables inside one database.

## 10. Practical Example

Imagine a multi-tenant SaaS application.

Each tenant has its own data.

A possible sharding strategy:

```text
tenant_id % 3

0 -> Shard A
1 -> Shard B
2 -> Shard C
```

When a request arrives:

1. Application receives tenant_id.
2. Shard router calculates the destination.
3. Application obtains a connection to that shard.
4. Query executes on the selected database.
5. Results return to the application.

The application must consistently use the same routing strategy for related data.

## 11. When Should You Use Sharding?

Sharding is not the first solution to every database performance problem.

Before sharding, consider:

- Query optimization.
- Proper indexing.
- Connection pooling.
- Caching.
- Vertical scaling.
- Read replicas.
- Table partitioning.

Sharding introduces significant operational and application complexity.

It is generally considered when other optimization strategies are insufficient for the workload and scaling requirements.

## 12. Common Problems

- Choosing a poor shard key.
- Uneven data distribution.
- Hot shards.
- Expensive cross-shard queries.
- Complex migrations.
- Distributed transaction failures.
- Inconsistent shard routing.

## 13. Interview Questions

1. What is database sharding?
2. What is the difference between vertical and horizontal scaling?
3. What is a shard key?
4. What are range-based and hash-based sharding?
5. What is directory-based sharding?
6. What is the difference between sharding and partitioning?
7. What is the difference between replication and sharding?
8. What is a hotspot?
9. What is cross-shard querying?
10. Why is rebalancing difficult?
11. When should an application use sharding?

## 14. Review Checklist

- [ ] Understand horizontal scaling.
- [ ] Understand vertical scaling.
- [ ] Understand shard keys.
- [ ] Understand range-based sharding.
- [ ] Understand hash-based sharding.
- [ ] Understand directory-based sharding.
- [ ] Understand partitioning vs sharding.
- [ ] Understand replication vs sharding.
- [ ] Understand cross-shard queries.
- [ ] Understand rebalancing.
- [ ] Understand sharding trade-offs.

## Related Topics

- Database Indexing
- Database Partitioning
- Replication
- Distributed Systems
- Database Transactions
- Consistency Models
