# Bulk Update

Use `update_all` to update rows from a collection without loading models.

```crystal
affected = User.query
  .where(active: false)
  .update_all(active: true)

puts "Updated #{affected} users"
```

`update_all` returns the number of affected rows.

```crystal
affected = User.query
  .where { id.in?([1, 2]) }
  .update_all(first_name: "Updated", last_name: "User")
```

You can pass a named tuple or a string-keyed hash.

```crystal
User.query.where(active: false).update_all({active: true})

fields = {} of String => Lustra::SQL::Any
fields["active"] = true
User.query.where(active: false).update_all(fields)
```

`update_all` bypasses validations, callbacks, change tracking, and automatic timestamp updates. Use it only when direct SQL behavior is what you want.

## Returning Updated Values

Pass update fields as a positional named tuple or string-keyed hash, and use a named tuple of column names and types for `returning`:

```crystal
rows = User.query.where(active: false).update_all(
  {active: true},
  returning: {id: Int64, email: String}
)
# => Array(Tuple(Int64, String))
```

The types must match the PostgreSQL result columns. Tuple values follow the declared column order; PostgreSQL does not guarantee row order. No matching rows produces an empty array. This still bypasses model instantiation, validations, and callbacks.

## Custom Update Queries

Use `to_update` when you need lower-level update builder features.

```crystal
User.query
  .where(active: false)
  .to_update
  .set(last_seen_at: Lustra::SQL.unsafe("NOW()"))
  .execute_and_count
```

`to_update` copies the collection's table and `WHERE` clauses into a `Lustra::SQL::UpdateQuery`.

## Bulk Delete

Use `delete_all` to delete every row matched by a collection without loading models.

```crystal
User.query.where(active: false).delete_all
```

`delete_all` returns an `Int64` affected-row count and bypasses destroy callbacks. It can also return deleted values:

```crystal
rows = User.query.where(active: false).delete_all(
  returning: {id: Int64, email: String}
)
# => Array(Tuple(Int64, String))
```

Use `destroy_all` when callbacks must run.

```crystal
User.query.where(active: false).destroy_all
```

## Custom Delete Queries

Use `to_delete` when you need the lower-level delete builder.

```crystal
User.query
  .where(active: false)
  .to_delete
  .execute_and_count
```

`to_delete` copies the collection's table and `WHERE` clauses into a `Lustra::SQL::DeleteQuery`.

## Limitations

Bulk writes require one source table without an alias. On a model collection
with a single-column primary key, joins, limits and offsets constrain which rows
are written. Use an explicit order with a unique tie-breaker when a limit or
offset must select a specific set of rows.

```crystal
User.query.where(active: false).order_by(:id).limit(100).update_all(archived: true)
```

A plain SQL select builder cannot use joins, limits or offsets for these
conversions because it has no model primary key. Both conversions reject
`DISTINCT`, grouping, `HAVING`, CTEs, named windows and locking clauses with
`Lustra::SQL::QueryBuildingError`.

After `update_all`, `delete_all` or `destroy_all`, the collection can fetch
fresh rows. For an association collection, Lustra also invalidates the
association cache, including cached results for owners in the same eager load.
