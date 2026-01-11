# API Documentation

Comprehensive documentation for all core classes and interfaces.

## Base Classes

- [Query](Query.md) - Execute raw SQL queries with parameter binding
- [Table](Table.md) - High-level table operations with filtering and pagination
- [Record](Record.md) - Single database row with CRUD operations

## Abstract Classes

- [Model](Model.md) - Abstract base class for creating ORM-like models with automatic CRUD operations
- [SchemaTableBuilder](SchemaTableBuilder.md) - Abstract class for building table schemas with a fluent interface

## Runtime Classes

- [Container](Container.md) - Singleton container for managing multiple database adapters
- [Repository](Repository.md) - Repository pattern implementation for Model data access

## Helper Classes

- [QueryStatementBuilder](QueryStatementBuilder.md) - Build SQL query statements programmatically
