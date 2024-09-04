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