# Type Systems and Memory Reflection – Jacob Gainley

## Type system

I would use static, strong typing for our language because it would help beginners catch mistakes before running a program. For example, if a variable named `score` starts with the integer `10`, the type checker could infer its type from that value. The programmer could then write `score - 1` without having to declare the type of `score` separately.

Static typing determines when the check happens. Strong typing determines what the language allows. If we later add strings, I would have the checker reject `"10" - 1` and explain that the left operand is text. That gives the programmer a chance to fix the input before the calculation runs.

## Memory management

I would have the runtime allocate storage for variables when they are declared and release that storage when their scope ends. For the arithmetic programs our language currently supports, the programmer could create a variable, update it, and print its value without writing any memory-management code.

If we add lists and `map` as discussed in Module 5, some values will need to outlive the operation that created them. For example, `map(square, [1, 2, 3])` would create the result `[1, 4, 9]`. I would allocate that list on the heap so the caller can still use it after `map` returns. A garbage collector could reclaim it once the program can no longer reach it. This adds runtime overhead, but it also prevents a beginner from accidentally freeing a list that another variable still uses.

## Visual model

This example shows how the proposed type checker would handle subtraction if the language gains support for strings.


| Expression | Operand types | Type checker decision |
|---|---|---|
| `10 - 1` | Integer and integer | Accepted. The expression evaluates to `9`. |
| `"10" - 1` | String and integer | Rejected before execution. Subtraction requires two numbers. |
