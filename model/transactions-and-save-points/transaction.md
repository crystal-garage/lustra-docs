# Transaction And Savepoints

Transactions make a group of database operations atomic. If the block raises, Lustra rolls back the transaction. If the block finishes normally, Lustra commits it.

```crystal
Lustra::SQL.transaction do
  sender.update!(balance: sender.balance - 100)
  recipient.update!(balance: recipient.balance + 100)
end
```

The block receives the checked-out database connection if you need it.

```crystal
Lustra::SQL.transaction do |connection|
  connection.exec("SELECT 1")
end
```

## Isolation Levels

`transaction` accepts an isolation level. The default is explicitly `ReadCommitted`, independently of the PostgreSQL session default. `RepeatableRead` and `Serializable` remain available when requested.

```crystal
Lustra::SQL.transaction(level: Lustra::SQL::Transaction::Level::ReadCommitted) do
  User.query.where(active: true).count
end

Lustra::SQL.transaction(level: Lustra::SQL::Transaction::Level::RepeatableRead) do
  User.query.where(active: true).count
end

Lustra::SQL.transaction(level: Lustra::SQL::Transaction::Level::Serializable) do
  User.query.where(active: true).count
end
```

PostgreSQL treats `READ UNCOMMITTED` as `READ COMMITTED`, so Lustra does not expose a separate `ReadUncommitted` value.

## Rollback

Call `Lustra::SQL.rollback` to roll back the current transaction without raising an application error outside the transaction block.

```crystal
Lustra::SQL.transaction do
  sender.update!(balance: sender.balance - 100)

  if recipient.locked?
    Lustra::SQL.rollback
  end

  recipient.update!(balance: recipient.balance + 100)
end
```

Use `rollback_transaction` when you are inside a savepoint but need to roll back the outer transaction.

```crystal
Lustra::SQL.transaction do
  Lustra::SQL.with_savepoint do
    Lustra::SQL.rollback_transaction
  end
end
```

## Nested Transactions

Calling `transaction` inside another `transaction` does not create a nested SQL transaction. Lustra reuses the current transaction connection and yields the inner block.

```crystal
Lustra::SQL.transaction do
  User.create!(email: "one@example.com")

  Lustra::SQL.transaction do
    User.create!(email: "two@example.com")
  end
end
```

If the inner block calls `Lustra::SQL.rollback`, the outer transaction is rolled back.

## Savepoints

Use `with_savepoint` when you need a nested rollback boundary. Pass
`connection_name: "secondary"` to use a named connection, and `sp_name: :inner`
to set the savepoint name. Both arguments are optional and must be named.

```crystal
Lustra::SQL.transaction do
  User.create!(email: "one@example.com")

  Lustra::SQL.with_savepoint do
    User.create!(email: "two@example.com")
    Lustra::SQL.rollback
  end

  User.create!(email: "three@example.com")
end
```

In this example, the second user is rolled back to the savepoint, while the first and third users can still be committed.

Use the `sp_name:` keyword to name a savepoint. `rollback` rolls back the current savepoint; it does not select a savepoint by name.

```crystal
Lustra::SQL.with_savepoint(sp_name: :before_import) do
  User.create!(email: "imported@example.com")
  Lustra::SQL.rollback
end
```

If an exception leaves a savepoint block, Lustra rolls back to the savepoint,
discards its commit callbacks and releases it before raising the exception
again. Rescue the exception outside the savepoint block if the surrounding
transaction should continue.

Use `rollback` for the innermost savepoint and `rollback_transaction` for the
whole transaction. Outside a savepoint, `rollback` rolls back the transaction.

## After Commit

Use `after_commit` to register work that should run only after the surrounding transaction commits.

```crystal
Lustra::SQL.transaction do
  user.update!(confirmed: true)

  Lustra::SQL.after_commit do |_connection|
    ConfirmationEmailJob.enqueue(user.id)
  end
end
```

`after_commit` raises if it is called outside a transaction. Lustra runs the
callbacks only after PostgreSQL confirms the commit.

If an `after_commit` callback raises, Lustra runs the remaining callbacks
in registration order, then raises the first error. The database changes
have already committed.

If you catch a SQL error inside a transaction, PostgreSQL can leave the
transaction in an aborted state. If PostgreSQL rolls it back when Lustra sends
`COMMIT`, Lustra discards the callbacks and raises `Lustra::SQL::Error`.

## Savepoint Callbacks

Rolling back a savepoint discards `after_commit` callbacks registered inside it. Callbacks registered before that savepoint remain scheduled. Callbacks from a released nested savepoint are also discarded if an enclosing savepoint rolls back.

```crystal
calls = [] of String

Lustra::SQL.transaction do
  Lustra::SQL.after_commit { |_connection| calls << "outer" }

  Lustra::SQL.with_savepoint do
    Lustra::SQL.after_commit { |_connection| calls << "inner" }
    Lustra::SQL.rollback
  end
end

calls # => ["outer"]
```

## Failed Transactions

A failed `BEGIN` clears Lustra's transaction state so a later transaction can start normally. Connection loss does not cause Lustra to replay the transaction block.

Lustra does not automatically retry serialization failures. When using `RepeatableRead` or `Serializable`, any retry must start the whole transaction again, including its reads. Application code must account for side effects outside the database when deciding whether a retry is safe.
