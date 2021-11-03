## Async Await
Het gastcollege van Joost over async functions was voor mij niet genoeg om dit concept te begrijpen. Hieronder vind je mijn bevinden van het gastcollege van Joost en wat eigen onderzoek betreft async functions.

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

Het gebruik van functional programming is goed voor een aantal redenen:
- minder 'prone to error', omdat je minder afhankelijk bent van variabelen.
- De code is overzichtelijker, omdat je code is opgedeeld in verschillende componenten.
- Het testen van je code is makkelijker, omdat je minder tot niet afhangt van variabelen.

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
   console.log(item.name) // Je krijgt nu alle name's van alle items te zien 
})
```

De Some en de every methods licht ik niet uit op de manier waarop ik de bovenstaande functies uitlicht, omdat ik ze minder complex vind. Je gebruikt deze methods op de manier waarop je ook de: Map method, find method en filter method gebruikt.
- De some method kijkt of er binnen een array iets minimaal één keer voorkomt.
- De every method kijkt of iedere value binnen een array aan een bepaalde state voldoet.

[Deze](https://www.youtube.com/watch?v=R8rmfD9Y5-c) youtube tutorial heeft me geholpen bij het begrijpen van de meest gebruikte array methods.

## Linters
Op advies van Robert ben ik gaan kijken naar een linter die ik kan downloaden voor mijn code editor. Ik heb ervoor gekozen om ESlint te downloaden, omdat deze linter veruit het meest wordt gebruik voor Javascript.

Een Linter is een tool die je helpt om je code schoon, consistent en vrij van errors te schrijven. De linter waarschuwt je wanneer je iets verkeerds hebt geschreven binnen je code editor. Hij geeft je een waarschuwing d.m.v. een rode kronkellijn onder de betreffende code te zetten. Hieronder zie je een voorbeeld van hoe ESlint een error rapporteert.

![voorbeeld1](https://github.com/samclarkb/Functional-programming/blob/main/images/Schermafbeelding%202021-11-03%20om%2021.45.09.png)

ESlint laat ook zien waar in je projectfolder er zich nog errors bevinden.  
![voorbeeld1](https://github.com/samclarkb/Functional-programming/blob/main/images/Schermafbeelding%202021-11-03%20om%2021.45.18.png)


## Promise
Robert heeft het een keer tijdens een van zijn presentaties gehad over promises binnen Javascript. Ik begreep er toen helemaal niks van, maar ik hoor van studenten en leraren dat het wel een essentieel onderwerp binnen Javascript is. Vandaar dat ik hier zelf nog wat meer onderzoek naar gedaan heb.

De letterlijke vertaling van een promise is een belofte en dat is in feite ook wat een promise binnen Javascript inhoud. Een promise binnen Javascript is een stukje code die iets 'belooft' te doen in de nabije toekomst. Deze belofte kan resolved of rejected als resultaat hebben. Wanneer de promise is resolved is de 'belofte' nagekomen en wanneer de promise rejected is kan je de promise als mislukt beschouwen.

Een promise bevindt zich altijd in één van deze states:
- _pending_ in afwachting, de promise is nog niet succesvol beëindigt maar ook nog niet mislukt 
- _fulfilled_ promise is succesvol beëindigt 
- _rejected_ de promise is mislukt