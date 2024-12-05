# Arrays II & Callbacks

## Array find

Wanneer je de `.find(callback)` method op een array aanroept, krijg je het eerste item terug dat overeenkomt met de door jou opgegeven voorwaarde. Als er geen items zijn gevonden, krijg je `undefined` terug.

**Voorbeeld:**
```JS
const names = ["Sam", "Alex", "Charlie"];

const result = names.find(function(name) {
  return name === "Alex";
});
console.log(result); // "Alex"
```
De callback controleert of `name === "Alex"` is. Bij het eerste item dat voldoet ("Alex") stopt `.find()` met zoeken en retourneert dit item.

**Voorbeeld met getallen:**
```JS
const numbers = [9, 5, 14, 3, 11];

const firstNumberAboveTen = numbers.find(function(number) {
  return number > 10;
});
console.log(firstNumberAboveTen); // 14
```
Hier voldoet 14 als eerste aan de conditie `number > 10`, dus stopt `.find()` met zoeken.

### Verschil tussen `.filter() en `.find()

- `.filter()` retourneert altijd een array, zelfs als geen enkel item voldoet (de array is dan leeg).
- `.find()` retourneert alleen het eerste item dat aan de conditie voldoet, of `undefined` als er geen match is.

**Bijvoorbeeld:**
```JS
const numbers = [9, 5, 14, 3, 11];

// .filter() retourneert een array
console.log(numbers.filter(function(number) {
  return number >= 12;
})); // [14]

// .find() retourneert het eerste matchende item
console.log(numbers.find(function(number) {
  return number >= 12;
})); // 14
```
**Als geen enkel item voldoet:**
```JS
const numbers = [9, 5, 14, 3, 11];

// .filter() retourneert een lege array
console.log(numbers.filter(function(number) {
  return number >= 15;
})); // []

// .find() retourneert undefined
console.log(numbers.find(function(number) {
  return number >= 15;
})); // undefined
```
**Belangrijkste verschillen:**

**Returns:**
- `.filter()`: altijd een array.
- `.find()`: het eerste matchende item of `undefined`.

**Zoekproces:**
- `.find()` stopt zodra een match is gevonden.
- `.filter()` controleert alle items en verzamelt alle matches in een array.
