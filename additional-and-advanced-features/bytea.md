# PostgreSQL Binary Columns

Use `Bytes` for a PostgreSQL `bytea` column. Use `Bytes?` if the column allows
SQL `NULL`. An empty byte slice stores a value of length zero.

## Define a binary column

In your migration:

```crystal
create_table(:attachments) do |t|
  t.column "payload", "bytea", null: false
  t.column "preview", "bytea", null: true
end
```

In your model:

```crystal
class Attachment
  include Lustra::Model

  primary_key
  column payload : Bytes
  column preview : Bytes?
end
```

## Save and query binary data

```crystal
data = Bytes[0_u8, 1_u8, 255_u8]
attachment = Attachment.create!(payload: data, preview: nil)
found = Attachment.query.where(payload: data).first!
found.payload == data # => true
found.preview         # => nil
```

To store a file, read its bytes with `File.read("image.png").to_slice`.
To update a binary column, assign a new byte slice and save the model.
Changing bytes in the existing slice does not mark the column as changed.

Lustra writes binary values into SQL as hex. Each byte uses two hex
characters in the SQL statement. For large files, allow for the extra
query size and memory use.

## Read and write JSON

Lustra reads and writes binary columns as standard Base64 strings. Include
the trailing `=` padding when required. Use an empty string for an empty
byte slice and JSON `null` for SQL `NULL` on a nullable column.

```crystal
attachment = Attachment.from_json(%({"payload":"AA==","preview":null}))
attachment.payload                             # => Bytes[0_u8]
attachment.preview                             # => nil
JSON.parse(attachment.to_json)["payload"].as_s # => "AA=="
```
