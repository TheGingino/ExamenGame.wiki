# De Eisen
* De game moet Match 3 als kern mechanic hebben
* De game moet een unieke twist hebben op het Match 3 genre.
* De game is speelbaar op Android of IOS en heeft touch controls.
* Tenminste een speelbaar level.

# Design Keuzes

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
