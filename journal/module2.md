# Grammar Design Reflection – Jacob Gainley

Our Mini-Language Design Project is intended to give beginners a simple way to use variables, arithmetic, and output. For my grammar test, I used rules for assignments, output statements, and arithmetic expressions.

For example, the parser grammar included:

```antlr
assignment : LET ID ASSIGN expression SEMI ;
output     : PRINT LPAREN expression RPAREN SEMI ;
expression : term ((PLUS | MINUS) term)* ;
term       : factor ((STAR | SLASH) factor)* ;
factor     : INT | ID | LPAREN expression RPAREN ;
```
# Grammar Design Reflection – Christian Faulkner

In the above grammar rules, no ambiguity or left recursion was identified. These rules define variable assignments, output statements, and expressions. Arithmetic precedence is established by separating expressions, factors, and terms. Multiple operations are supported using repetition, and parentheses allow for changes in grouping.

In testing our grammar rules with ANTLR, the statements let score = 2 + 3 * 4; and print(score); were used. ANTLR successfully recognized the statements and produced a parse tree. The expression 3 * 4 was correctly grouped together, showing that multiplication takes precedence over addition/subtraction, which is in line with our grammar rules. This helped me understand how grammar rules impact code structure and how parsers recognize that structure.

<img width="479" height="349" alt="ParseTree" src="https://github.com/user-attachments/assets/0e2918cd-20dd-4472-b72b-290627ad6167" />
