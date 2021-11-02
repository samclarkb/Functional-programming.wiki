## **dag 1 (maandag 25-10-21):**

Vandaag was het de eerste dag van de Tech Track. We zijn de dag begonnen met een kleine introductie over hoe de aankomende periode eruit gaat zien. Het is mij nog niet helemaal duidelijk wat de bedoeling is van alle vakken, maar wat ik ervan begrijp is het semester opgedeeld in drie vakken waar je totaal negen studiepunten voor kan halen. 
Na de introductie zijn er supportgroepen gevormd en hebben de supportgroepen kennis met elkaar gemaakt. een supportgroep is een groep van ongeveer zes studenten waarmee je de aankomende zes weken mee gaat samenwerken. Binnen de supportgroepen hebben we even doorgenomen wat iedereen zijn niveau is binnen het vak.


## **dag 2 (dinsdag 26-10-21):**

We zijn de dag begonnen met een korte recap van Blok tech. Hierin zijn de voldende zaken behandeld: Node.js, Terminal, Npm, Javascript. Ik schrok een beetje omdat ik merkte dat mijn kennis betreft Javascript niet goed genoeg is. Het werd mij duidelijk dat we looping regelmatig gaan gebruiken aankomende periode, dus naar aanleiding hiervan heb ik deze tutorial bekeken om mijn kennis betreft looping in Javascript een beetje op te schroeven.

Bevindingen van de turotial:




Samen met mijn supportgroep hebben we vandaag ook de json file opgehaald in Javascript. De onderstaande code zorgt ervoor dat de json file wordt opgehaald.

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

Tijdens het zoeken naar oplossingen kwam ik regelmatig functions tegen die async await gebruikte. Dit kwam mij bekend voor alleen wist ik niet meer hoe dit precies werkte. [Dit] youtube filmpje heeft mij geholpen bij het opschroeven van mijn kennis over looping in Javascript.

Korte samenvatting van looping in Javascript:

I is een conventie die vaak gebruik wordt in for loops om aan

De uitkomst van de onderdstaande code is dat er vijf keer Hello world wordt logt in de console.

``` js
for (let i = 0; step < 5; i++) {
  console.log('Hello world');
}
```

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration
https://www.youtube.com/watch?v=Kn06785pkJg

Hierna ben ik samen met een deel van mijn support groep gaan zitten en hebben we de Json file ingeladen. Hierna zijn we gaan kijken naar manieren om hoe we de dataset kunnen opschonen. Mijn doel is om de antwoorden die bestaan uit meerde antwoorden, op te schonen. Dit wil ik doen door de antwoorden in een array te zetten. Na wat research lijkt split() de beste manier te zijn. Het lukt me nog niet om de functie toe te passen op één speciefieke vraag die meerdere keren terugkomt. 

```Js
const split = 'Hello World. How are you doing?'     
const splittest = split.split(' ', 3).                 
console.log(splittest)
```



## dag 4 (donderdag 28-10-21):

De afgelopen dagen merkte ik dat ik voor mijn gevoel achter op de rest begon te raken. Het probleem waar ik voornamelijk tegen aan loop is dat ik niet weet waar ik naar moet zoeken. De reden van dit probleem is denk ik mijn beperkte kennis over Javascript. Ik heb daarom besloten om vandaag naar Robert te gaan en het met hem te hebben over de problemen die ik ervaar. Het was een fijn gesprek waar ik veel uit heb kunnen halen. 

Na de korte presentatie van gister over functional programming is het mij nog niet helemaal duidelijk wat het verschil is tussen functional en object oriented programming. Wegens deze reden heb ik me verder verdiept in het onderwerp.

bevindingen:
Functional programming bevat vooral pure functions. Een pure function voldoet minimaal aan twee eigenschappen. Ten eerste geeft een pure function altijd dezelfde waarde. Een pure function heeft ook geen zogenamade side-effcts. Dit wil zeggen dat.

let is per definitie geen pure functions, omdat het met de tijd veranderd kan worden 

``` js
function multiply(a, b) {
  return a * b;
}
```
In de onderstaande code zie je twee voorbeelden van impure functions. Het eerste voorbeeld is impure, omdat de functie afhangt van een variable. En de tweede fucntion is impure, omdat de functie meerdere taken (side-effect) betreft.  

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

De voordelen van functional programming:
- minder 'prone to error', omdat je minder afhankelijk bent van variabelen.

