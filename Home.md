## AlteryxScript

![Build](https://codebuild.us-east-1.amazonaws.com/badges?uuid=eyJlbmNyeXB0ZWREYXRhIjoia25mdnZUaUVST3Z2TWlpUFhTN0F0dE5XcGRlNVV6cm1abG5PajZzTVQyazdMRWtROU13LzU0aEovVnJ4NHNOL0JIMVZGQy9wbkZZOGlWOFFRNXpSemE4PSIsIml2UGFyYW1ldGVyU3BlYyI6ImRTNXRmN2dJMkJhVWZaekUiLCJtYXRlcmlhbFNldFNlcmlhbCI6MX0%3D&branch=master)

A scripting language which compiles to an Alteryx workflow

## Syntax Rules

- Case insensitive
- Boolean constants of `true` and `false`
- Strings in either `'` or `"`
  - no support for escape characters but can contain newlines in the string
- Whitespace ignored except for new lines which mark a possible end of statement
  - will continue statement if the surrounding lines ends with or starts with an operations, assignment or dot
- Support the Alteryx style `[Blah One]` names for variable or column names
- Named parameters before a `:` in functions

## Operators

`C++`: [Precedence and Associativity](https://github.com/MicrosoftDocs/cpp-docs/blob/master/docs/cpp/cpp-built-in-operators-precedence-and-associativity.md)


## Syntax Playground

### Simple syntax:
```
A = Input('text.csv')
Sample(A, First:10)
```

- Named arguments: `First:` 

### Pipe syntax:
```
Input('text.csv')
   .Sample(First:10)
```

- Pipes into first argument into function

### Defining Columns
```
.Formula(Double:'Total*2')
```

- Left of a `:` defines fields name
- Expression needs to be a string / number
- Allow use of a variable as an expression

### Assign variables to nodes
```
A = Input('text.csv').Sample(First, 10)

A.Summarise(Total:'Sum(Price)', GroupBy:ProductID, GroupdBy:StoreID)
   .Formula(Double:'Total*2')
   .Join(A, )
   .Output('blah.csv')
```

## Currying (idea)

```
AddTotal= N => N.Formula(Total:)
```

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
