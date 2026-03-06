# Welcome to the Kirbkis Database Handler Wiki

This wiki provides comprehensive documentation for the **Kirbkis Database Handler** library.

## Getting Started

If you're new to the library, start here:

- **[Installation & Quick Start](steps/1.%20Getting%20Started.md)**: Learn how to install the packages and set up your first connection.

## Core Concepts

Understanding the fundamental building blocks of the library:

- **[Base Classes](steps/2.%20Base%20classes.md)**: Explore the core classes like `Table`, `Record`, and `Query` that you'll use daily.
- **[Abstract Classes](steps/3.%20Abstract%20Classes.md)**: Learn about the underlying abstractions like `Model` and `SchemaTableBuilder`.

## API Reference

Detailed documentation for specific components:

### Core Classes

- **[Table](Classes/Table.md)**: The primary interface for interacting with database tables.

### Adapters & Interfaces

Documentation for extending the library or understanding the adapter system:

- **[IDatabaseAdapter](adapters/IDatabaseAdapter.md)**: The interface for database adapters.
- **[IStatementAdapter](adapters/IStatementAdapter.md)**: The interface for prepared statements.
- **[ISchemaBuilder](adapters/ISchemaBuilder.md)**: The interface for schema building.

## Advanced Guides

- **[Custom Adapter Guide](steps/4.%20Custom%20Adapter%20Guide.md)**: A step-by-step guide on how to implement your own database adapter.
