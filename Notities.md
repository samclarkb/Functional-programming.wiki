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

[Deze](https://www.youtube.com/watch?v=R8rmfD9Y5-c) youtube tutorial heeft me geholpen bij het begrijpen van de meest gebruikte array methods.


## Linters
Een Linter is in principe een tool die je 

## Promise