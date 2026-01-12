# Table Class

The `Table` class provides a high-level interface for common database table operations. It abstracts away SQL syntax by offering methods for fetching records, inserting data, performing joins, and managing table metadata. This class is ideal when you don't want to write raw SQL but still need direct table access without the full ORM features of Models.

## Constructor

```typescript
const table = new Table(tableName: string, customAdapter?: string);
```

**Parameters:**
| Parameter | Type | Description | Optional? |
|-----------|------|-------------|-----------|
| `tableName` | `string` | The name of the database table | No |
| `customAdapter` | `string` | The name of the database adapter to use (uses default if not specified) | Yes |

**Example:**
```typescript
import { Table } from '@kirbkis/database-handler-core';

// Using default adapter
const usersTable = new Table('users');

// Using a specific adapter
const postsTable = new Table('posts', 'secondary');
```

---

## Methods

### TableColumnInformation()

Returns raw column information from the database schema.

**Returns:** `Promise<TableColumnInfo[]>`

**Example:**
```typescript
const columns = await usersTable.TableColumnInformation();
console.log(columns);
// Output: [{ name: 'id', type: 'INTEGER', notnull: 1, pk: 1, dflt_value: null }, ...]
```

---

### ReadableTableColumnInformation()

Returns formatted, human-readable column information.

**Returns:** `Promise<ReadableTableColumnInfo[]>`

**Example:**
```typescript
const columns = await usersTable.ReadableTableColumnInformation();
console.log(columns);
// Output: [
//   { 
//     name: 'id', 
//     type: 'INTEGER', 
//     nullable: false, 
//     isPrimaryKey: true, 
//     defaultValue: null 
//   },
//   ...
// ]
```

---

### Records()

Fetches multiple records from the table with optional filtering, ordering, and pagination.

**Parameters:**
| Parameter | Type | Description | Optional? |
|-----------|------|-------------|-----------|
| `options` | `DefaultQueryOptions & QueryOptions` | Query configuration object | Yes |

**Query Options:**
| Option | Type | Description |
|--------|------|-------------|
| `select` | `string` | Columns to select (default: all columns) |
| `where` | `DefaultQueryOptions & QueryOptions` | Filter conditions |
| `orderBy` | `string` | Columns to order by |
| `limit` | `number` | Maximum number of records to return |
| `offset` | `number` | Number of records to skip |

**Returns:** `Promise<Record<Type>[]>`

**Examples:**

**Fetch all records:**
```typescript
const allUsers = await usersTable.Records();
```

**Fetch with filtering:**
```typescript
const adults = await usersTable.Records({
    where: { age: 18 }
});
```

**Fetch with multiple conditions:**
```typescript
const results = await usersTable.Records({
    select: 'id, name, email',
    where: { status: 'active', role: 'admin' },
    orderBy: 'name, created_at',
    limit: 10,
    offset: 20
});
```

---

### Record()

Fetches a single record from the table. Internally calls `Records()` with a `limit: 1`.

**Parameters:**
| Parameter | Type | Description | Optional? |
|-----------|------|-------------|-----------|
| `options` | `DefaultQueryOptions & QueryOptions` | Query configuration object | Yes |

**Returns:** `Promise<Record<Type> | undefined>`

**Examples:**

**Fetch first record:**
```typescript
const user = await usersTable.Record();
```

**Fetch with filtering:**
```typescript
const admin = await usersTable.Record({
    where: { email: 'admin@example.com' }
});
```

**Fetch specific columns:**
```typescript
const user = await usersTable.Record({
    select: 'id, name',
    where: { id: 1 }
});
```

---

### RecordsCount()

Returns the total count of records in the table.

**Returns:** `Promise<number>`

**Example:**
```typescript
const totalUsers = await usersTable.RecordsCount();
console.log(`Total users: ${totalUsers}`);
```

---

### Insert()

Inserts a new record into the table.

**Parameters:**
| Parameter | Type | Description | Optional? |
|-----------|------|-------------|-----------|
| `values` | `Type` | Key-value pairs representing the record data | No |

**Returns:** `Promise<Record<Type> | undefined>`

**Example:**
```typescript
const newUser = await usersTable.Insert({
    name: 'John Doe',
    email: 'john@example.com',
    age: 30
});

console.log('Inserted user:', newUser.values);
```

---

### Join()

Performs JOIN operations with other tables. The results automatically split joined data into separate objects for each table.

**Parameters:**
| Parameter | Type | Description | Optional? |
|-----------|------|-------------|-----------|
| `Joins` | `Join \| Join[]` | Join configuration(s) | No |
| `options` | `DefaultQueryOptions & QueryOptions` | Query configuration object | Yes |

**Join Configuration:**
| Property | Type | Description |
|----------|------|-------------|
| `fromTable` | `string` | The table to join |
| `type` | `'INNER' \| 'LEFT' \| 'RIGHT'` | Type of join |
| `on` | `object` | Join conditions |

**Returns:** `Promise<Record<Type>[]>`

**Examples:**

**Simple JOIN:**
```typescript
const usersWithPosts = await usersTable.Join({
    fromTable: 'posts',
    type: 'LEFT',
    on: { 'user_id': 'id' }
});

// Result structure:
// [
//   {
//     id: 1,
//     name: 'John',
//     posts: { id: 1, title: 'First Post', user_id: 1 }
//   },
//   ...
// ]
```

**Multiple JOINs with filtering:**
```typescript
const results = await usersTable.Join(
    [
        {
            fromTable: 'posts',
            type: 'LEFT',
            on: { 'user_id': 'id' }
        },
        {
            fromTable: 'comments',
            type: 'LEFT',
            on: { 'post_id': 'id' }
        }
    ],
    {
        where: { 'users.status': 'active' },
        orderBy: 'users.created_at',
        limit: 50
    }
);
```

---

### Drop()

Drops the table from the database. **Use with caution** - this permanently deletes the table and all its data.

**Returns:** `Promise<void>`

**Example:**
```typescript
await usersTable.Drop();
console.log('Table dropped successfully');
```

---

## Complete Usage Example

```typescript
import { Table } from '@kirbkis/database-handler-core';

// Create a table instance
const usersTable = new Table('users');

// Get table information
const columns = await usersTable.ReadableTableColumnInformation();
console.log('Table columns:', columns);

// Insert a new user
const newUser = await usersTable.Insert({
    name: 'Jane Doe',
    email: 'jane@example.com',
    age: 25,
    status: 'active'
});

// Fetch active users
const activeUsers = await usersTable.Records({
    where: { status: 'active' },
    orderBy: 'name',
    limit: 10
});

// Fetch a specific user
const user = await usersTable.Record({
    where: { email: 'jane@example.com' }
});

// Get total count
const totalUsers = await usersTable.RecordsCount();

// Join with posts table
const usersWithPosts = await usersTable.Join({
    fromTable: 'posts',
    type: 'LEFT',
    on: { 'user_id': 'id' }
}, {
    where: { 'users.status': 'active' }
});

console.log('Users with posts:', usersWithPosts);
```

---

## Notes

- All query operations support parameterized queries to prevent SQL injection
- The `where` parameter accepts key-value pairs or objects containing operators, which are then automatically transformed into SQL WHERE clause conditions
- JOIN operations automatically organize results by table, making it easy to work with related data
- Use `select` option to fetch only the columns you need for better performance
- The `Record()` method is a convenience wrapper around `Records()` with `limit: 1`

