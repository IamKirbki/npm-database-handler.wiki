# Table

High-level interface for database table operations without writing SQL.

```typescript
const usersTable = new Table('users');
const users = await usersTable.Records<User>({ 
  where: { status: 'active' },
  orderBy: 'created_at DESC',
  limit: 10
});
```

## Basic Usage

```typescript
// Create table instance
const usersTable = new Table('users');

// With named adapter
const analyticsTable = new Table('events', 'analytics');
```

## Fetching Records

### Records()

Fetch multiple records with optional filtering and ordering.

```typescript
// All records
const users = await usersTable.Records<User>();

// With filters
const activeUsers = await usersTable.Records<User>({
  where: { status: 'active' },
  orderBy: 'created_at DESC',
  limit: 10
});

// Complex conditions
const filtered = await usersTable.Records<User>({
  where: [
    { column: 'age', operator: '>', value: 18 },
    { column: 'status', operator: '=', value: 'active' }
  ]
});
```

### Record()

Fetch a single record.

```typescript
const user = await usersTable.Record<User>({ where: { id: 1 } });
```

### RecordsCount()

Count records matching criteria.

```typescript
const total = await usersTable.RecordsCount();
const activeCount = await usersTable.RecordsCount({ where: { status: 'active' } });
```

## Inserting Data

```typescript
// Single record
await usersTable.Insert({
  name: 'Alice',
  email: 'alice@example.com'
});

// Multiple records
await usersTable.Insert([
  { name: 'Bob', email: 'bob@example.com' },
  { name: 'Charlie', email: 'charlie@example.com' }
]);
```

## JOIN Operations

Perform JOIN queries with automatic result nesting.

```typescript
const results = await usersTable.Join<User>({
  fromTable: 'posts',
  joinType: 'INNER',
  on: 'users.id = posts.user_id',
  where: { 'posts.status': 'published' }
});

// Access joined data
results.forEach(record => {
  console.log(record.values.name);   // User name
  console.log(record.values.posts);  // Nested posts data
});
```

**Join types:** `INNER`, `LEFT`, `RIGHT`, `FULL`

## Common Patterns

**Pagination:**
```typescript
const pageSize = 20;
const page = 2;

const users = await usersTable.Records<User>({
  limit: pageSize,
  offset: (page - 1) * pageSize
});
```

**Search:**
```typescript
const results = await usersTable.Records<User>({
  where: [
    { column: 'name', operator: 'LIKE', value: '%John%' }
  ],
  orderBy: 'name ASC'
});
```

**Drop table:**
```typescript
await usersTable.Drop();
```
