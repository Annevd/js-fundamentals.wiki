## Array forEach

Als je over items in een array wil loopen of itereren kun je dit doet met een `forEach` loop:

```JS
const grades = [10, 8, 13];

grades.forEach(function(grade) {
    // do something with individual grade
    console.log(grade);
});
```
De `.forEach(callback)` method geeft je de mogenlijkheid om de callback functie te runnen voor elk item in die array. 
Een callback is een functie definitie die doorgegeven wordt als een parameter naar een andere functie.

**Bijvoorbeeld:**
```JS
function(grade) {
    // do something with individual grade
    console.log(grade);
}
```
Deze callback functie krijgt een 'grade' en logs het naar de console. Dit is een functie definitie omdat het niet uitgevoerd word. Het definieert alleen het gedrag van de functie. 
Echter is deze functie definitie doorgegeven als een argument naar de `.forEach()` method:
```JS
grades.forEach(insert_callback_here);
```
Wanneer je de twee combineerd, als in, de functie definitie doorgeven als argument naar de `.forEach()` method, dan krijg je:
```JS
grades.forEach(function(grade) {
    // do something with individual grade
    console.log(grade);
});
```
En deze code zal elke grade van de grades array loggen naar de console. Dan krijg je:

```JS
10
8
13
```
Dus zo kan je de functie calls visualiseren:
```JS
// this is the callback
function(grade) {
    console.log(grade);
}
// call the callback with grade = 10 (grades[0])
console.log(grade); // will log 10
// call the callback with grade = 8 (grades[1])
console.log(grade); // will log 8
// call the callback with grade = 13 (grades[2])
console.log(grade); // will log 13
```
Zie hoe de functie definitie gecalled wordt voor elk item in de array!

Maar wie called het en verzorgd de verschillende values? Nou, dat doet Javascript! Jij verzorgt de callback (function definition) en geeft het door naar de `.forEach()` en Javascript doet de rest!

