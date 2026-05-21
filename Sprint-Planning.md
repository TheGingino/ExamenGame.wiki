# Sprint Planning

## **Sprint 1:**
### Wat er gepland staat
* Grid System
  * Een grid script met variablen voor hoe hoog en hoe breed het gaat zijn met een cellSize optie
  * Er is ook een background tile die wordt geinstantiate met de size van de grid en een offsetX om hem perfect neer te zetten
* Tile System
  * Een Scriptable Object class met variabelen voor de Sprite en een Enum met de types van de Tiles
  * Tiles spawnen op de grid en er ze spawnen alleen op de grootte van het grid om makkelijk grote of kleine levels te maken.
  * Ze kunnen niet spawnen met een automatische Match.
* Match Detectie
  * Moet de tiles naast de geswapte tiles kunnen checken
  * Delete de tiles waar 3 of meer van dezelfde soort naast elkaar staan
* Swap Mechanics
  * Je kan Verticaal en Horizontaal swipen
  * De tiles worden terug gezet naar de originele positie als er geen match is
* Shuffle System / Deadlock
  * Zodra er geen mogelijkheid meer is om een match te maken shufflet de tiles op de grid.
* Chain Reactions
  * Meerdere matches achter elkaar kunnen maken
* Basis van Enemy
  * De Enemy bevat health
* Main Menu
  * 2 knoppen om te spelen of te stoppen en een knop voor de Options
* Level Selection Screen
  * Knoppen om Levels te spelen
  * Placeholder art

