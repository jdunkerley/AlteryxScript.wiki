## AlteryxScript

A script language which compiles to an Alteryx workflow

## Syntax Ideas

- Strings in either `'` or `"`
- Variable names must start with 

### Pipe syntax:
```
Input(‘text.csv’)
   .Sample(First, 10)
   .Summarise(Total=Sum(A))
   .Formula(D=Total*2)
   .Output(‘blah.csv’)
```

Assign variables
A = Input(‘text.csv’)
   .Sample(First, 10)

A.Summarise(Total=Sum(A), GroupBy=B)
   .Formula(D=Total*2)
   .Join(A, B)
   .Output(‘blah.csv’)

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
Tokeniser
Input(‘text.csv’)

   .Sample(First, 10)

   .Summarise(Total=Sum(A))

   .Formula(D=Total*2)

   .Output(‘blah.csv’)



Strings
Surrounded by either ‘ or “ 
Support for templated string `



