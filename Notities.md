## Async Await

## Functional programming
Na de korte presentatie van Suus over functional programming is het mij nog niet helemaal duidelijk wat het verschil is tussen functional en object oriented programming. Wegens deze reden heb ik me verder verdiept in het onderwerp.

Functional programming bevat vooral pure functions. Een pure function voldoet minimaal aan twee eigenschappen. Ten eerste geeft een pure function altijd dezelfde waarde. Zo is een let per definitie geen pure function, omdat het met de tijd veranderd kan worden. Een pure function heeft ook geen zogenamade side-effcts. Dit wil eigenlijk zeggen dat de function maar een taak bevat.

De onderstaande code betreft een pure function.

``` js
function multiply(a, b) {
  return a * b;
}
```
In de onderstaande code zie je twee voorbeelden van impure functions. Het eerste voorbeeld is impure, omdat de functie afhangt van een variable. De tweede fucntion is ook impure, omdat de functie meerdere taken (side-effect) heeft.  

``` js
 because it causes a side-effect by logging to the console.

let heightRequirement = 46;

function canRide(height) {
  return height >= heightRequirement;
}

function multiply(a, b) {
  console.log('Arguments: ', a, b);
  return a * b;
}
```

Het gebruik van functional programming is goed voor een paar redenen.

- minder 'prone to error', omdat je minder afhankelijk bent van variabelen.

[Dit](https://opensource.com/article/17/6/functional-javascript) artikel heeft mij geholpen met het begrijpen van functional programming.

https://qvault.io/clean-code/benefits-of-functional-programming/

## Array Methods 
In de eerste week kwam ik veel methods tegen zoals: map, for Each & filter. Deze methods kwamen mij lichtelijk bekend voor, maar ik kon ze zelf niet toepassen. Dit heeft mij doen besluiten hier meer onderzoek naar te doen. Hieronder beschrijf ik per method wat ze inhouden en hoe ze toe te passen zijn.

Het onderstaande object gebruik als dataset voor de voorbeelden.
```js
const items = [
{name: 'book', price: 10}
{name: 'bike', price: 100}
{name: 'scooter', price: 1000}
]
```

**Filter method:**

Met de filter method schrijf je een functie waarbij je een true or false state meegeeft waardoor je een bepaald resultaat krijgt. In het onderstaande voorbeeld filter ik binnen de array alle items die duurder zijn dan 100 euro uit het object.
```js
const filteredItems = items.filter((item) => {
   return item.price <= 100 // Alle items die 100 euro of goedkoper zijn worden laten zien.
})

console.log(filteredItems)
```

**Map method:** 

Met de map function kan je de inhoud van een array manipuleren. De Map method gaat in het onderstaande voorbeeld binnen de array 'items' opzoek naar alle value's van name. De onderstaande code returnt een nieuwe array met alleen de name;'s van alle items.
```js
const ItemNames = items.map((item) => {
   return item.price 
})

console.log(ItemNames)
```
**Find method:** 

Met deze method kan je opzoek naar een specifiek object binnen een array. In de onderstaande code zoek ik een specifiek object door aan te geven welke value moet voldoen aan de key 'name'

```js
const foundItem = items.find((item) => {
   return item.name === 'book' // In de console log zou je nu het object 'book' moeten zien
})

console.log(foundItem)
```

**forEach method:** 

in tegenstelling tot de methods hierboven, returnt de forEach method niks. De forEach gaat in het onderstaande voorbeeld binnen de array 'items' opzoek naar alle value's van name. Het verschil met de map method is dat map een heel object returnt en forEach returnt alleen de value's

```js
items.forEach((item) => {
   console.log(item.name // Je krijgt nu alle name's van alle items te zien 
})
```

De Some, every, reduces en includes methods licht ik niet uit op de manier waarop ik de bovenstaande functies uitlicht, omdat ik ze minder complex vind. Je gebruikt deze methods op de manier waarop je ook de: Map method, find method en filter method gebruikt.

[Deze](https://www.youtube.com/watch?v=R8rmfD9Y5-c) youtube tutorial heeft me geholpen bij het begrijpen van de meest gebruikte array methods.


## Linters
Een Linter is in principe een tool die je 

## Promise