# Object-Oriented Design Reflection – Jacob Gainley
# Object-Oriented Design Reflection – Jacob Gainley

Our mini-language is intended to be approachable for beginners. Our current design focuses on basic features such as variables, arithmetic operations, and displaying output. Object-oriented programming (OOP) could be a later extension to the language, but adding every OOP feature at once could make the language harder to learn and design.

## How OOP concepts could apply

Encapsulation could let a programmer group related data and actions together in an object. For example, a `Student` object could store a score and provide a method for adding points. This could make programs easier to organize as they grow.

Inheritance could let one class reuse or extend the behavior of another class. Polymorphism could let different kinds of objects respond to the same method call in different ways. Both ideas can be useful, but they would require more rules for our language and may be difficult for beginners to understand at first.

## Features we might include or defer

If we add OOP features, I would start with simple classes and objects, along with basic encapsulation. A class could describe the data and methods an object has. I would defer inheritance and polymorphism until the language has a clear way to explain and support the basic object model.

Our current language is focused on fundamental programming concepts, so these OOP features would be future design ideas rather than features we have already implemented.

## Design challenges

One challenge is deciding how much complexity to add while keeping the language beginner-friendly. We would need to define how programmers create classes and objects, how methods access an object's data, and how those features fit into our existing syntax for variables and statements. Inheritance and polymorphism would add more rules, so we would need to decide whether their benefits justify the added complexity.

## Simple pseudocode example

The following example illustrates a possible design. It is pseudocode, not syntax currently supported by our language.

```text
class Student {
    private score

    method addPoints(points) {
        score = score + points
    }

    method getScore() {
        return score
    }
}
