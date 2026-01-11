# API Documentation

Comprehensive documentation for all core classes and interfaces.

## Base Classes

- [Query](https://github.com/IamKirbki/npm-database-handler/wiki/Query) - Execute raw SQL queries with parameter binding
- [Table](https://github.com/IamKirbki/npm-database-handler/wiki/Table) - High-level table operations with filtering and pagination
- [Record](https://github.com/IamKirbki/npm-database-handler/wiki/Record) - Single database row with CRUD operations

## Abstract Classes

- [Model](https://github.com/IamKirbki/npm-database-handler/wiki/Model) - Abstract base class for creating ORM-like models with automatic CRUD operations
- [SchemaTableBuilder](https://github.com/IamKirbki/npm-database-handler/wiki/SchemaTableBuilder) - Abstract class for building table schemas with a fluent interface

## Runtime Classes

- [Container](https://github.com/IamKirbki/npm-database-handler/wiki/Container) - Singleton container for managing multiple database adapters
- [Repository](https://github.com/IamKirbki/npm-database-handler/wiki/Repository) - Repository pattern implementation for Model data access

## Helper Classes

- [QueryStatementBuilder](https://github.com/IamKirbki/npm-database-handler/wiki/QueryStatementBuilder) - Build SQL query statements programmatically
