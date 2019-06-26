Function defines an Input tool to read in a file. 

Currently supported types:
- CSV
- JSON
- YXDB

The first argument must be filename (or pattern to match)

Optional named arguments:

- `FileType`: lower case argument setting file type (csv|json|yxdb). Imputed from filename by default
- `RecordLimit`: number of records to read (integer value)
- `HeaderRow`: 'header row (boolean value)
- `SearchSubDirs`: search sub directories for matching file
- `ImportLine`: start import at line
- `FieldLength`: length of field (defaults to 65532)
- `Delimiter`: delimiter for reading in CSVs (defaults to `,`)