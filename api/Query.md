# Query

Execute raw SQL queries with parameter binding and automatic result mapping.

> **Note:** Use `@paramName` for parameter placeholders. Works with both PostgreSQL and SQLite adapters.

## Basic Usage

```typescript
const query = new Query({ 
  tableName: 'users', 
  query: 'SELECT * FROM users WHERE age > @age', 
  parameters: { age: 25 } 
});

const users = await query.All<User>();
```

## Constructor Options

| Parameter | Type | Description |
|-----------|------|-------------|
| `tableName` | string | Table name for this query |
| `query` | string | SQL query with `@param` placeholders |
| `parameters` | object | Parameter values (optional) |
| `adapterName` | string | Named adapter to use (optional) |

## Execution Methods

### All()

Returns all matching rows as Record objects.

```typescript
const users = await query.All<User>();
```

### Get()

Returns the first matching row or undefined.

```typescript
const user = await query.Get<User>();
```

### Run()

Executes INSERT, UPDATE, or DELETE queries.

```typescript
await query.Run();
```

### Count()

Returns the count result from COUNT queries.

```typescript
const count = await query.Count();
```

## Common Patterns

**Search with LIKE:**
```typescript
new Query({ 
  tableName: 'users',
  query: 'SELECT * FROM users WHERE name LIKE @pattern',
  parameters: { pattern: '%John%' }
});
```

**UPDATE with conditions:**
```typescript
new Query({ 
  tableName: 'users',
  query: 'UPDATE users SET status = @status WHERE id = @id',
  parameters: { status: 'active', id: 1 }
});
```

**JOIN tables:**
```typescript
new Query({ 
  tableName: 'users',
  query: `SELECT users.*, orders.total 
          FROM users 
          INNER JOIN orders ON users.id = orders.user_id 
          WHERE orders.status = @status`,
  parameters: { status: 'completed' }
});
```

**Using named adapter:**
```typescript
new Query({ 
  tableName: 'events',
  query: 'SELECT * FROM events WHERE date > @date',
  parameters: { date: '2024-01-01' },
  adapterName: 'analytics'
});
```

**Advanced: Using QueryParameters array format:**
```typescript
// This format is used internally by Table methods and QueryStatementBuilder
// Useful when you need explicit operators beyond simple equality checks
new Query({ 
  tableName: 'users',
  query: 'SELECT * FROM users WHERE age > @age AND name LIKE @name',
  parameters: [
    { column: 'age', operator: '>', value: 18 },
    { column: 'name', operator: 'LIKE', value: '%John%' }
  ]
});

// Supported operators: '=', '!=', '<', '<=', '>', '>=', 'LIKE', 'IN', 'NOT IN'
```
