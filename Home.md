## AlteryxScript

A scriptting language which compiles to an Alteryx workflow

## Syntax Ideas

- Strings in either `'` or `"`
- Variable names must start with 
- Whitespace ignored
- Support the Alteryx style `[Blah One]` names for variables / columns

### Simpler syntax:
```
A = Input('text.csv')
Sample(A, First:10)
   .Summarise(Total:Sum(A))
   .Formula(D:Total*2)
   .Output('blah.csv')

```

### Pipe syntax:
```
Input('text.csv')
   .Sample(First:10)
   .Summarise(Total:Sum(A))
   .Formula(D:Total*2)
   .Output('blah.csv')
```

- Pipe into first argument into function

### Defining Columns
```
.Formula(Double:Total*2)
```

- Left of a `:` defines fields name

### Assign variables to nodes
```
A = Input('text.csv').Sample(First, 10)

A.Summarise(Total:Sum(Price), GroupBy:ProductID, GroupdBy:StoreID)
   .Formula(Double:Total*2)
   .Join(A, )
   .Output('blah.csv')
```

Currying
AddTotal= N => N.Formula(D=Total)

A = Input(‘text.csv’)
   .Sample(First, 10)

A.Summarise(Total=Sum(A), GroupBy=B)
   .AddTotal()
   .Join(A, B)
   .Output(‘blah.csv’)

Function compartmentailization
A = Input (‘text.csv’)
B = Formula(1+2)
C = Input (‘file2.xlsx|||Sheet1’)
D = Output (xlsx,filename)

CreateFlow([[A.B.D][C.B.D]])


Tokenise to:
- `Input` - identifier
- `(` - open bracket
- `'text.csv'` - string
- `)` - close bracket
