# De Eisen
* De game moet Match 3 als kern mechanic hebben
* De game moet een unieke twist hebben op het Match 3 genre.
* De game is speelbaar op Android of IOS en heeft touch controls.
* Tenminste een speelbaar level.

# Design Keuzes

## Game Engine keuze
We kozen ervoor om Unity te gaan gebruiken, omdat iedereen bekend is met Unity en niemand met Unreal Engine wilde gaan werken. De specifieke versie die wij hebben gebruikt is 2022.3.62f sinds de meeste mensen in het team die versie al hadden en omdat we die gebruikte voor de proef proeve

## Design keuzes voor het CombatSystem
**Auteur:** [Nikki van Wijngaarden]

Een van de belangrijkste ontwerpkeuzes in het combat systeem is dat zoveel mogelijk waarden instelbaar zijn via de Unity Inspector in plaats van hardcoded in de scripts. Dit geldt voor:

- De hoeveelheid schade, heal en shield die elke tile geeft bij een match
- De maximale meterwaarde per type
- Het maximum aantal charges per type
- De hoeveelheid schade en heal die elke ability uitvoert
- Het maximum aantal abilities dat per beurt gebruikt mag worden

Deze keuze is vanaf het begin van het project gemaakt omdat we als team het plan hadden om meerdere levels te maken. Om dat haalbaar te maken wilde ik zorgen dat iedereen in het team makkelijk waarden kon aanpassen zonder de scripts in te hoeven. Door alles via de inspector in te stellen hoef je geen programmeerkennis te hebben om de balans aan te passen je opent de scene, past een waarde aan en test het direct.

Uiteindelijk is het bij één level gebleven, maar de keuze was juist op het moment dat we die maakten. Als we wel meerdere levels hadden gemaakt had deze aanpak veel tijd bespaard tijdens het balancen en kon iedreen dingen aan passen en testen inplaats 1 persoon.

### Ability limiet per beurt

We hebben een limiet gezet op hoeveel abilities de speler per beurt kan gebruiken, standaard is dat 3. De reden daarvoor is dat het zonder limiet veel te makkelijk werd, je kon gewoon alle opgespaarde charges in één beurt gebruiken en de vijand was al dood voordat hij kon aanvallen. Na feedback van de opdrachtgever hebben we dit bevestigd en besloten om de limiet er definitief in te zetten.

Met de limiet moet je echt nadenken over wat je doet: ga je aanvallen, healen of toch je shield opbouwen? Wat ik hierbij ook meteen heb meegenomen is dat de limiet instelbaar is via de inspector. Als je de limiet aanpast, van 3 naar 2 of van 3 naar 4, past de UI automatisch mee naar het aantal abilities dat je per beurt kan gebruiken. Dit was weer een keuze vanuit hetzelfde idee als de rest van de inspector waardes: zodat we sneller levels konden maken en de game sneller konden balancen zonder de code in te hoeven.

### Koppeling tussen Match 3 en Combat

In de meeste Match 3 spellen match je tiles gewoon om punten te scoren of het bord leeg te maken, maar wij wilden dat elke zet echt iets betekende. Daarom hebben we de Match 3 direct gekoppeld aan het combat systeem. Elke tile op het bord staat voor een gevechtsactie: rode tiles vullen de aanvalsmeter op, groene tiles vullen de heal meter op, blauwe tiles vullen de shield meter op en gele tiles vullen de special meter op.

Door tiles te matchen spaar je dus langzaam je meters op totdat ze vol zijn en je een charge krijgt. Die charge kan je dan op een moment naar keuze gebruiken om een ability uit te voeren.

We hebben voor dit idee gekozen omdat het afwijkt van de traditionele Match 3 mechanic en het een stuk interessanter maakt voor de speler. In de meeste Match 3 games match je gewoon mindlessly wat er beschikbaar is en kijk je wat er gebeurt, maar wij wilden dat de speler echt na moest denken over wat hij doet. De inspiratie hiervoor kwam van een examengame die tijdens de uitleg werd laten zien waarbij een soortgelijke koppeling werd gebruikt, dat sprak ons meteen aan omdat je constant keuzes moet maken: ga je voor aanvallen, healen of je voorbereiden op de volgende aanval van de vijand?

De filler tiles die geen meters opladen maken dit nog uitdagender, want het bord is nooit volledig gevuld met nuttige tiles dus je moet ook omgaan met zetten die niets opleveren.

![CombatMeters](https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Nikki/cobatmeters.png)


## Grid System
Tijdens het maken van de grid system waren er meerdere dingen opgevallen, Als we het als UI element deden kwamen er complicaties met het swappen van de tiles en dat er geen 3D objecten gebruikt konden worden. Met World Objects waren er minder issues dus na het bespreken hebben ervoor gekozen dat de Grid een World Object te maken zodat we 3D objecten als tijdelijke Tiles konden gebruiken en later een meerlaags Tile te maken voor VFX en een groot TV scherm als background voor de Grid.

## Bomb
De bom had meerdere problemen, origineel zou het een UI element zijn die je kon draggen naar de grid en dan zou hij zijn werk doen als bom, maar dat ging niet zoals plan. Als UI element wilde het niet werken met de grid dat een World Object is. We kozen er toen voor om het ook een World Object te maken zodat het kan interacten met de grid. Toen dat gedaan was kwam er een nieuw probleem met het draggen, IPointers werkten niet omdat het niet de muis ging volgen. We kozen om een custom drag te maken om het probleem op te lossen en makkelijk bruikbaar zal zijn voor potentiele toekomstige Usable Items

## Energy Points
We hebben ervoor gekozen om de feedback te verwerken dat het spel makkelijk is als je de Abilities kan spammen dus we hebben toegevoegd dat je 3 Energy points kan gebruiken per 5 turns. Na het gebruik van de ability gaat er een Energy point omlaag en zodra jouw turn weer begint resetten de Energy Points en kan je er weer 3 gebruiken. Het geeft de speler meer uitdaging en dat je meer moet denken welke ability je gaat gebruiken. De spelers en de klant vinden dat fijner.

## Level Selection Screen
Om de Level Selection Screen interessanter te maken hebben we de keuze genomen om een ship als locatie te hebben en 3d buttons om op te klikken, daarnaast hebben we ook een swipe toegevoegd dat je van onder naar boven kan swipen om te zien waar de volgende levels naartoe wijzen. 

de buttons hebben een locked material en een unlocked material, de unlocked material is met bloed waardoor je ziet dat je de level ook hebt verslagen en welke nog niet. Daar kozen we voor omdat het dan makkelijk door te hebben was voor ons en de spelers. 

Ook om duidelijkheid te brengen voor de spelers hebben we er voor gekozen om op de eerste 3 levels een pijl omhoog te zetten sinds we alleen een boss battle hebben en geen andere levels

<img src="https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Design/LockedButton.png" width="40%">
<img src="https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Design/UnlockedButton.png" width="40%">