[Dit](https://opensource.com/article/17/6/functional-javascript) artikel heeft mij geholpen met het begrijpen van functional programming.


## dag 5 (vrijdag 29-10-21):
We zijn de dag begonnen met een korte uitleg over debuggen en

De afgelopen dagen heb ik veel geleerd over Javascript en ik vind dat het vandaag tijd is om het te proberen toe te passen op mijn eigen code.


## dag 6 (maandag 01-11-21):
Nieuwe week, nieuwe kansen. Vorige week werden we voor mijn gevoel erg in het diepe gegooid en hier had ik veel moeite mee. Om eerlijk te zijn had ik verwacht dat we les zouden krijgen over Javascript, maar in plaats hiervan wordt er voornamelijk uitgegaan van zelfstudie. Dit is voor mij een tegenvaller, omdat mijn kennis van Javascript zeer beperkt is. Ik krijg al snel het gevoel dat ik door de bomen het bos niet meer zie en dit werkt erg frustrerend. 
Ik heb hier samen met Suus en Robert vorige week goede gesprekken over gehad en dit heeft mij mentaal erg geholpen. Ik vond het vooral fijn dat ze aangaven dat ze studenten ook beoordelen op voortgang, dit gaf mij nog wel hoop om het vak _functional programming_ te halen.

we hebben vandaag twee presentaties/college's gehad, eentje die ging over API's en eentje ging over documentatie op Github. Aan het gastcollege over Github heb ik erg veel gehad. Ik heb nauwelijks ervaring met het schrijven van documentatie op Github, dus vond ik het erg fijn om hier een uitgebreide presentatie over te krijgen. Na het gastcollege ben ik naar huis gegaan en ben ik gelijk aan de slag gegaan met het schrijven van de wiki/readme met de tips van Deanna in het achterhoofd.

Ik heb het ook voor elkaar gekregen om een externe API in te laden. Ik wilde graag iets doen met muziek, omdat ik van muziek houd en omdat ik al een aantal ideeën in gedachte had voor een eventuele visualisatie. In eerste instantie heb ik mij gericht op de genius API. Na een tijdje rotzooien kwam ik erachter dat je een authorization code nodig had voor deze API en op afraden van Suus heb ik afgezien van deze API. Een medestudent (Lotte) vertelde dat ze ook bezig was met muziek API en zij gaf aan de last.fm API te gebruiken. Deze API is veel minder complex en zeker voor een beginneling zoals ik, lijkt mij dit een veel betere keuze.

Ik laad de externe API op de zelfde manier in als hoe ik de locale json file vorige week in heb geladen. Het enige wat ik nu heb verandert is de locatie van waar de data opgehaald moet worden. In de link die ik fetch zie je de code: 05064fdc55f8c3320ca9ed2c12ae1fa4 staan. Dit is een persoonlijke code die je nodig hebt om data te kunnen fetchen van Last.fm. Je krijgt deze persoonlijke code wanneer je een account aanmaakt bij Last.fm

```js
const dataOphalen = () => {
	fetch(
		'http://ws.audioscrobbler.com/2.0/?method=chart.gettopartists&limit=10&api_key=05064fdc55f8c3320ca9ed2c12ae1fa4&artist?&format=json'
	) 
		.then(response => response.json())
		.then(data => {
			console.log(data)
		})
		.catch(err => {
			console.error(err) 
		})
}   
```

## dag 7 (dinsdag 02-11-21):
Vandaag was een goede dag!

De dag begon met een gastcollege van Joost Faber dat ging over asynchrone functions. Ik had hier al wel eens van gehoord en ik heb ook al wel eens met async await gewerkt, maar echt snappen deed ik het niet. Het was een vrij intensief en lang gastcollege. Ik had best wel wat moeite om de stof echt te snappen, maar na wat verder onderzoek is het mij nu gelukkig wel duidelijk. Vind [hier](https://github.com/samclarkb/Functional-programming/wiki/Notities#async-await) mijn aantekeningen/bevindingen van het gastcollege.

Na het gastcollege ben ik gelijk aan de slag gegaan met het bedenken van een concept voor het filteren van de dataset. Na zelf nagedacht te hebben en na wat gesprekken met mede studenten kwam ik op een idee. Uit de dataset haal ik o.a. op hoeveel verschillende luisteraars een specifieke artiest heeft en hoeveel aantal keer een artiest in totaal beluisterd is. Als ik het totaal aantal streams deel door het aantal verschillende luisteraars krijg je het gemiddelde aantal keer dat een luisteraar naar een specifieke artiest heeft geluisterd. Als je die cijfers van alle artiesten met elkaar vergelijkt krijgt je inzicht over wie de meest dedicated fans heeft.

Met de forEach method loop ik door de array en haal ik in dit geval het totaal aantal streams per artiest op. De backticks zorgen ervoor dat ik tekst mee kan geven met de value.

```js
const aantalKeerBeluisterd = data => {
	data.artists.artist.forEach(data => {
		console.log(`${data.name}, aantal keer beluisterd: ${data.playcount}`)
	})
}
``` 
Output:
Kanye West, aantal keer beluisterd: 462325305

De onderstaande code zorgt ervoor dat je het totaal aantal luisteraars van een artiest te zien krijgt
```js
const aantaLuisteraars = data => {
	data.artists.artist.forEach(data => {
		console.log(`${data.name}, aantal luisteraars: ${data.listeners}`)
	})
}
```
De onderstaande code deelt het totaal aantal streams door het totaal aantal verschillende luisteraars.
```js
const gemiddelde = data => {
	data.artists.artist.forEach(data => {
		console.log(`${data.name}, Gemiddelde: ${data.playcount / data.listeners}`)
	})
}
```

Ik ben van plan om verder te werken met deze dataset en dit concept, tijdens de aankomende twee vakken.

Ik liep ook al een paar dagen tegen het probleem aan dat ik mijn werk in vscode niet kon committen naar mijn Github repo. Ik heb mijn veranderingen de afgelopen dagen af en toe handmatig naar Github gestuurd door de folder te slepen naar mijn Github repo. Ik heb Robert vandaag gevraagd of hij er even naar wilde kijken. Het duurde zo'n twinitg minuten voordat hij het had opgelost, maar gelukkig is het hem gelukt. Uiteindelijk lag het aan de ssh (Secure Shell-protocolsuite) key. Zover ik het begrepen heb, zorgt de ssh key voor de verbinding tussen Github en je code editor.  

## dag 8 (woensdag 03-11-21):

## dag 9 (donderdag 04-11-21):





