# Functioneel Design Document

---

## Inhoudsopgave

  - [Inhoudsopgave](#inhoudsopgave)
  - [1. Grid System](#1-grid-system)
  - [2. Tile Types](#2-tile-types)
  - [3. Tile Spawning](#3-tile-spawning)
  - [4. Tile Swapping](#4-tile-swapping)
  - [5. Tile Match Check](#5-tile-match-check)
  - [6. Deadlock System](#6-deadlock-system)
  - [7. Turn Based Rounds](#7-turn-based-rounds)
  - [8. Enemy Boss](#8-enemy-boss)
  - [9. Tile PowerUp Slider](#9-tile-powerup-slider)
  - [10. Screens](#10-screens)
    - [Start Screen](#start-screen)
    - [Level Selection Screen](#level-selection-screen)
    - [Death Screen](#death-screen)
    - [Win Screen](#win-screen)
    - [Tutorial Screen *(optioneel)*](#tutorial-screen-optioneel)

---

## 1. Grid System

Het spel speelt zich af op een rechthoekig grid. Het grid heeft een vaste breedte, hoogte en celgrootte die samen de speelruimte bepalen. Elke cel op het grid kan een Tile bevatten. de celgrootte past de scale van de grid aan zodat je hem perfect op je scherm kan zetten. Het heeft ook een functie waarbij je de positie van een Tile op de Grid kan vinden.

```mermaid

```


## 2. Tiles Types

Elke Tile heeft een type dat bepaalt hoe hij eruit ziet en hoe hij zich gedraagt. Het type wordt meegegeven als data aan de Tile zodat het spel altijd weet wat voor soort Tile er op een plek staat. Er zijn 5 tiles die verbonden zijn aan een een type en er is een type die bedoeld is als een filler. De filler kan niks terwijl de andere vier een charge geven aan de CombatMeter als ze kapot worden gemaakt met een match.
**De Tile Types zijn:**
- **Attack** → het icoon van een rood zwaart die de vijand aanvalt
- **Shield** → Een blauw schild om damage te verminderen
- **Heal** → Een groen kruis om health te krijgen
- **Special** → Een geel icoon die een krachtigere aanval doet.



## 3. Tile Spawning

Tiles spawnen op lege plekken in het grid in de vorm dat ze van boven naar beneden vallen. Bij de start van een level wordt het volledige grid gevuld zonder een animatie, zodat je gelijk kan beginnen met het spel. Wanneer Tiles verdwijnen na een match, worden de vrijgekomen plekken per rij direct weer opgevuld. Er spawnt nooit een Tile die direct een match vormt. De tiles kunnen ook niet spawnen boven de grid, omdat ze alleen op plekken kunnen spawnen in de grootte van het grid. Als de Tiles inspawnen nadat ze zijn vernietigd kunnen er geen matches gemaakt worden om problemen te voorkomen.

**Voorbeeld van hoeveelheid Tiles op de Grid:**
- **5x5 Grid** → 25 Tiles die spawnen van alle soorten
- **6x6 Grid** → 36 Tiles die worden ingespawnd


## 4. Tile Swapping

De speler verplaatst Tiles door ze te verwisselen met een aangrenzende Tile. Als de wissel geen match oplevert, schuift de Tile automatisch terug naar zijn originele positie. Alleen Tiles die grenzen aan de geselecteerde Tile kunnen gewisseld worden. Je kan de Tiles verwisselen door te klikken op Tile 1 en 2 en dan verwisselen ze ook van plek, of je kan een swipe doen op de tile naar de plek van waar je hem wilt hebben. 

**Voorbeeld van Positie verandering**
- Tile 1 → Tile 2
- Tile 2 → Tile 1


## 5. Tile Match Check

Zodra een swap is uitgevoerd, controleert het spel automatisch of er een match aanwezig is. Een match kan gemaakt worden van drie of meer Tiles van hetzelfde type. De posities van gematchte Tiles worden opgeslagen, waarna die Tiles worden verwijderd en nieuwe Tiles spawnen op de vrijgekomen plekken.

**Match principe:**
- Match → de gematchte tiles kan kapot en de tiles vallen naar beneden.
- Geen Match → De tile gaat terug naar zijn originele plek en er gebeurt niks.

***

## 6. Deadlock System

Het Deadlock systeem werkt door intern matches te simuleren en als het niet meer kan wordt het bord compleet verwijdert en dan spawnen er rij voor rij nieuwe Tiles op de beschikbare plekken. Terwijl de Deadlock bezig is kunnen er geen matches meer gemaakt worden zodat er geen problemen tevoorschijn komen. 

## 7. Tile Gravity

De Tiles vallen naar beneden als er onder die tiles een Match worden gemaakt en als die tiles kapot worden gemaakt. Ze vallen in een vorm van een smooth fall dat berekent wordt door een begin en eindpunt wordt berekent en dat hij dan met een delay naar beneden gaat vallen. ze kunnen niet overlappen met een tile die onder hun zit.

## 8. Turn Based Rounds

Het spel verloopt in beurten. Per beurt heeft de speler vijf sets om zetten te doen en matches te maken. Na die vijf sets voert de vijand een aanval uit. De hoeveelheid schade die de vijand doet hangt af van of de Block Slider vol is. Daarna begint een nieuwe beurt.


## 9. Enemy Boss

De vijand is een boss met een vaste set aan aanvallen. Elke beurt kiest de boss willekeurig één aanval uit zijn movepool. De schade van die aanval wordt beïnvloed door de Block Slider van de speler.


## 10. Tile PowerUp Slider

De speler heeft een PowerUp Slider die oplaadt naarmate er matches worden gemaakt. Wanneer de slider vol is, kan de speler een speciale move activeren via een knop of slider in de HUD. De Block Slider werkt op dezelfde manier en vermindert de schade van de boss wanneer hij vol is.


## 11. Screens

### Start Screen
Het eerste scherm dat de speler ziet. Bevat drie knoppen:
- **Play** → [Level Selection Screen](#level-selection-screen)
- **Options** → Opent het instellingenmenu
- **Quit** → Sluit het spel af


### Level Selection Screen
Scherm waar de speler een level kiest. Het aantal level-knoppen past zich automatisch aan op het totale aantal beschikbare levels.
- **Level [X]** → Start het gekozen level
- **Back** → [Start Screen](#start-screen)


### Death Screen
Wordt getoond wanneer de speler het level verliest. Er staat een tekst die aangeeft dat de speler heeft verloren.
- **Retry** → Herstart het huidige level
- **Menu** → [Start Screen](#start-screen)


### Win Screen
Wordt getoond wanneer de speler het level wint. Er staat een tekst die aangeeft dat de speler heeft gewonnen.
- **Retry** → Herstart het huidige level
- **Menu** → [Start Screen](#start-screen)


### Tutorial Screen *(optioneel)*
Een apart scherm dat uitlegt hoe het spel werkt. De speler krijgt stap voor stap uitleg over de belangrijkste mechanics zoals Tile Swapping, matches maken en hoe de sliders werken. Er zijn geen chains of complexe mechanics actief tijdens de tutorial.
- **Terug** → [Start Screen](#start-screen)

***

***

***
