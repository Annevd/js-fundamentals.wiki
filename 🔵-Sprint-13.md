# Conditions

Conditions in Javascript hebben de volgende blueprint:

```JS
if (condition) {
    //do something
}
```
**Bijvoorbeeld:**
```JS
const grade = 15;

if (grade >= 10) {
    console.log("Passing grade");
}
```

## Advanced If

Soms is het niet nodig om `else` te gebruiken.

**Bijvoorbeeld:**
```JS
function canVote(age) {
    if (age >= 18) {
        return true;
    }
    return false;
}
```

Als het resultaat voldoet aan de condition wordt `true` teruggegeven en stopt de functie. Als het resultaat niét aan de condition voldoet dan wordt alleen het stukje `return false;` teruggegeven.

- When you have an `if/else` condition that returns two different results, it is possible to drop the `else` keyword.
- **Always use triple equal `===` when comparing 2 values in JavaScript.**

## Returning Booleans

- When you're returning a boolean from a function, you can simplify your code by returning the boolean expression directly, without using an if statement.

**Bijvoorbeeld:**
 - In plaats van:
```JS
function isPassing(grade) {
    if (grade >= 10) {
        return true;
    } else {
        return false;
    }
}

isPassing(12);
```

- Schrijf je alleen:
```JS
function isPassing(grade) {
    return grade >= 10;
}
```
Dit is omdat `grade >= 10` op zichzelf al true of false teruggeeft, afhankelijk van de grade. Je hoeft het dan niet nog in een `if/else` statement te schrijven.

## Even & Odd

```JS
// even numbers
4 % 2 // 0
6 % 2 // 0
8 % 2 // 0
10 % 2 // 0

// odd numbers
3 % 2 // 1
5 % 2 // 1
7 % 2 // 1
9 % 2 // 1
```

Bij de even getallen is de division remainder altijd 0, en bij de oneven getallen 1.

Je kan ook hier een `if` condition gebruiken om te weten te komen of een getal even of oneven is.

## The ternary operator

Korte if conditions kunnen soms geschreven worden met de ternary operator. Dit is een kortere manier om een if...else statement te schrijven.

**Bijvoorbeeld:**

- In plaats van:
```JS
function evenOrOdd(number) {
    if (number % 2 === 0) {
        return "even";
    }
    return "odd";
}
```
- Schrijf je:
```JS
function evenOrOdd(number) {
    return (number % 2 === 0) ? "even" : "odd";
}
```

**Syntax:**
```JS
condition ? expressionWhenTrue : expressionWhenFalse
```

Het wordt afgeraden deze te gebruiken, omdat het je code een stuk onleesbaarder maakt.

# Arrays

Arrays in Javascript geven de mogelijkheid om meerdere elementen in dezelfde variabele op te slaan. Dit kunnen numbers, strings, booleans, arrays, objects en nog veel meer zijn. Deze kunnen mixed zijn in dezelfde array. 

**Bijvoorbeeld:**
```JS
const users = []; // empty array
const grades = [10, 8, 13, 15]; // array of numbers
const attendees = ["Sam", "Alex"]; // array of strings
const values = [10, false, "John"]; // mixed
```

## `.length` property

Je kan het aantal elementen in een array krijgen met de `.length` property.

**Bijvoorbeeld:**
```JS
[].length; // 0

const grades = [10, 8, 13, 15];
grades.length; // 4
```

> `.length` is een property en geen fucntie. Daarom staat er geen `()` achter. 

## Get element by index

