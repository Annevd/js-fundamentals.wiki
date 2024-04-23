# Strings pt.2 

## Substrings

Een substring is een deel of een gedeelte van een string. Bijvoorbeeld, "rain" is een substring van de string "brain", omdat je "regen" kunt krijgen door de laatste 4 characters te nemen.

Bij het werken met strings moet je vaak maar een paar characters van een string hebben in plaats van allemaal. Daarom gebruiken we de substring-methode.

## Substring signature

Bij het aanroepen van een substring kun je 2 parameters meegeven, namelijk `indexStart` en `indexEnd`.

**Voorbeeld:**
```JS
someString.substring(indexStart, indexEnd)`
```
- `indexStart`: the position of the first character you'd like to include
- `indexEnd`: the position of the first character you'd like to ignore

**Voorbeeld:**
```JS
const language = "JavaScript";
language.substring(1, 4); //"ava"
```

## Optional parameters

`indexEnd` is optioneel. Je kunt alleen `indexStart` doorgeven en het zal aannemen dat `indexEnd` gelijk is aan de lengte van de string.

**Voorbeeld:**
```JS
const language = "JavaScript";
language.substring(4); //"Script"
```

`indexEnd` is in dit voorbeeld dan 10.