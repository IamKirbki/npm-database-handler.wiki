Welcome to the kirbkis-database-handler wiki!

## 📚 Documentation

### Core API Reference
Detailed documentation for all core classes and interfaces:

#### Base Classes
- [Query](https://github.com/IamKirbki/npm-database-handler/wiki/Query) - Execute raw SQL queries with parameter binding
- [Table](https://github.com/IamKirbki/npm-database-handler/wiki/Table) - High-level table operations with filtering and pagination
- [Record](https://github.com/IamKirbki/npm-database-handler/wiki/Record) - Single database row with CRUD operations

#### Abstract Classes
- [Model](https://github.com/IamKirbki/npm-database-handler/wiki/Model) - Abstract base class for creating ORM-like models
- [SchemaTableBuilder](https://github.com/IamKirbki/npm-database-handler/wiki/SchemaTableBuilder) - Build table schemas with a fluent interface

#### Runtime Classes
- [Container](https://github.com/IamKirbki/npm-database-handler/wiki/Container) - Singleton container for managing database adapters
- [Repository](https://github.com/IamKirbki/npm-database-handler/wiki/Repository) - Repository pattern implementation for Model data access

#### Helper Classes
- [QueryStatementBuilder](https://github.com/IamKirbki/npm-database-handler/wiki/QueryStatementBuilder) - Build SQL query statements

### Adapter Development
Documentation for creating custom database adapters:

- [Custom Adapter Guide](https://github.com/IamKirbki/npm-database-handler/wiki/CustomAdapterGuide) - Complete implementation guide
- [IDatabaseAdapter](https://github.com/IamKirbki/npm-database-handler/wiki/IDatabaseAdapter) - Connection and query interface
- [IStatementAdapter](https://github.com/IamKirbki/npm-database-handler/wiki/IStatementAdapter) - Statement execution interface
- [ISchemaBuilder](https://github.com/IamKirbki/npm-database-handler/wiki/ISchemaBuilder) - Schema operations interface

### Package Documentation
Documentation for each package in the monorepo:

- [Core Package](https://github.com/IamKirbki/npm-database-handler/wiki/Core) - Core functionality and base classes
- [BetterSQLite3 Adapter](https://github.com/IamKirbki/npm-database-handler/wiki/BetterSqlite3) - SQLite3 database adapter
- [PostgreSQL Adapter](https://github.com/IamKirbki/npm-database-handler/wiki/Postgres) - PostgreSQL database adapter
