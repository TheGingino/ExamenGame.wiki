# Functioneel Design Document

---

## Inhoudsopgave

1. [Grid System](#1-grid-system)
2. [Tile Types](#2-tile-types)
3. [Tile Spawning](#3-tile-spawning)
4. [Tile Swapping](#4-tile-swapping)
5. [Tile Match Check](#5-tile-match-check)
6. [Deadlock System](#6-deadlock-system)
7. [Turn Based Rounds](#7-turn-based-rounds)
8. [Enemy Boss](#8-enemy-boss)
9. [Tile PowerUp Slider](#9-tile-powerup-slider)
10. [Screens](#10-screens)
    - [Start Screen](#101-start-screen)
    - [Level Selection Screen](#102-level-selection-screen)
    - [Death Screen](#103-death-screen)
    - [Win Screen](#104-win-screen)
    - [Tutorial Screen](#105-tutorial-screen-optioneel)

---

## 1. Grid System

### Beschrijving
Het spel speelt zich af op een rechthoekig grid van tegels. Het grid bepaalt de speelruimte en de posities waar Tiles kunnen staan.

### Wat de speler ziet
- Een speelveld met een vaste indeling van rijen en kolommen
- Elke cel op het grid is altijd gevuld met een Tile (tenzij een spawn-animatie bezig is)

### Open punten
- [ ] Hoe groot is het grid? (bijv. 6x8, 7x7)
- [ ] Is het grid altijd zichtbaar of verdwijnt het naar de achtergrond?

---

## 2. Tile Types

### Beschrijving
Elke Tile heeft een bepaald type. Het type bepaalt hoe de Tile eruit ziet en of hij matcht met andere Tiles.

### Wat de speler ziet
- Tiles hebben een duidelijk visueel verschil per type (kleur, icoon, of vorm)
- Alleen Tiles van hetzelfde type kunnen met elkaar matchen

### Open punten
- [ ] Hoeveel verschillende Tile types zijn er?
- [ ] Wat zijn de namen / visuele stijlen van elk type?
- [ ] Is er een speciaal PowerUp Tile type?

---

## 3. Tile Spawning

### Beschrijving
Aan het begin van elk level wordt het hele grid gevuld met Tiles. Wanneer Tiles verdwijnen na een match, worden de lege plekken direct weer opgevuld met nieuwe Tiles.

### Wat de speler ziet
- Bij het starten van een level verschijnen alle Tiles met een black hole-effect (inzoom animatie)
- Na een match verschijnen nieuwe Tiles op de vrijgekomen plekken, ook met hetzelfde effect
- Er ontstaat nooit direct een match bij het spawnen van nieuwe Tiles

### Open punten
- [ ] Hoe snel speelt de spawn-animatie af?
- [ ] Vallen Tiles van bovenaf, of spawnen ze op de plek zelf?

---

## 4. Tile Swapping

### Beschrijving
De speler kan Tiles verplaatsen door ze te verwisselen met een aangrenzende Tile. Als de wissel geen match oplevert, schuift de Tile automatisch terug.

### Wat de speler ziet
- De speler selecteert een Tile en sleept hem naar een aangrenzende positie
- Als de wissel een match oplevert: de Tiles verdwijnen en nieuwe spawnen
- Als de wissel geen match oplevert: de Tile glijdt terug naar zijn startpositie

### Regels
- Alleen aangrenzende Tiles (horizontaal / verticaal) kunnen gewisseld worden
- Diagonaal wisselen is niet mogelijk

### Open punten
- [ ] Hoe selecteert de speler een Tile? (aanklikken, aanraken, ingedrukt houden)
- [ ] Hoe lang duurt de terugkeer-animatie?
- [ ] Kan de speler een swap annuleren voordat hij losgelaten wordt?

---

## 5. Tile Match Check

### Beschrijving
Na elke swap controleert het spel automatisch of er een match is. Een match is een rij of kolom van minimaal 3 Tiles van hetzelfde type.

### Wat de speler ziet
- Gematchte Tiles verdwijnen met een animatie
- De lege plekken worden direct gevuld met nieuwe Tiles (zie Tile Spawning)
- Als er geen match is, ziet de speler de Tile terugkeren (zie Tile Swapping)

### Regels
- Minimaal 3 Tiles van hetzelfde type aaneengesloten voor een geldige match
- Matches worden automatisch herkend — de speler hoeft dit niet aan te geven

### Open punten
- [ ] Gelden matches ook diagonaal?
- [ ] Wat gebeurt er als een nieuwe spawn direct een nieuwe match creëert? (cascade)
- [ ] Krijgt de speler score of bonusschade voor grotere matches (4+)?

---

## 6. Deadlock System

### Beschrijving
Als er geen geldige zetten meer mogelijk zijn op het board, grijpt het spel in zodat de speler altijd door kan spelen.

### Wat de speler ziet
- Wanneer er geen enkele match meer mogelijk is, wordt het hele board geshuffeld
- De speler krijgt een visuele indicatie dat er geshuffeld wordt
- Na de shuffle zijn er altijd geldige zetten beschikbaar

### Open punten
- [ ] Krijgt de speler een melding voordat het shufflen begint?
- [ ] Kost een shuffle de speler iets (bijv. een beurt of punten)?
- [ ] Hoe vaak kan er geshuffeld worden per level?

---

## 7. Turn Based Rounds

### Beschrijving
Het spel verloopt in beurten. Per beurt heeft de speler een aantal sets om zetten te doen, waarna de vijand aanvalt.

### Wat de speler ziet
- De speler heeft **5 sets** per beurt om Tiles te swappen en matches te maken
- Na de 5 sets valt de vijand aan (zie Enemy Boss)
- De schade van de vijand is lager als de Block Slider vol is (zie Tile PowerUp Slider)
- Daarna begint een nieuwe beurt

### Overzicht van een beurt
1. Speler speelt 5 sets (matches maken, sliders opladen)
2. Vijand kiest een aanval
3. Schade wordt berekend op basis van de Block Slider
4. HP wordt aangepast
5. Nieuwe beurt begint

### Open punten
- [ ] Wat telt precies als één "set"? (één swap, of één succesvolle match?)
- [ ] Hoe ziet de speler hoeveel sets hij nog heeft? (teller, voortgangsbalk)
- [ ] Is er een animatie of pauze bij de overgang naar de vijand fase?

---

## 8. Enemy Boss

### Beschrijving
De vijand is een boss met meerdere aanvallen. Elke beurt kiest de boss willekeurig één aanval uit zijn beschikbare set.

### Wat de speler ziet
- De boss voert elke beurt één aanval uit
- De speler kan van tevoren zien welke aanval de boss gaat uitvoeren *(open punt)*
- Elke aanval heeft een ander effect of een andere schadefactor

### Aanvallen (in te vullen)
| Aanval | Omschrijving | Effect op speler |
|--------|--------------|-----------------|
| *Aanval A* | *beschrijving* | *effect* |
| *Aanval B* | *beschrijving* | *effect* |
| *Aanval C* | *beschrijving* | *effect* |

### Open punten
- [ ] Hoeveel HP heeft de boss?
- [ ] Welke aanvallen heeft de boss precies?
- [ ] Ziet de speler welke aanval eraan komt (aankondiging)?
- [ ] Heeft de boss fases (gedraagt hij zich anders bij laag HP)?

---

## 9. Tile PowerUp Slider

### Beschrijving
De speler heeft een PowerUp Slider die oplaadt naarmate hij matches maakt. Als de slider vol is, kan de speler een speciale actie uitvoeren.

### Wat de speler ziet
- Een zichtbare slider of balk in de HUD die oplaadt bij elke match
- Wanneer de slider vol is, wordt een knop of indicator actief
- De speler activeert de PowerUp handmatig, waarna de slider leegloopt

### Soorten Sliders
Het spel heeft minimaal twee sliders:
- **PowerUp Slider** — activeert een speciale aanval
- **Block Slider** — vermindert schade van de boss bij activatie

### Open punten
- [ ] Wat is het exacte effect van de PowerUp?
- [ ] Hoe snel laadt de slider op per match?
- [ ] Activeert de PowerUp automatisch of handmatig?
- [ ] Zijn er meerdere PowerUp types gekoppeld aan verschillende Tile types?

---

## 10. Screens

---

### 10.1 Start Screen

### Beschrijving
Het eerste scherm dat de speler ziet wanneer het spel wordt opgestart.

### Wat de speler ziet
Een hoofdmenu met drie knoppen:

| Knop | Actie |
|------|-------|
| Play | Gaat naar het Level Selection scherm |
| Options | Opent het instellingenmenu |
| Quit | Sluit het spel af |

### Open punten
- [ ] Wat staat er op de achtergrond van dit scherm?
- [ ] Is er muziek of een intro-animatie?

---

### 10.2 Level Selection Screen

### Beschrijving
Scherm waar de speler een level kiest om te spelen.

### Wat de speler ziet
- Een knop per beschikbaar level
- Het aantal knoppen past zich aan op het totale aantal levels
- Een Back-knop om terug te gaan naar het Start Screen

| Knop | Actie |
|------|-------|
| Level [X] | Laad en start het gekozen level |
| Back | Terug naar Start Screen |

### Open punten
- [ ] Worden vergrendelde levels getoond (grijs/vergrendeld icoon)?
- [ ] Hoe worden levels ontgrendeld (lineair, of vrij te kiezen)?
- [ ] Wordt de beste score of voortgang per level getoond?

---

### 10.3 Death Screen

### Beschrijving
Getoond wanneer de speler het level verliest (HP bereikt nul).

### Wat de speler ziet
- Een tekst die aangeeft dat de speler heeft verloren
- Twee knoppen om verder te gaan

| Knop | Actie |
|------|-------|
| Retry | Herstart het huidige level |
| Menu | Terug naar het Start Screen |

### Open punten
- [ ] Wordt de behaalde score of voortgang getoond?
- [ ] Is er een animatie of geluidseffect bij het verliezen?

---

### 10.4 Win Screen

### Beschrijving
Getoond wanneer de speler het level wint (boss verslagen).

### Wat de speler ziet
- Een tekst die aangeeft dat de speler heeft gewonnen
- Twee knoppen om verder te gaan

| Knop | Actie |
|------|-------|
| Retry | Speel het huidige level opnieuw |
| Menu | Terug naar het Start Screen |

### Open punten
- [ ] Wordt er een score of beoordeling (bijv. sterren) getoond?
- [ ] Wordt het volgende level automatisch ontgrendeld?
- [ ] Is er een overwinningsanimatie?

---

### 10.5 Tutorial Screen *(optioneel)*

### Beschrijving
Een apart scherm dat de speler uitlegt hoe het spel werkt. Er zijn geen chains of complexe mechanics actief tijdens de tutorial.

### Wat de speler ziet
- Stap-voor-stap uitleg van de spelregels
- Mogelijk interactieve voorbeelden van swappen en matchen

### Te behandelen onderwerpen
- [ ] Hoe werkt Tile Swapping?
- [ ] Wat is een match en wat gebeurt er dan?
- [ ] Hoe werken de beurten?
- [ ] Wat doet de PowerUp Slider en de Block Slider?

### Open punten
- [ ] Is de tutorial interactief of alleen tekst/plaatjes?
- [ ] Kan de speler de tutorial overslaan?
- [ ] Wordt de tutorial alleen de eerste keer getoond?
