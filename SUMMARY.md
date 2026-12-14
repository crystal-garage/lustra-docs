# Table of contents

* [Welcome to Lustra](README.md)

## Introduction

* [Setup](introduction/installation.md)

## Model

* [Model Basics](model/model-basics.md)
* [Defining your model](model/column-types/README.md)
  * [Describing your columns](model/column-types/model-definition.md)
  * [Primary Keys](model/column-types/primary-keys.md)
  * [Converters](model/column-types/converters.md)
* [Associations](model/associations/README.md)
  * [belongs\_to](model/associations/belongs\_to.md)
  * [has\_many](model/associations/has\_many.md)
  * [has\_many through](model/associations/has\_many-through.md)
  * [has\_one](model/associations/has\_one.md)
  * [Polymorphic Associations](model/associations/polymorphic-associations.md)
* [Lifecycle](model/lifecycle/README.md)
  * [Persistence](model/lifecycle/persistence.md)
  * [JSON Assignment](model/lifecycle/json-assignment.md)
  * [Validations](model/lifecycle/validations.md)
  * [Triggers](model/lifecycle/callbacks.md)
* [Polymorphic Models vs Associations](model/polymorphic-models-vs-associations.md)
* [Polymorphic Models](model/polymorphic-models.md)
* [SQL Views and Read-Only Models](model/sql-views.md)
* [Batch operations](model/batchs-operations/README.md)
  * [Bulk update](model/batchs-operations/bulk-update.md)
  * [Bulk insert & delete](model/batchs-operations/bulk-insert.md)
* [Transactions & Savepoints](model/transactions-and-save-points/README.md)
  * [Transaction & Savepoints](model/transactions-and-save-points/transaction.md)
  * [Connection pool](model/transactions-and-save-points/connection-pool.md)
* [Locks](model/locks.md)

## Querying

* [Querying with Lustra](querying/README.md)
* [The collection object](querying/the-collection-object/README.md)
  * [Filter the query](querying/the-collection-object/filter-the-query-1/README.md)
    * [Filter the query – The Expression Engine](querying/the-collection-object/filter-the-query-1/filter-the-query.md)
    * [Find, First, Last, Offset, Limit](querying/the-collection-object/filter-the-query-1/find-first.md)
    * [Pagination](querying/the-collection-object/filter-the-query-1/pagination.md)
    * [Aggregation](querying/the-collection-object/filter-the-query-1/aggregation.md)
    * [Ordering & Group by](querying/the-collection-object/filter-the-query-1/ordering.md)
  * [Fetching the query](querying/the-collection-object/fetching-the-query/README.md)
    * [Each and Fetch](querying/the-collection-object/fetching-the-query/each-map-fetch.md)
    * [Cursored fetching](querying/the-collection-object/fetching-the-query/cursored-fetching.md)
    * [Model extra attributes](querying/the-collection-object/fetching-the-query/model-attributes.md)
  * [Joins](querying/the-collection-object/joins.md)
  * [Eager Loading](querying/the-collection-object/n+1-query-avoidance.md)
  * [Window and CTE](querying/the-collection-object/window-and-cte.md)
  * [Scopes](querying/the-collection-object/scopes.md)
* [Writing low-level SQL](querying/low-level-sql/README.md)
  * [Select Clause](querying/low-level-sql/select-clause.md)
  * [Insert Clause](querying/low-level-sql/insert-clause.md)
  * [Update Clause](querying/low-level-sql/update-clause.md)
  * [Delete Clause](querying/low-level-sql/delete-clause.md)

## Migrations

* [Manage migrations](migrations/manage-migrations.md)
* [Call migration script](migrations/call-migration-script.md)
* [Migration CLI](migrations/migration-cli.md)

## Additional and advanced features

* [JSONB](additional-and-advanced-features/jsonb.md)
* [Array Querying](additional-and-advanced-features/array-querying.md)
* [PostgreSQL Binary Columns](additional-and-advanced-features/bytea.md)
* [PostgreSQL Range Types](additional-and-advanced-features/range-types.md)
* [Symbol vs String](additional-and-advanced-features/symbol-vs-string.md)
* [Enums](additional-and-advanced-features/enums.md)
* [BCrypt](additional-and-advanced-features/bcrypt.md)
* [Full Text Search](additional-and-advanced-features/full-text-search.md)
* [Geometric Types](additional-and-advanced-features/geometric-types.md)
* [Handling multiple connections](additional-and-advanced-features/handling-multi-connection.md)

## Other resources

* [API Documentation](https://crystal-garage.github.io/lustra/)
* [Inline documentation](https://crystal-garage.github.io/lustra/)
* [GitHub repository](https://github.com/crystal-garage/lustra)
* [Contributors](https://github.com/crystal-garage/lustra/graphs/contributors)
