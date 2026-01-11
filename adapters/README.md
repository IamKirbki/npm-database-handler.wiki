# Adapter Development Documentation

Documentation for creating custom database adapters.

## Getting Started

- [Custom Adapter Guide](CustomAdapterGuide.md) - Complete step-by-step implementation guide

## Interface Documentation

- [IDatabaseAdapter](IDatabaseAdapter.md) - Main adapter interface for connection and query execution
- [IStatementAdapter](IStatementAdapter.md) - Statement execution interface with parameter binding
- [ISchemaBuilder](ISchemaBuilder.md) - Schema operations interface for DDL operations

## Reference Implementations

See the existing adapters for examples:
- [PostgreSQL Adapter](../packages/Postgres.md)
- [BetterSQLite3 Adapter](../packages/BetterSqlite3.md)
