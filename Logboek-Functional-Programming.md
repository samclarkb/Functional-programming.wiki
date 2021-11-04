## **dag 1 (maandag 25-10-21):**
Vandaag was het de eerste dag van de Tech Track. We zijn de dag begonnen met een kleine introductie over hoe de aankomende periode eruit gaat zien. Het is mij nog niet helemaal duidelijk wat de bedoeling is van alle vakken, maar wat ik ervan begrijp is het semester opgedeeld in drie vakken waar je totaal negen studiepunten voor kan halen. 
Na de introductie zijn er supportgroepen gevormd en hebben de supportgroepen kennis met elkaar gemaakt. een supportgroep is een groep van ongeveer zes studenten waarmee je de aankomende zes weken mee gaat samenwerken. Binnen de supportgroepen hebben we even doorgenomen wat iedereen zijn niveau is binnen het vak.


## **dag 2 (dinsdag 26-10-21):**
We zijn de dag begonnen met een korte recap van Blok tech. Hierin zijn de volgende zaken behandeld: Node.js, Terminal, Npm, Javascript. Ik schrok een beetje omdat ik merkte dat mijn kennis betreft Javascript niet goed genoeg is en voor mijn gevoel beduidend minder was dan de rest. Het werd mij duidelijk dat ik gaande weg de Tech Track zelf onderzoek moet doen naar Javascript. Hiervoor heb ik een Pagina aangemaakt in mijn wiki genaamd [notitites](https://github.com/samclarkb/Functional-programming/wiki/Notities). Op deze pagina documenteer ik al mijn bevindingen rondom Javascript.

Samen heb ik met een paar leden van mijn supportgroep de locale json file opgehaald in Javascript. De onderstaande code zorgt ervoor dat de json file wordt opgehaald.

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
Vandaag kwam ik erg moeilijk van start. Ik wist eigenlijk niet zo goed wat ik wil opschonen in de dataset, laat staan dat ik weet hoe ik de dataset moet opschonen. Ik heb toen besloten om wat informatie op te zoeken betreft veel voorkomende array methods. Dit omdat ik merkte dat je deze methods erg bruikbaar zijn bij het opschonen en manipuleren van data. [Hier ](https://github.com/samclarkb/Functional-programming/wiki/Notities#array-methods) vind je een overzicht van mijn bevindingen. 

Nu ik meer wist over array methods wilde ik een poging wagen om een functie te schrijven die doet aan data cleaning. Mijn doel is om de antwoorden die bestaan uit meerde antwoorden, op te schonen. Dit wil ik doen door de antwoorden in een array te zetten. Na wat research lijkt split() de beste manier te zijn. Het lukt me nu om van een string een array te maken. Het lukt me alleen nog niet om deze functie toe te passen op de dataset.

```Js
const split = 'Hello World. How are you doing?'     
const splittest = split.split(' ', 3).                 
console.log(splittest)
```

## dag 4 (donderdag 28-10-21):
De afgelopen dagen merkte ik dat ik voor mijn gevoel achter op de rest begon te raken. Het probleem waar ik voornamelijk tegen aan loop is dat ik niet weet waar ik naar moet zoeken. De reden van dit probleem is denk ik mijn beperkte kennis over Javascript. Ik heb daarom besloten om vandaag naar Robert te gaan en het met hem te hebben over de problemen die ik ervaar. Robert gaf aan, gezien mijn achtergrond, dat het niet gek is dat ik er zoveel moeite mee heb en dat ik me daardoor niet moet laten ontmoedigen. Robert gaf ook aan dat iedereen wordt beoordeeld op zijn eigen voortgang

Na de korte presentatie van gister over functional programming is het mij nog niet helemaal duidelijk wat het verschil is tussen functional en object oriented programming. Wegens deze reden heb ik me verder verdiept in het onderwerp. Via deze [link](https://github.com/samclarkb/Functional-programming/wiki/Notities#functional-programming) kom je bij mijn bevindingen van functional programming.

## dag 5 (vrijdag 29-10-21):
We zijn de dag begonnen met een korte uitleg over debugging en refactoring. Ik vond het fijn om te zien dat ook iemand zoals Robert tegen dezelfde problemen aan loopt als ik. Dit gaf me weer wat vertrouwen en motivatie. De afgelopen dagen heb ik veel geleerd over Javascript en ik vind dat het vandaag tijd is om het te proberen toe te passen op mijn eigen code.

Na wat 'geklooid' te hebben is mij eindelijk iets gelukt. Het stelt niet veel voor, maar ik krijg het nu voor elkaar om een value in alleen kleine letters weer te geven. 

```js
function removeCapitals(data) {
	for (let i = 0; i < data.length; i++) { // door < data.length mee te geven zeg je dat de functie door de hele dataset heen loopt
		data[i]['Wat is je favoriete windrichting?'] = // hier geef ik aan om welke vraag het gaat
			data[i]['Wat is je favoriete windrichting?'].toLowerCase() // Met .toLowerCase zet ik het om naar alleen kleine letter
	}
} 
```
Nadat er vandaag eindelijk iets gelukt is, heb ik meer vertrouwen in volgende week. Mijn plan voor volgende is om iedere dag tot laat op school te blijven, zodat ik altijd iets kan vragen aan of studenten of leraren. Het is dan ook mijn voornemen om volgende week veel meer vragen te stellen dan dat ik deze week gedaan heb. Ik ben anders bang dat ik weer te lang voor mijn scherm sta te staren zonder dat er iets nuttigs gebeurd. Ik heb ook met Lotte afgesproken om naast elkaar te zitten tijdens het werken op school. Ik heb dit met Lotte afgesproken, omdat wij een beetje op het zelfde niveau zitten qua kennis.

## dag 6 (maandag 01-11-21):
Nieuwe week, nieuwe kansen. Vorige week werden we voor mijn gevoel erg in het diepe gegooid en hier had ik veel moeite mee. Om eerlijk te zijn had ik verwacht dat we les zouden krijgen over Javascript, maar in plaats hiervan wordt er voornamelijk uitgegaan van zelfstudie. Dit is voor mij een tegenvaller, omdat mijn kennis van Javascript zeer beperkt is. Ik krijg al snel het gevoel dat ik door de bomen het bos niet meer zie en dit werkt erg frustrerend. 
Ik heb hier samen met Suus en Robert vorige week goede gesprekken over gehad en dit heeft mij mentaal erg geholpen. Ik vond het vooral fijn dat ze aangaven dat ze studenten ook beoordelen op voortgang, dit gaf mij nog wel hoop om het vak _functional programming_ te halen.

we hebben vandaag twee presentaties/college's gehad, eentje die ging over API's en eentje ging over documentatie op Github. Aan het gastcollege over Github heb ik erg veel gehad. Ik heb nauwelijks ervaring met het schrijven van documentatie op Github, dus vond ik het erg fijn om hier een uitgebreide presentatie over te krijgen. Na het gastcollege ben ik naar huis gegaan en ben ik gelijk aan de slag gegaan met het schrijven van de wiki/readme met de tips van Deanna in het achterhoofd.

Ik heb het ook voor elkaar gekregen om een externe API in te laden. Ik wilde graag iets doen met muziek, omdat ik van muziek houd en omdat ik al een aantal ideeën in gedachte had voor een eventuele visualisatie. In eerste instantie heb ik mij gericht op de genius API. Na een tijdje rotzooien kwam ik erachter dat je een authorization code nodig had voor deze API en op afraden van Suus heb ik afgezien van deze API. Een medestudent (Lotte) vertelde dat ze ook bezig was met muziek API en zij gaf aan de last.fm API te gebruiken. Deze API is veel minder complex en zeker voor een beginneling zoals ik, lijkt mij dit een veel betere keuze. [Hier](https://github.com/samclarkb/Functional-programming#readme) vind je de link naar mijn Readme.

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

Ik heb vandaag code comments toegevoegd aan mijn code om ervoor te zorgen dat ik niet vergeet wat ik heb gedaan. Het schrijven van de comments doe ik ook om mezelf te testen of ik nog begrijp wat voor code ik heb geschreven. Na het schrijven van de code comments was ik opgelucht omdat ik alles nog begreep, alleen vond ik dat de code zeker nog wel een paar functions miste.

Naar aanleiding van dit gemis ben ik gaan kijken naar wat voor functions ik nog eventueel kan toevoegen. Het stoorde mij dat mijn berekening refereert naar een cijfer dat niet afgerond is. En omdat het cijfer een gemiddeld aantal keer dat iemand naar een artiest heeft geluisterd moet voorstellen, Leek mij het wel zo logisch om dit cijfer af te ronden. Na wat onderzoek gedaan te hebben kwam ik er al gauw achter dat ik de method _Math.round_ nodig had. Hier onder zie je een aantal voorbeelden van wat ik heb geprobeerd.

```js
console.log(`De gemiddelde ${Math.round(data.name)} luisteraar heeft naar ${data.playcount / data.listeners
} nummers geluisterd van ${Math.round(data.name)}`
```

```js
console.log(Math.round`De gemiddelde ${data.name} luisteraar heeft naar ${data.playcount / data.listeners} nummers geluisterd van ${data.name}`
```

Na lang ermee gezeten te hebben ben ik naar Suus gegaan om samen tot een oplossing te komen. Het probleem zat hem erin dat ik de hele string wilde afronden, maar dat kan natuurlijk niet. Ik heb het opgelost door de berekening in een const te zetten en vervolgens Math.round toe te passen op alleen de berekening.

```js
const gemiddelde = data => {
	data.artists.artist.forEach(data => {
		let berekening = data.playcount / data.listeners
		console.log(
			`De gemiddelde ${data.name} luisteraar heeft naar ${Math.round(
				berekening
			)} nummers geluisterd van ${data.name}`
		) // Ik deel hier het totale aantal streams door het totaal aantal verschillende listeners, zodat ik het gemiddelde aantal nummers per luisteraar krijg
	})
}
```

Nu wilde ik de output ook nog sorteren op chronologische volgorde. Ik kwam er al gauw achter hoe ik de cijfers in chronologische volgorde kan zetten, alleen was het voor mij een opgave om dit toe te passen op de externe API. 
Hieronder een voorbeeld van hoe je cijfers op chronologische volgorde kan zetten.

```js
const vergelijking = (a, b) => {
        // < 0, a komt vooraan 
        // 0, blijft hetzelfde
        // > 0 b komt vooraan
	return a - b
}
const cijfers = [5, 9, 3, 10, 1, 4, 12]

cijfers.sort(vergelijking)

console.log(cijfers)
```

Na redelijk lange tijd heb ik een manier gevonden om de functie toe te passen op de dataset van de API. Tijdens het schrijven van de functie kwam ik er ook achter dat ik een andere functie had geschreven die meerdere taken had. Dit voldoet niet aan de eisen van functional programming, dus heb ik dit ook gelijk aangepast. 
code incl. code comments:

```js
const gemiddelde = data => {
	data.artists.artist.forEach(data => {
		data.average = data.playcount / data.listeners
		// Ik deel hier het totale aantal streams door het totaal aantal verschillende listeners, zodat ik het gemiddelde aantal nummers per luisteraar krijg
	})
}

const sorteren = data => {
	// functie voor het
	data.artists.artist.sort((a, b) => b.average - a.average) // ik doe zet b voor a, omdat ik het hoogste cijfer bovenaan de lijst wil hebben.
}

const printen = data => {
	data.artists.artist.forEach(data => {
		console.log(
			`De gemiddelde ${data.name} luisteraar heeft naar ${Math.round(
				data.average
			)} nummers geluisterd van ${data.name}`
		)
	})
}
```

## dag 9 (donderdag 04-11-21):
Ik ben vandaag begonnen met het verwerken van mijn feedback die ik gister van een aantal mede studenten heb gekregen. Zo heb ik de rubric van het vak in de Readme gezet ter verduidelijking. Op aanraden van een student heb ik ook een paar van namen van functions aangepast. De student zei terecht dat mijn functions geen duidelijk namen hebben. Ze gaf me als tip om een function de letterlijke functie als naam te geven. Op deze manier vergeet je nooit waarvoor de functie bedoeld is.

printen = dataPrintenNaarDeConsole.       
gemiddelde = gemiddeldeBerekenen.    
sorteren = sorterenVanHoogNaarLaag.   

Daarna heb ik mijn code comments nog eens goed bestudeerd. Dit heb ik gedaan om me zo goed mogelijk voor te bereiden op de beoordelingsgesprekken van morgen. Ik heb de code comments ook aangepast op een manier dat een leek ook weet wat er gebeurd in mijn code. Tijdens het bestuderen van mijn code viel mij ook op dat het gemiddelde pas wordt afgerond wanneer de console.log plaats vindt. Het lijkt mij een beter idee om de Math.round in de _berekening_ functie te zetten. Je wilt de data niet manipuleren in dezelfde function als waarin de return/console.log plaats vind. Dit voldoet niet aan functional programming en mocht je de data ergens anders nog nodig hebben is het in dit geval niet afgerond.

Nieuwe oplossing:

``` js
const gemiddeldeBerekenen = data => {
	data.artists.artist.forEach(data => {
		// Ik maak hier een nieuwe property genaamd average aan
		// Ik deel hier het totale aantal streams door het totaal aantal verschillende listeners, zodat ik het gemiddelde aantal nummers per luisteraar krijg
		data.average = data.playcount / data.listeners
		// Hier rond ik het gemiddelde af naar een rond getal
		data.average = Math.round(data.average)
	})
}
```

Hierna ben ik mijn Github langsgelopen om te kijken of er nog iets mist. Dit was naar mijn idee gelukkig niet het geval, dus was het voor mij tijd om mijn Github repo in te leveren. Na het inleveren heb ik me nog wel voorbereid op het beoordelingsgesprek. Dit heb ik gedaan door mijn Github repo een paar keer goed door te nemen.



