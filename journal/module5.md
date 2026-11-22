# Functional Programming Reflection – Jacob Gainley, Christian Faulkner-Hayes

I think our custom language could benefit from supporting functional features alongside its other programming styles. Pure functions would make code easier to reason about because the same inputs would always produce the same output, without changing other data. Immutability could also help prevent unexpected changes when values are reused in different parts of a program.

A useful example would be transforming a list of values. A higher-order function such as `map` takes another function as an input and applies it to each item:

```text
//Pseudocode Example
function square(x)
  return x * x

map(square, [1, 2, 3]) -> [1, 4, 9]
```
### Challenges:
Since our current language focuses on using arithmetic, variables, and output, functional features would be a future extension. A challenge we would have is expanding our grammar to support passing functions as arguments, as shown in the example. Additionally, for the provided example, we would need to add support for lists. Adding rules to ensure that immutable variables cannot be changed could be challenging when balancing our goals of keeping the language simple for beginners. These features could be difficult for beginners because it is common to learn imperative concepts at the foundational level before moving on to functional concepts. 
