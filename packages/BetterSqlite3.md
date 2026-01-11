# @kirbkis/database-handler-bettersqlite3

Better-sqlite3 adapter for Kirbkis Database Handler.

## Installation

```bash
npm install @iamkirbki/database-handler-core @iamkirbki/database-handler-bettersqlite3
```

## Quick Start

```typescript
import { BetterSqlite3Adapter } from '@iamkirbki/database-handler-bettersqlite3';
import { Container, Table } from '@iamkirbki/database-handler-core';

const db = new BetterSqlite3Adapter('./database.db');
Container.getInstance().registerAdapter('default', db, true);

// Create tables using schema builder
import { BetterSqlite3SchemaBuilder } from '@iamkirbki/database-handler-bettersqlite3';
const schema = new BetterSqlite3SchemaBuilder(db);

await schema.createTable('users', (table) => {
    table.integer('id').primaryKey().increments();
    table.string('name', 100);
    table.string('email', 100).unique();
    table.timestamps();
});

const usersTable = new Table('users');
const users = await usersTable.Records<User>();
```

## Constructor

```typescript
const db = new BetterSqlite3Adapter(database?: string | Database);
```

**Parameters:**
- `database` (optional): Path to SQLite file or better-sqlite3 Database instance

## Schema Builder

```typescript
import { BetterSqlite3SchemaBuilder } from '@iamkirbki/database-handler-bettersqlite3';

const schema = new BetterSqlite3SchemaBuilder(db);

await schema.createTable('posts', (table) => {
    table.integer('id').primaryKey().increments();
    table.string('title', 200);      // VARCHAR(200)
    table.text('content');           // TEXT
    table.uuid('uuid');              // UUID (text-based)
    table.integer('views');          // INTEGER
    table.decimal('price', 10, 2);   // DECIMAL(10,2)
    table.boolean('is_active');      // BOOLEAN
    table.json('metadata');          // TEXT (JSON as string)
    table.timestamp('created_at');   // DATETIME
    
    // Constraints
    table.string('email').unique();
    table.string('bio').nullable();
    table.integer('status').defaultTo(1);
    table.integer('user_id').foreignKey('users', 'id');
    
    table.timestamps();              // created_at, updated_at
    table.softDeletes();            // deleted_at
});
```

## Data Types

| Method | SQLite | Notes |
|--------|--------|-------|
| `string()` | VARCHAR | Optional length |
| `text()` | TEXT | Large text |
| `integer()` | INTEGER | Whole numbers |
| `decimal()` | DECIMAL | Precise decimals |
| `boolean()` | BOOLEAN | True/false |
| `json()` | TEXT | JSON string |
| `timestamp()` | DATETIME | Date and time |

## Examples

### In-Memory Database

```typescript
const db = new BetterSqlite3Adapter(':memory:');
Container.getInstance().registerAdapter('default', db, true);
```

### File-Based Database

```typescript
const db = new BetterSqlite3Adapter('./data/app.db');
Container.getInstance().registerAdapter('default', db, true);
```

### Multiple Databases

```typescript
const mainDb = new BetterSqlite3Adapter('./main.db');
const analyticsDb = new BetterSqlite3Adapter('./analytics.db');

Container.getInstance().registerAdapter('main', mainDb, true);
Container.getInstance().registerAdapter('analytics', analyticsDb);

const table = new Table('events', 'analytics');
```

### WAL Mode

```typescript
import Database from 'better-sqlite3';

const sqlite = new Database('./app.db');
sqlite.pragma('journal_mode = WAL');

const db = new BetterSqlite3Adapter(sqlite);
```

## Documentation

- [Core](https://github.com/IamKirbki/npm-database-handler/wiki/Core) - Core package documentation
- [Query](https://github.com/IamKirbki/npm-database-handler/wiki/Query) - Raw SQL queries
- [Table](https://github.com/IamKirbki/npm-database-handler/wiki/Table) - Table operations
- [Record](https://github.com/IamKirbki/npm-database-handler/wiki/Record) - Row operations

## License

ISC License
