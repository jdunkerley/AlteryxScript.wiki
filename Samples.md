## Load a CSV, add a RecordID, write out as JSON

```
path = "C:/temp/"
filename = "test"
Input(path + filename + ".csv", Delimiter: ',')
.RecordID(FieldName: [ID Column])
.Output(path + filename + ".json")
```