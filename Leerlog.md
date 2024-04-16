# week 1

## 16 april 2024:

Vandaag ben ik begonnen met de eerste lessen van https://learnjavascript.online/.

### Basic functions

**Sum()**

```JS
function sum(x, y) {
    return x + y;
}
```
Met deze functie (_sum_) kun je twee waardes bij elkaar optellen. Hetzelfde geldt voor multiplication:

```JS
function sum(x, y) {
    return x * y;
}
```

**Returning the result:**

In Javascript _**moet**_ je iets teruggeven binnen de functie (bijvoorbeeld _**return**_). Vergeet je dit, dan komt je functie terug als "_**undefined**_".

Het keyword _**return**_ stopt en verlaat de functie ook.
Alles wat in de functie ná return komt wordt dan niet meer uitgevoerd.