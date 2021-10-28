## **dag 1 (maandag 25-10-21):**

Introductie van de seminar en kennis gemaakt met mijn supportgroep.


## **dag 2 (dinsdag 26-10-21):**

We zijn de dag begonnen met een korte recap van Blok tech. Hierin werden de voldende zaken behandeld: Node.js, Terminal, Npm, Javascript. Hierna ben ik samen met een deel van mijn support groep gaan zitten en hebben we de Json file ingeladen. Hierna zijn we gaan kijken naar manieren om hoe we de dataset kunnen opschonen. Mijn doel is om de antwoorden die bestaan uit meerde antwoorden, op te schonen. Dit wil ik doen door de antwoorden in een array te zetten. Na wat research lijkt split() de beste manier te zijn. Het lukt me nog niet om de functie toe te passen op één speciefieke vraag die meerdere keren terugkomt. 

```Js
const split = 'Hello World. How are you doing?'     
const splittest = split.split(' ', 3).                 
console.log(splittest)
```
```Js
const test = fetch('./dataset.json') 
	.then(results => results.json()) 
	.then(data =>  
		data.map(function (item, index) {   
			console.log(item, index)   
		})    
	)    
```



## dag 3 (woensdag 27-10-21):

Tijdens het zoeken naar oplossingen kwam ik regelmatig functions tegen die async await gebruikte. Dit kwam mij bekend voor alleen wist ik niet meer hoe dit precies werkte. [Dit](https://www.youtube.com/watch?v=_8gHHBlbziw) youtube filmpje heeft mij geholpen bij het opschroeven van mijn kennis over async await.

Korte samenvatting Async await:
Normaal gesproken leest Javascript code chronologisch van boven naar beneden. In de onderstaande code zal

voert één taak per keer uit

```Js
console.log('hallo')
console.log('tot ziens')
```



## dag 4 (donderdag 28-10-21):

## dag 5 (vrijdag 29-10-21):





- dag 6 (01-11-21):

- dag 7 (02-11-21):

- dag 8 (03-11-21):

- dag 9 (04-11-21):

- dag 10 (05-11-21):

**-  week 2 recap:**



- dag 11 (08-11-21):

- dag 12 (09-11-21):

- dag 13 (10-11-21):

- dag 14 (11-11-21):

- dag 15 (12-11-21):

**-  week 3 recap:**
