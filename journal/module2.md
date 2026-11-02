# Grammar Design Reflection – Jacob Gainley

Our Mini-Language Design Project is intended to give beginners a simple way to use variables, arithmetic, and output. For my grammar test, I used rules for assignments, output statements, and arithmetic expressions.

For example, the parser grammar included:

```antlr
assignment : LET ID ASSIGN expression SEMI ;
output     : PRINT LPAREN expression RPAREN SEMI ;
expression : term ((PLUS | MINUS) term)* ;
term       : factor ((STAR | SLASH) factor)* ;
factor     : INT | ID | LPAREN expression RPAREN ;
