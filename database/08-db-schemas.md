
# Database Schemas

## Status
🟡 In Progress

## 1. Definition

A Database Schema is a logical namespace inside a database that organizes database objects.

A schema can contain:

- Tables
- Views
- Indexes
- Sequences
- Functions
- Procedures
- Types

A schema helps organize database objects and control access to them.

## 2. Database vs Schema vs Table

These concepts represent different levels of database organization.

### Database

A database is an environment containing database objects and data.

### Schema

A schema is a namespace inside a database that organizes related objects.

### Table

A table stores structured records in rows and columns.

Conceptually:

```text
Database
    |
    +-- Schema A
    |      |
    |      +-- users
    |      +-- orders
    |      +-- products
    |
    +-- Schema B
           |
           +-- logs
           +-- events
```

## 3. PostgreSQL Architecture

In PostgreSQL, the hierarchy is:

```text
PostgreSQL Server
       |
       +-- Database 1
       |      |
       |      +-- Schema public
       |      |      |
       |      |      +-- users
       |      |      +-- orders
       |      |
       |      +-- Schema accounting
       |             |
       |             +-- invoices
       |
       +-- Database 2
```

A PostgreSQL connection connects to one database at a time.

Schemas provide namespaces inside that database.

## 4. The Public Schema

PostgreSQL creates a schema named public in a newly created database.

Example:

```sql
CREATE TABLE public.users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);
```

The table belongs to the public schema.

If the search_path includes public, this may also work:

```sql
SELECT * FROM users;
```

## 5. Search Path

PostgreSQL uses search_path to determine which schemas are searched when an object is referenced without a schema name.

Check it:

```sql
SHOW search_path;
```

Example:

```sql
SET search_path TO accounting, public;
```

Now PostgreSQL searches accounting before public for unqualified object names.

Schema qualification avoids ambiguity:

```sql
SELECT *
FROM accounting.invoices;
```

## 6. Creating Schemas

```sql
CREATE SCHEMA accounting;
```

Create a table inside it:

```sql
CREATE TABLE accounting.invoices (
    id BIGSERIAL PRIMARY KEY,
    amount NUMERIC(12, 2)
);
```

## 7. Schema Permissions

Schemas have their own permissions.

For example:

```sql
GRANT USAGE ON SCHEMA accounting TO app_user;
```

USAGE allows the role to resolve objects in the schema, subject to permissions on those objects.

To allow table access:

```sql
GRANT SELECT, INSERT, UPDATE
ON ALL TABLES IN SCHEMA accounting
TO app_user;
```

Schema access and table access are separate permission concerns.

## 8. Database Catalogs

PostgreSQL stores metadata about database objects in system catalogs.

Examples:

### pg_namespace

Contains schema information.

```sql
SELECT oid, nspname
FROM pg_namespace;
```

### pg_class

Contains metadata about relations, including tables, indexes, views, and other relation-like objects.

```sql
SELECT relname, relkind
FROM pg_class;
```

### pg_attribute

Contains column metadata.

```sql
SELECT
    attrelid,
    attname,
    atttypid
FROM pg_attribute
WHERE attnum > 0
AND NOT attisdropped;
```

These catalogs allow PostgreSQL to understand the structure of the database.

## 9. Practical Schema Design

A larger application may organize objects like this:

```text
application_db
    |
    +-- auth
    |     +-- users
    |     +-- roles
    |
    +-- commerce
    |     +-- orders
    |     +-- products
    |
    +-- analytics
          +-- events
          +-- reports
```

This can improve organization and access management.

However, creating a schema for every small feature is not always necessary.

## 10. PostgreSQL vs Oracle

Schema terminology differs between database systems.

### PostgreSQL

A database can contain multiple schemas.

A schema is a namespace inside a database.

### Oracle

A schema is associated with a database user.

Objects owned by a user belong to that user's schema.

This distinction is important when working with both PostgreSQL and Oracle.

## 11. Common Problems

### Search Path Conflicts

Two schemas may contain objects with the same name.

### Permission Errors

A user may have access to a table but lack USAGE on its schema.

### Incorrect Object References

An unqualified table name may resolve to an unexpected schema.

### Schema Migration Problems

Moving tables between schemas can affect permissions, dependencies, and application queries.

## 12. Interview Questions

1. What is a database schema?
2. What is the difference between a database and a schema?
3. What is the public schema in PostgreSQL?
4. What is search_path?
5. What is pg_namespace?
6. What is pg_class?
7. How are PostgreSQL schemas different from Oracle schemas?
8. What is the difference between schema permissions and table permissions?

## 13. Review Checklist

- [ ] Understand Database vs Schema vs Table.
- [ ] Understand PostgreSQL namespaces.
- [ ] Understand public schema.
- [ ] Understand search_path.
- [ ] Create and manage schemas.
- [ ] Understand schema permissions.
- [ ] Explore pg_namespace.
- [ ] Explore pg_class.
- [ ] Understand PostgreSQL vs Oracle schema concepts.

## Related Topics

- Database Catalogs
- PostgreSQL Storage
- Indexing
- Normalization
- Database Permissions
