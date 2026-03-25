# Functioneel Design Document

---

## Inhoudsopgave

1. [Grid System](# 1. Grid System)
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

# 1. Grid System
Het spel speelt zich af op een rechthoekig grid. Het grid heeft een vaste breedte, hoogte en celgrootte die samen de speelruimte bepalen. Elke cel op het grid kan een Tile bevatten.

# 2. Tile Types
Elke Tile heeft een type dat bepaalt hoe hij eruit ziet en hoe hij zich gedraagt. Het type wordt meegegeven als data aan de Tile zodat het spel altijd weet wat voor soort Tile er op een plek staat.

# 3. Tile Spawning
Tiles spawnen op lege plekken in het grid met een black hole-effect zodat het visueel aantrekkelijk oogt. Bij de start van een level wordt het volledige grid gevuld. Wanneer Tiles verdwijnen na een match, worden de vrijgekomen plekken direct weer opgevuld. Er spawnt nooit een Tile die direct een match vormt.

# 4. Tile Swapping
De speler verplaatst Tiles door ze te verwisselen met een aangrenzende Tile. Als de wissel geen match oplevert, schuift de Tile automatisch terug naar zijn originele positie. Alleen Tiles die grenzen aan de geselecteerde Tile kunnen gewisseld worden.

# 5. Tile Match Check
Zodra een swap is uitgevoerd, controleert het spel automatisch of er een match aanwezig is. Een match is een aaneengesloten reeks van drie of meer Tiles van hetzelfde type. De posities van gematchte Tiles worden opgeslagen, waarna die Tiles worden verwijderd en nieuwe Tiles spawnen op de vrijgekomen plekken.

# 6. Deadlock System
Als er geen geldige zetten meer mogelijk zijn op het board, shufflet het board automatisch. De speler kan dan niet meer zetten totdat de shuffle klaar is. De shuffle zorgt er altijd voor dat er daarna geldige zetten beschikbaar zijn. Een Tile Limiter houdt bij of er nog zetten mogelijk zijn.

# 7. Turn Based Rounds
Het spel verloopt in beurten. Per beurt heeft de speler vijf sets om zetten te doen en matches te maken. Na die vijf sets voert de vijand een aanval uit. De hoeveelheid schade die de vijand doet hangt af van of de Block Slider vol is. Daarna begint een nieuwe beurt.

# 8. Enemy Boss
De vijand is een boss met een vaste set aan aanvallen. Elke beurt kiest de boss willekeurig één aanval uit zijn movepool. De schade van die aanval wordt beïnvloed door de Block Slider van de speler.

# 9. Tile PowerUp Slider
De speler heeft een PowerUp Slider die oplaadt naarmate er matches worden gemaakt. Wanneer de slider vol is, kan de speler een speciale move activeren via een knop of slider in de HUD. De Block Slider werkt op dezelfde manier en vermindert de schade van de boss wanneer hij vol is.

# 10. Screens
Start Screen
Het eerste scherm dat de speler ziet. Bevat drie knoppen: Play om naar de Level Selection te gaan, Options om de instellingen te openen en Quit om het spel af te sluiten.

# Level Selection Screen
Scherm waar de speler een level kiest. Het aantal level-knoppen past zich automatisch aan op het totale aantal beschikbare levels. Er is een Back knop om terug te gaan naar het Start Screen.

# Death Screen
Wordt getoond wanneer de speler het level verliest. Er staat een tekst die aangeeft dat de speler heeft verloren. De speler kan kiezen tussen Retry om het level opnieuw te spelen of Menu om terug te gaan naar het Start Screen.

# Win Screen
Wordt getoond wanneer de speler het level wint. Er staat een tekst die aangeeft dat de speler heeft gewonnen. De speler kan kiezen tussen Retry om het level opnieuw te spelen of Menu om terug te gaan naar het Start Screen.

# Tutorial Screen (optioneel)
Een apart scherm dat uitlegt hoe het spel werkt. De speler krijgt stap voor stap uitleg over de belangrijkste mechanics zoals Tile Swapping, matches maken en hoe de sliders werken. Er zijn geen chains of complexe mechanics actief tijdens de tutorial.