### Verdeling:
* Gino: De Grid en Tile System [US](https://trello.com/c/vyBe17fx/6-tile-system), Match Detectie [US](https://trello.com/c/YzonBzqi/2-match-detectie), Swap Mechanic [US](https://trello.com/c/0o371CDp/3-swap-mechanic), Chain Reaction.
* Kiana:Level Selection Screen [US](https://trello.com/c/JwefY9kA/11-level-slection). 
* Juul:Main Menu [US](https://trello.com/c/YnoH6epS/10-start-scherm), Options menu [US](https://trello.com/c/tTcWbxly/96-us-options-menu)
* Nikki: Poging 1 Shuffle System/ Deadlock [US](https://trello.com/c/hJfY5rel/4-schuffel-systeem-deadlock-systeem)

## **Sprint 2:**
### Wat er gepland staat:
* Tile falling
  * Als er tiles breken vallen de tiles naar beneden op de plek waar de andere kapot zijn gegaan
  * Zodra er nieuwe tiles spawnen vallen ze van boven naar beneden op een plek waar ze terecht kunnen.
* Damage health system
  * De player heeft Health
  * De Enemy heeft Health
  * Er is een functie om damage te nemen en damage te doen.
* Abilities
  * een Enum die 4 opties heeft voor Health, Shield, Attack of SpecialAttack
  * na matches maken met een soort bouwt er een charge op
  * als de charge vol is kan je de ability gebruiken en daarna gaat het leeg
  * je kan charges opbouwen om meerdere te doen.
* Enemy
  * De enemy kan aanvallen en heeft een gebonden animatie
  * De enemy kan damage nemen
  * er is een functie die bepaalt hoeveel damage er gedaan wordt bij de Speler.
* Usable item
  * Een bomb die een 3x3 area delete op de grid
  * Je kan de Bomb bewegen naar de grid
  * heeft een quantity die je kan instellen zodat je er niet te veel hebt
  * als je niet de grid raakt gaat hij terug naar zijn plek
  * Zodra je de bomb pakt komt er een pijl die je wijst naar de grid, voor duidelijkheid dat je het daarop gebruikt.
* Turn based system
  * Na elke 5 turns valt de enemy jouw aan
  * Turn gaat omlaag als je een swipe maakt die matcht
* win state
  * Als de enemy dood is komt er een win screen met 2 knoppen
  * als je verliest komt er een lose screen
  * de text op de ui verandert op basis als je wint of niet
* Safe System
  * Instelbare Array met alle Levels.
  * heeft een Index die mee gaat met de array en zet alles boven het getal op locked
* Tutorial
  * een Tutorial in de vorm van Pagina's waar je door kan gaan naar de volgende en terug
  * elke pagina bevat een ander onderdeel van de game

### Verdeling:
* Gino: Tile Gravity [US](https://trello.com/c/DgFVveGc/91-tile-gravity), Usable Item [US](https://trello.com/c/KrWcvcID/47-item), Safe System [US](https://trello.com/c/0K3scg4k/28-save-system), Progress Reset [US Reset](https://trello.com/c/yykTcf9S/46-progress-resetter)
* Kiana: Tutorial om je het spel uit te leggen, ![Tutorial][https://trello.com/c/CXaSmYeN/27-tutorial] 
* Juul: Enemy [US Enemy Health](https://trello.com/c/BaDKoA1M/31-boss-battle-health) , [US Enemy](https://trello.com/c/jilbKU0e/30-boss-battle-enemy)
* Nikki: Abilities [Health](https://trello.com/c/BaDKoA1M/31-boss-battle-health)[Shield](https://trello.com/c/y103jP2B/33-boss-battle-shield)[Damage](https://trello.com/c/ajZHxiPJ/32-boss-battle-attack)[Special](https://trello.com/c/AvrEjEMM/34-boss-battle-special-attack), Player, [US Player Health]() [US Player](https://trello.com/c/DpLX4Dox/29-boss-battle-player)

## **Sprint 3:**
### Wat er gepland staat
* Deadlock
  * Simuleert de mogelijke matchen gebasseerd op te tiles die ernaast
  * als er niks mogelijk is delete hij de hele grid
  * zodra alles weg is spawnen ze opnieuw in vanaf boven
* Level Selection Swipe
  * De Level Screen heeft een 3D background
  * Je kan swipen om het object naar boven of beneden te bewegen.
  * Er zijn klikbare 3D buttons die gelinkt staan aan hun levels.
* Energy Points
  * elke 5 turns heb je 3 points om te gebruiken tegen de enemy of om jezelf te shielden of healen.
  * Nadat de Enemy klaar is met zijn turn reset het terug naar 3 bruikbare points.
* Stire Ability Points Visuals
  * als de charge vol is komt er een rood streepje dat een charge voorstelt
* Ability Points Fill Bar
  * Zodra je tiles delete komt er een holographic charge effect op de button
  * Hij vult van onder naar boven
  * De fill verandert gebasseerd op hoeveel matches je op dat moment hebt gemaakt
* Shield bar
  * Als je op de Shield button klikt ben je voor een paar turns invincible
  * zodra je erop klikt wordt jouw health bar blauw en komt er een icoontje ernaast.
  * als de turns voorbij zijn wordt je healthbar weer rood en kan je weer damage krijgen
* Tutorial
  * Een update naar de originele Tutorial die gemaakt is
  * er zijn afgemaakte paginas voor de tutorial
  * De tutorial is ingekort, omdat er feedback was over dat het te lang was

* SFX
  * als je aanvalt is er geluid
  * als je aangevallen wordt komt er een slash geluid
  * er is background muziek
  * als er tiles kapot gaan komt er een soort explosie geluid
  * als je een charge gebruikt komt er een use geluid
* VFX
  * Als je tiles matcht is er een VFX die speelt voordat hij kapot gaat
  * Als je aanvalt komt er een slash effect


### **Verdeling**:
* Iedereen: Github en Trello aanvullen
* Gino: Deadlock system [US](https://trello.com/c/hJfY5rel/4-schuffel-systeem-deadlock-systeem) , Bug Fixes 
* Juul: SFX [US](https://trello.com/c/msVUSBKd/94-sfx) , VFX [US](https://trello.com/c/j9oJ6YCq/95-vfx), Ability Point Visuals , Bug Fixes
* Kiana: Updated Tutorial [US](https://trello.com/c/CXaSmYeN/27-tutorial)
* Nikki: Energy Points [US](https://trello.com/c/FcmxatCk/77-energy-points)
