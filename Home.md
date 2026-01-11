Welcome to the kirbkis-database-handler wiki!

## 📚 Documentation

### Core API Reference
Detailed documentation for all core classes and interfaces:

#### Base Classes
- [Query](api/Query.md) - Execute raw SQL queries with parameter binding
- [Table](api/Table.md) - High-level table operations with filtering and pagination
- [Record](api/Record.md) - Single database row with CRUD operations

#### Abstract Classes
- [Model](api/Model.md) - Abstract base class for creating ORM-like models
- [SchemaTableBuilder](api/SchemaTableBuilder.md) - Build table schemas with a fluent interface

#### Runtime Classes
- [Container](api/Container.md) - Singleton container for managing database adapters
- [Repository](api/Repository.md) - Repository pattern implementation for Model data access

#### Helper Classes
- [QueryStatementBuilder](api/QueryStatementBuilder.md) - Build SQL query statements

### Adapter Development
Documentation for creating custom database adapters:

- [Custom Adapter Guide](adapters/CustomAdapterGuide.md) - Complete implementation guide
- [IDatabaseAdapter](adapters/IDatabaseAdapter.md) - Connection and query interface
- [IStatementAdapter](adapters/IStatementAdapter.md) - Statement execution interface
- [ISchemaBuilder](adapters/ISchemaBuilder.md) - Schema operations interface

### Package Documentation
Documentation for each package in the monorepo:

- [Core Package](packages/Core.md) - Core functionality and base classes
- [BetterSQLite3 Adapter](packages/BetterSqlite3.md) - SQLite3 database adapter
- [PostgreSQL Adapter](packages/Postgres.md) - PostgreSQL database adapter
