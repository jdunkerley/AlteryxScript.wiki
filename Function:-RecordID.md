Creates a RecordID tool in Alteryx

The first argument must be an upstream connection.

Optional named arguments:
- `FieldType`: one of `Int16`, `Int32`, `Int64` or `String` specifying the new column type (defaults to `Int32`)
- `FieldSize`: only used for `String` fields to specify the field length
- `StartValue`: initial value for the ID column (defaults to `1`)
- `LastColumn`: if a true value the column will be added at the end rather than the beginning
- `FieldName`: name of the column to add (defaults to `RecordID`)

## Example
.RecordID(FieldName: [ID Column])