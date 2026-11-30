
# Database Normalization

## Status
🟡 In Progress

## 1. Definition

Database Normalization is the process of organizing relational database tables to reduce unnecessary data duplication and prevent data anomalies.

Normalization divides data into related tables and defines relationships between them.

The goal is to improve data consistency and maintainability.

## 2. Why It Matters

Poor database design can introduce three major problems.

### Insertion Anomaly

A record cannot be inserted without providing unrelated information.

### Update Anomaly

The same information is stored in multiple places.

Updating one occurrence but not the others creates inconsistent data.

### Deletion Anomaly

Deleting one record unintentionally removes information that should have been preserved.

## 3. Example of an Unnormalized Table

Consider:

| order_id | customer_name | customer_phone | product |
|---|---|---|---|
| 1 | Ali | 09120000000 | Laptop |
| 2 | Ali | 09120000000 | Mouse |
| 3 | Sara | 09130000000 | Keyboard |

Customer information is duplicated.

If Ali changes his phone number, multiple rows must be updated.

This creates an update anomaly.

## 4. First Normal Form (1NF)

A table satisfies First Normal Form when:

- Each column contains atomic values according to the chosen relational model.
- Each row represents a record.
- There are no repeating groups or multivalued columns represented as individual cells.

Bad example:

| id | name | phone_numbers |
|---|---|---|
| 1 | Ali | 0912..., 0935... |

Better design:

| id | name |
|---|---|
| 1 | Ali |

Separate phone table:

| id | user_id | phone |
|---|---|---|
| 1 | 1 | 0912... |
| 2 | 1 | 0935... |

## 5. Second Normal Form (2NF)

A table must:

1. Satisfy 1NF.
2. Have no partial dependency of a non-prime attribute on a proper subset of any candidate key.

This matters especially when a candidate key consists of multiple columns.

Example:

```text
order_items
-----------
order_id
product_id
product_name
quantity
```

Suppose the primary key is:

```text
(order_id, product_id)
```

If product_name depends only on product_id, it is a partial dependency.

The product information should be stored separately.

Better design:

```text
products
--------
product_id
product_name

order_items
-----------
order_id
product_id
quantity
```

## 6. Third Normal Form (3NF)

A table must:

1. Satisfy 2NF.
2. Have no non-key attribute transitively dependent on a candidate key.

Example:

```text
employees
---------
employee_id
department_id
department_name
```

If:

```text
employee_id -> department_id
department_id -> department_name
```

Then department_name is transitively dependent on employee_id.

Better design:

```text
employees
---------
employee_id
department_id

departments
-----------
department_id
department_name
```

## 7. Boyce-Codd Normal Form (BCNF)

BCNF is a stronger form of 3NF.

A relation satisfies BCNF if every determinant is a superkey.

A determinant is an attribute or set of attributes that functionally determines another attribute.

BCNF addresses certain dependency anomalies that may remain in relations satisfying 3NF.

## 8. Functional Dependencies

A functional dependency describes a relationship between attributes.

Notation:

```text
A -> B
```

Means:

If two rows have the same value of A, they must have the same value of B.

Example:

```text
student_id -> student_name
```

A student ID determines the student's name.

Functional dependencies are fundamental to understanding normalization.

## 9. Denormalization

Denormalization intentionally introduces redundancy or precomputed data to improve certain read operations.

Examples:

- Storing a calculated total.
- Maintaining summary tables.
- Duplicating selected attributes for read-heavy workloads.

Advantages:

- Fewer joins in certain queries.
- Faster read operations in suitable workloads.
- Better reporting performance in some designs.

Disadvantages:

- More complex writes.
- Additional consistency requirements.
- More storage.
- Possible update anomalies.

Denormalization should be a deliberate performance decision.

## 10. Practical Example

A simple e-commerce database can be organized as:

```text
customers
---------
id
name
email

orders
------
id
customer_id
created_at

products
--------
id
name
price

order_items
-----------
id
order_id
product_id
quantity
unit_price
```

Relationships:

- One customer can have many orders.
- One order can have many order items.
- One product can appear in many order items.

Notice that unit_price is stored in order_items.

This is intentional: it preserves the historical price at the time of the order, even if the product price changes later.

## 11. Common Problems

### Over-normalization

Too many small tables can introduce unnecessary joins and complexity.

### Under-normalization

Duplicated data can create inconsistent records.

### Incorrect Functional Dependencies

Assuming an attribute uniquely determines another when it does not.

### Poor Historical Data Modeling

Using only the current product price for old orders instead of preserving the transaction-time price.

## 12. Interview Questions

1. What is database normalization?
2. Why do we normalize database tables?
3. What are insertion, update, and deletion anomalies?
4. What is 1NF?
5. What is 2NF?
6. What is 3NF?
7. What is BCNF?
8. What is a functional dependency?
9. What is partial dependency?
10. What is transitive dependency?
11. What is denormalization?
12. When should denormalization be used?

## 13. Review Checklist

- [ ] Understand normalization.
- [ ] Understand database anomalies.
- [ ] Understand functional dependencies.
- [ ] Understand 1NF.
- [ ] Understand 2NF.
- [ ] Understand 3NF.
- [ ] Understand BCNF.
- [ ] Understand denormalization.
- [ ] Design a normalized relational schema.
- [ ] Identify when denormalization is justified.

## Related Topics

- Database Schemas
- Database Relationships
- Primary Keys
- Foreign Keys
- Indexing
- Database Design
