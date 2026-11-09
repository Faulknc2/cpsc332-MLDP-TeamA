# Imperative Programming Reflection – Christian Faulkner , Jacob Gainley

#### Imperative Constructs:
Our language is designed to support variables, arithmetic expressions, and displaying output. These features let a program give the computer instructions to execute in sequence. We could add `if` for decisions and `while` for repetition as the language develops, but they are not part of the current feature set.

#### State and Memory:
While a program runs, it needs to remember each variable’s current value. The interpreter can keep an environment that maps variable names to values. A declaration adds a value, and an assignment can update it so later expressions use the current value.

## Syntax
Statements execute in order. This example uses the variable, arithmetic, and output syntax described for our language:
```
let score = 2 + 3 * 4;
print(score);
