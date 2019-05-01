## AlteryxScript

A script language which compiles to an Alteryx workflow

## Syntax Ideas

- Strings in either `'` or `"`
- Variable names must start with 

### Pipe syntax:
```
Input('text.csv')
   .Sample(First:10)
   .Summarise(Total=Sum(A))
   .Formula(D=Total*2)
   .Output(‘blah.csv’)
```

Tokenise to:
- `Input` - identifier
- `(` - open bracket
- `'text.csv'` - string
- `)` - close bracket
