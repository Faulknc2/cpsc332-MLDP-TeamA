# Procedures and Scope Reflection – Jacob Gainley
Procedures and functions. We propose that a procedure performs an action, such as printing a score, while a function returns a value that another part of the program can use. Each call gets its own parameters and local variables. When the call finishes, execution returns to the caller.
Variable scope. We propose static scope, which means a variable’s name is resolved based on where the function was defined. The function first looks for a local variable or parameter, then checks the surrounding scope. This lets a beginner trace a name by reading the code.
Parameter passing. We propose pass-by-value. When a function receives a number, its parameter gets a copy. The function can change that copy, and the caller’s original value stays the same.

let bonus = 2;

function addBonus(points) {
    points = points + bonus;  // Uses bonus from the surrounding scope.
    return points;            // Returns the updated local copy.
}

let score = 10;
print(addBonus(score));       // Prints 12.
print(score);                 // Prints 10.

