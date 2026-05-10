# CSS reflectie


## Day 1

* Vandaag heb ik gewerkt aan de carousel. Hierbij heb ik **alleen** css gebruikt voor de opdracht. Hierbij was de uitdaging om zonder geavanceerde Javascript code de carousel werkend te maken. Vooral bezig geweest met het werkend krijgen van de carousel en het stylen van de carousel. Ik ben veel nieuwe elementen tegengekomen, zoals het gebruik van 'markers'. Deze heb ik vervolgens toegepast in de code. Ik heb geleerd om css te gebruiken om elementen toe te voegen in html en vervolgens verder te stylen met css. Morgen worden de presentaties gehouden erover en wordt er uitgelegd wat ermee gedaan kan worden en hoe te gebruiken.

## Day 2

* Gewerkt aan de eindopdracht. Code file gemaakt en html/css toegevoegd. Ook eerste stappen gemaakt met de controle panel. De control panel voor een vliegtuig is gedeeltelijk gemaakt met animaties en interacties erbij. Vandaag vooral de content toegevoegd en styling toegepast. 

## Day 3

* Gewerkt aan het design en de selectors rechtgezet. Image toegevoegd voor de achtergrond, de achtergrond moet ook dynamisch mee bewegen gebaseerd op wat de gebruiker in de cockpit uitvoert. Verder gewerkt aan de animaties voor de knoppen.

## Day 4

* Gewerkt aan de UI van de controle scherm. Hierbij heb ik met behulp van de achtergrond de cockpit in elkaar gezet met ramen erbij. Ook is het nu mogelijk om vooruit te komen, als de **throttle** naar voren gehaald wordt. Dit wordt gedaan door **calc** te gebruiken en zo de image een stukje in de y-as te verplaatsen. Hierdoor geeft het een effect van vooruit gaan. Ook is er nu te zien hoe hard het vliegtuig gaat in de cockpit screen. Deze is ook gekoppeld aan de **throttle** doormiddel van een **counter-reset**. Verder is er gewerkt aan de radar van het scherm naast de **throttle**. Deze beweegt in graden rond en geeft de status weer. Ook verdwijnt deze weer als er een andere scherm wordt geopend. Hier is verder ook in detail gekeken naar de styling ervan en ook naar de animatie.

## Day 5 (extra dagje)

* Gewerkt aan de nesting en de @container gebruik. Ik heb de nesting gebruikt om netter de code te schrijven en goed bij elkaar te houden. De container heb ik gebruikt om de website schaalbaar te maken. Ook heb ik @mediagebruikt om de gehele alle elementen aan te spreken van het scherm. @media is vooral gebruikt om in de ":root" de variabele aan te passen op basis van scherm grootte. De @container is vooral handig om de elementen met verschillenden andere elementen te schalen. 

Verder heb ik gewerkt aan de interactie met verschillende knoppen. Het is nu mogelijk om de cockpit engine aan te zetten. Hierbij is vervolgens te zien dat de lichten aan gaan en dat de panel te gebruiken is om op te stijgen. Verder is er een nieuwe plaatje gegenereerd door "nano banana" van google, omdat online geen goede afbeeldingen te vinden zijn die een goede lane panoramische view hebben vanuit de landingsbaan omhoog.

Ook is er gewerkt aan de wiskundige kant van de CSS. Ik heb hierbij de "calc" functie vooral gebruikt om bijvoorbeeld korte dingen te laten berekenen zoals "100vh - 10em". Verder is de "calc" functie ook in combinatie met de "max" gebruikt. De "max()" geeft laat de hoogste waarde door. De "-80" wordt hier gebruikt om een threshold vast te stellen op 80 procent van de "throttle" power. 


<details>
<summary>Bijvoorbeeld</summary>
Als de "throttle" op een kracht zit van 20%, dan wordt daar 80% vanaf gehaald door de berekening. Hiermee kom je uit op -60% aan kracht. Uiteraard gaat de vliegtuig niet achteruit. De "0" voor de komma wordt dan de vervanger van de -60%. Dit komt doordat de "max()" kijkt naar welke een grotere waarde heeft. In dit geval is 0 groter dan -60 en gebeurt er niks met de y coördinaten van de runway.
</details>

`    background-position-y: calc(var(--runway-y) + (max(0, var(--thrust) - 80) * var(--runway-speed)));
`

## Day 6

* Gewerkt aan de animaties en de gehele UI van de cockpit. Ook meer schermen toegevoegd in de cockpit, deze schermen geven nu de informatie weer en kunnen ook van scherm veranderen met de (radio) knoppen.

* Ik heb de gears toegevoegd aan de cockpit. Deze kan geklikt worden met animatie. De reden van de animatie is om te laten zien dat de gear naar beneden of naar boven gaat.

* De nieuwe elementen zijn toegevoegd aan het licht aan en uit thema van de website. De cockpit wordt verlicht op het moment dat de engines van het vliegtuig aan gaan. 

* Een aantal bugs opgelost, zoals de "throttle" knop die niet schaalt op basis van dragging. Ook waren er een aantal visuele bugs, zoals de "image" die te ver uit het scherm vliegt op het moment van scherm schalen. De "image" bug is opgelost door de "@container" aan te passen. En het schaal probleem voor de "throttle" is opgelost door de nesting aan te passen en selectoren goed recht te zetten.

## Day 7

* Ik heb 1 voortgangsgesprek gemist, waardoor ik de opdracht moet inhalen. Wel heb ik feedback kunnen krijgen van de docent om verdere verbeteringen erin toe te passen. Zo heb ik als feedback gekregen, om 3d effecten te gebruiken. Hiermee wordt het effect gemaakt dat de controle panel op een controle tafel zit. De titel moet ook interactiever, door de thema te volgen. Ook was ik vergeten om de id gebruik geheel weg te halen, dit moet ook aangepast worden.

## Day 8

* Ik heb de feedback toegepast in mijn werk. Ik heb de id's weggehaald en vervangen door selectoren. Ook de titel is aangepast. Ik heb de 3D formatie toegepast en de titel, samen met de andere elementen, in 3D formaat gezet. De titel heb ik verder gestyled, waarbij ik de titel als een soort hanger boven in het scherm heb zitten. Deze begint te trillen op basis van de snelheid van het vliegtuig. Hoe sneller het vliegtuig, hoe meer beweging er plaats vindt titel.

## Day 9

* Titel verder rechtgezet en de elementen in 3D formaat geëxperimenteerd. Nu ook de theme switcher beter in terug laten komen. Hierbij veranderd de achtergrond in "rainbow runway". Ook de gehele cockpit krijgt de rainbow effect met zich mee, zodat het thema algeheel blijft.

## Day 10

* Finishing touches gedaan vandaag. Code opschoning en bugs oplossen. Ook heb ik de thema knop van plek veranderd, deze staat nu in de cockpit. Dit ook aan de hand van feedback. De reden hiervoor is dat de theme switcher ook een knop is en een interactie op het scherm aanpast. De control panel is hiervoor de juist plek.