# @kirbkis/database-handler-core

Core abstractions and interfaces for the Kirbkis Database Handler library.

## Installation

```bash
npm install @iamkirbki/database-handler-core
```

> **Note:** You need a database adapter:
> - `@iamkirbki/database-handler-bettersqlite3` for SQLite
> - `@iamkirbki/database-handler-pg` for PostgreSQL

## Quick Start

```typescript
import { Container } from '@iamkirbki/database-handler-core';
import { PostgresAdapter } from '@iamkirbki/database-handler-pg';

// Setup adapter
const db = new PostgresAdapter();
await db.connect({
    host: 'localhost',
    port: 5432,
    database: 'myapp'
});

Container.getInstance().registerAdapter('default', db, true);

// Use core classes
import { Table, Record, Query } from '@iamkirbki/database-handler-core';

const usersTable = new Table('users');
const users = await usersTable.Records<User>();

const user = new Record<User>('users', { name: 'Alice' });
await user.Insert();
await user.Update({ name: 'Alice Smith' }, { id: user.values.id });

const query = new Query({
    tableName: 'users',
    query: 'SELECT * FROM users WHERE age > @age',
    parameters: { age: 18 }
});
const results = await query.All<User>();
```

## Core API

### [Container](https://github.com/IamKirbki/npm-database-handler/wiki/Container)

Manage database adapters:

```typescript
const container = Container.getInstance();
container.registerAdapter('default', dbAdapter, true);
container.registerAdapter('analytics', analyticsAdapter);

const adapter = container.getAdapter();
```

### [Table](https://github.com/IamKirbki/npm-database-handler/wiki/Table)

High-level table operations:

```typescript
const table = new Table('users');

const users = await table.Records<User>({ where: { status: 'active' } });
const user = await table.Record<User>({ where: { id: 1 } });
await table.Insert({ name: 'Bob', email: 'bob@example.com' });

const results = await table.Join<User>({
    fromTable: 'posts',
    joinType: 'INNER',
    on: 'users.id = posts.user_id'
});
```

### [Record](https://github.com/IamKirbki/npm-database-handler/wiki/Record)

Single row CRUD operations:

```typescript
const record = new Record<User>('users', { name: 'Alice' });
await record.Insert();
await record.Update({ name: 'Alice Smith' }, { id: 1 });
await record.Delete({ id: 1 });
```

### [Query](https://github.com/IamKirbki/npm-database-handler/wiki/Query)

Raw SQL queries:

```typescript
const query = new Query({
    tableName: 'users',
    query: 'SELECT * FROM users WHERE age > @age',
    parameters: { age: 18 }
});

const users = await query.All<User>();
const user = await query.Get<User>();
```

### [QueryStatementBuilder](https://github.com/IamKirbki/npm-database-handler/wiki/QueryStatementBuilder)

Build SQL programmatically:

```typescript
import { QueryStatementBuilder } from '@iamkirbki/database-handler-core';

const sql = QueryStatementBuilder.BuildSelect('users', {
    where: { status: 'active' },
    orderBy: 'created_at DESC',
    limit: 10
});

const insertSql = QueryStatementBuilder.BuildInsert('users', {
    name: 'Alice',
    email: 'alice@example.com'
});
```

## Model Usage

Extend the Model class (see [Model](https://github.com/IamKirbki/npm-database-handler/wiki/Model)):

```typescript
import { Model } from '@iamkirbki/database-handler-core';

class User extends Model<UserData> {
    protected tableName = 'users';
    
    getFullName(): string {
        return `${this.values.first_name} ${this.values.last_name}`;
    }
    
    static async findByEmail(email: string): Promise<User | undefined> {
        return await this.findOne({ where: { email } });
    }
}

const user = await User.find(1).first();
if (user) {
    console.log(user.getFullName());
    user.values.first_name = 'Jane';
    await user.save();
}

const newUser = await User.set({
    first_name: 'Bob',
    last_name: 'Smith',
    email: 'bob@example.com'
}).save();
```

## Multiple Adapters

```typescript
const container = Container.getInstance();

container.registerAdapter('main', mainDb, true);
container.registerAdapter('analytics', analyticsDb);

const table = new Table('events', 'analytics');
const events = await table.Records<Event>();
```

## Parameter Binding

Always use `@paramName` syntax:

```typescript
// ✅ Correct
const query = new Query({
    query: 'SELECT * FROM users WHERE age > @age AND status = @status',
    parameters: { age: 18, status: 'active' }
});
```

## Documentation

- **[Query](https://github.com/IamKirbki/npm-database-handler/wiki/Query)** - Raw SQL queries
- **[Table](https://github.com/IamKirbki/npm-database-handler/wiki/Table)** - Table operations
- **[Record](https://github.com/IamKirbki/npm-database-handler/wiki/Record)** - Row CRUD operations
- **[Model](https://github.com/IamKirbki/npm-database-handler/wiki/Model)** - ORM-style models
- **[Container](https://github.com/IamKirbki/npm-database-handler/wiki/Container)** - Adapter management
- **[Custom Adapter Guide](https://github.com/IamKirbki/npm-database-handler/wiki/CustomAdapterGuide)** - Build custom adapters

## License

ISC License
