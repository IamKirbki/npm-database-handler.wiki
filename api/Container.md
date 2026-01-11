# Container

Singleton container for managing multiple database adapters.

## Overview

Container provides centralized management of database adapters. Register multiple database connections and retrieve them by name or use a default adapter.

## API Reference

### `getInstance()`

Get the singleton instance.

```typescript
import { Container } from '@iamkirbki/database-handler-core';

const container = Container.getInstance();
```

### `registerAdapter(name, adapter, isDefault?)`

Register a database adapter.

**Parameters:**
- `name` (string) - Unique name for the adapter
- `adapter` (IDatabaseAdapter) - Database adapter instance
- `isDefault` (boolean) - Whether this is the default adapter (default: false)

```typescript
const container = Container.getInstance();
const db = new PostgresAdapter();
await db.connect({ host: 'localhost', database: 'myapp' });

// Register as default
container.registerAdapter('main', db, true);

// Register additional adapter
const analyticsDb = new BetterSqlite3Adapter('analytics.db');
container.registerAdapter('analytics', analyticsDb);
```

### `getAdapter(name?)`

Retrieve a registered adapter by name, or get the default.

```typescript
const container = Container.getInstance();

// Get default adapter
const db = container.getAdapter();

// Get named adapter
const analyticsDb = container.getAdapter('analytics');
```

## Usage

### Single Database

```typescript
import { Container } from '@iamkirbki/database-handler-core';
import { PostgresAdapter } from '@iamkirbki/database-handler-pg';

const container = Container.getInstance();
const db = new PostgresAdapter();

await db.connect({
    host: 'localhost',
    database: 'myapp',
    user: 'postgres',
    password: 'secret'
});

container.registerAdapter('default', db, true);

// All tables use this adapter by default
const usersTable = new Table('users');
```

### Multiple Databases

```typescript
const container = Container.getInstance();

// Main database
const mainDb = new PostgresAdapter();
await mainDb.connect({ host: 'localhost', database: 'production' });
container.registerAdapter('main', mainDb, true);

// Analytics database
const analyticsDb = new BetterSqlite3Adapter('./analytics.db');
container.registerAdapter('analytics', analyticsDb);

// Use specific adapters
const usersTable = new Table('users'); // Uses default
const eventsTable = new Table('events', 'analytics'); // Uses analytics
```

### Environment-Based Setup

```typescript
const container = Container.getInstance();

if (process.env.NODE_ENV === 'development') {
    const db = new BetterSqlite3Adapter('dev.db');
    container.registerAdapter('default', db, true);
} else {
    const db = new PostgresAdapter();
    await db.connect({
        host: process.env.DB_HOST,
        database: process.env.DB_NAME,
        user: process.env.DB_USER,
        password: process.env.DB_PASSWORD
    });
    container.registerAdapter('default', db, true);
}
```

## See Also

- [Repository](https://github.com/IamKirbki/npm-database-handler/wiki/Repository) - Repository pattern for model data access
- [IDatabaseAdapter](https://github.com/IamKirbki/npm-database-handler/wiki/IDatabaseAdapter) - Adapter interface
- [Table](https://github.com/IamKirbki/npm-database-handler/wiki/Table) - High-level table operations
