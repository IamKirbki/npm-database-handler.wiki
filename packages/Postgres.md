# @kirbkis/database-handler-pg

PostgreSQL adapter for Kirbkis Database Handler.

## Installation

```bash
npm install @iamkirbki/database-handler-core @iamkirbki/database-handler-pg
```

## Quick Start

```typescript
import { PostgresAdapter } from '@iamkirbki/database-handler-pg';
import { Container, Table } from '@iamkirbki/database-handler-core';

const db = new PostgresAdapter();
await db.connect({
    host: 'localhost',
    port: 5432,
    database: 'myapp',
    user: 'postgres',
    password: 'secret',
    max: 20  // Pool size
});

Container.getInstance().registerAdapter('default', db, true);

// Create tables using schema builder
import { PostgresSchemaBuilder } from '@iamkirbki/database-handler-pg';
const schema = new PostgresSchemaBuilder(db);

await schema.createTable('users', (table) => {
    table.integer('id').primaryKey().increments();
    table.string('name', 100);
    table.string('email', 100).unique();
    table.timestamps();
});

const usersTable = new Table('users');
const users = await usersTable.Records<User>();
```

## Connection Options

```typescript
await db.connect({
    host: string,
    port: number,
    database: string,
    user: string,
    password: string,
    max?: number,                    // Pool size (default: 10)
    idleTimeoutMillis?: number,      // Idle timeout (default: 30000)
    connectionTimeoutMillis?: number, // Connection timeout (default: 2000)
    ssl?: boolean | object           // SSL config
});
```

## Schema Builder

```typescript
import { PostgresSchemaBuilder } from '@iamkirbki/database-handler-pg';

const schema = new PostgresSchemaBuilder(db);

await schema.createTable('posts', (table) => {
    table.integer('id').primaryKey().increments();
    table.string('title', 200);      // VARCHAR(200)
    table.text('content');           // TEXT
    table.uuid('uuid');              // UUID
    table.integer('views');          // INTEGER
    table.decimal('price', 10, 2);   // DECIMAL(10,2)
    table.boolean('is_active');      // BOOLEAN
    table.json('metadata');          // JSONB
    table.timestamp('created_at');   // TIMESTAMP
    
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

| Method | PostgreSQL | Notes |
|--------|------------|-------|
| `string()` | VARCHAR | Optional length |
| `text()` | TEXT | Large text |
| `integer()` | INTEGER | Whole numbers |
| `decimal()` | DECIMAL | Precise decimals |
| `boolean()` | BOOLEAN | True/false |
| `json()` | JSONB | Native JSON |
| `uuid()` | UUID | Native UUID |
| `timestamp()` | TIMESTAMP | Date and time |

## Examples

### SSL Connection

```typescript
await db.connect({
    host: 'db.example.com',
    database: 'myapp',
    user: 'postgres',
    password: 'secret',
    ssl: { rejectUnauthorized: false }
});
```

### Multiple Databases

```typescript
const mainDb = new PostgresAdapter();
await mainDb.connect(mainConfig);

const analyticsDb = new PostgresAdapter();
await analyticsDb.connect(analyticsConfig);

Container.getInstance().registerAdapter('main', mainDb, true);
Container.getInstance().registerAdapter('analytics', analyticsDb);

const table = new Table('events', 'analytics');
```

### JSONB Queries

```typescript
import { Query } from '@iamkirbki/database-handler-core';

const query = new Query({
    tableName: 'users',
    query: "SELECT * FROM users WHERE preferences->>'theme' = @theme",
    parameters: { theme: 'dark' }
});

const users = await query.All<User>();
```

### Environment Setup

```typescript
import 'dotenv/config';

const db = new PostgresAdapter();
await db.connect({
    host: process.env.POSTGRES_HOST,
    port: parseInt(process.env.POSTGRES_PORT!),
    database: process.env.POSTGRES_DB!,
    user: process.env.POSTGRES_USER,
    password: process.env.POSTGRES_PASSWORD,
    max: parseInt(process.env.POSTGRES_MAX_CONNECTIONS || '10')
});
```

## Documentation

- [Core](https://github.com/IamKirbki/npm-database-handler/wiki/Core) - Core package documentation
- [Query](https://github.com/IamKirbki/npm-database-handler/wiki/Query) - Raw SQL queries
- [Table](https://github.com/IamKirbki/npm-database-handler/wiki/Table) - Table operations
- [Record](https://github.com/IamKirbki/npm-database-handler/wiki/Record) - Row operations

## License

ISC License
