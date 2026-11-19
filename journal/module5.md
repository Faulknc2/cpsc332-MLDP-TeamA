# Functional Programming Reflection – Jacob Gainley

I think our custom language could benefit from supporting functional features alongside its other programming styles. Pure functions would make code easier to reason about because the same inputs would always produce the same output, without changing other data. Immutability could also help prevent unexpected changes when values are reused in different parts of a program.

A useful example would be transforming a list of values. A higher-order function such as `map` takes another function as an input and applies it to each item:

```text
map(square, [1, 2, 3]) -> [1, 4, 9]
