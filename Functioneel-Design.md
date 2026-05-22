# Functioneel Design Document

---

## Wat is onze Game
Bio-Breach is een roguelike match 3 game die gemixt is met een TurnBased system die inspiratie heeft gehad van DeadCells voor de visuals en Slay The Spire voor de game mechanics. Je gebruikt de match 3 om charges op te bouwen om te kunnen aanvallen, healen of jezelf te shielden tegen een aanval van de vijand

## Gameplay video

[Link naar gameplay video](https://youtube.com/shorts/9PFY-KIGS2A?feature=share)

---

## 1. Grid System

Het spel speelt zich af op een rechthoekig grid. Het grid heeft een vaste breedte, hoogte en celgrootte die samen de speelruimte bepalen. Elke cel op het grid kan een Tile bevatten. de celgrootte past de scale van de grid aan zodat je hem perfect op je scherm kan zetten. Het heeft ook een functie waarbij je de positie van een Tile op de Grid kan vinden.

```mermaid
---
config:
  layout: elk
---
flowchart TD
    A([Start]) --> B[CreateGrid\nSpawn Quad per cell]
    B --> C[GetWorldPosition\nx,y → Vector2]
    B --> D[GetTile\nOverlapBox → Tile]
    B --> E[GetGridPosition\nworldPos → Vector2Int]
    D --> F[LayerMask Tile\nPhysics-based lookup]
```


## 2. De Tiles

Elke Tile heeft een type dat bepaalt hoe hij eruit ziet en hoe hij zich gedraagt. Het type wordt meegegeven als data aan de Tile zodat het spel altijd weet wat voor soort Tile er op een plek staat. Er zijn 5 tiles die verbonden zijn aan een een type en er is een type die bedoeld is als een filler. De filler kan niks terwijl de andere vier een charge geven aan de CombatMeter als ze kapot worden gemaakt met een match.
**De Tile Types zijn:**
- **Attack** → het icoon van een rood zwaart die de vijand aanvalt
- **Shield** → Een blauw schild om damage te verminderen
- **Heal** → Een groen kruis om health te krijgen
- **Special** → Een geel icoon die een krachtigere aanval doet.

```mermaid
---
config:
  layout: elk
---
classDiagram
    class Tile {
        -TileSO tileData
        -bool canBeSwapped
        +TileSO _tileData
        +SetType(TileSO) void
        +DestroyTile() void
        +Highlight() void
    }
    class TileSO {
        +int HealAmount
        +int DamageAmount
        +int ShieldAmount
        +int specialAttackAmount
        +Sprite tileSprite
        +TileType tileType
        -OnEnable() void
    }
    class TileType {
        <<enumeration>>
        Normal
        Heal
        Shield
        Damage
        Special
    }
    Tile --> TileSO : has
    TileSO --> TileType : uses
```



## 3. Tile Spawning

Tiles spawnen op lege plekken in het grid in de vorm dat ze van boven naar beneden vallen. Bij de start van een level wordt het volledige grid gevuld zonder een animatie, zodat je gelijk kan beginnen met het spel. Wanneer Tiles verdwijnen na een match, worden de vrijgekomen plekken per rij direct weer opgevuld. Er spawnt nooit een Tile die direct een match vormt. De tiles kunnen ook niet spawnen boven de grid, omdat ze alleen op plekken kunnen spawnen in de grootte van het grid. Als de Tiles inspawnen nadat ze zijn vernietigd kunnen er geen matches gemaakt worden om problemen te voorkomen.

**Voorbeeld van hoeveelheid Tiles op de Grid:**
- **5x5 Grid** → 25 Tiles die spawnen van alle soorten
- **6x6 Grid** → 36 Tiles die worden ingespawnd

```mermaid
---
config:
  layout: elk
---
flowchart TD
    A([Awake]) --> B[Wire GridSystem\nTileGravity · Transform]
    C([Start]) --> D[SpawnInitialTiles\nfor every x,y]
    D --> E[SpawnDirect x,y\nGetNonMatchingTile → Instantiate → Register]
    E --> F[GetNonMatchingTile\nLoop until WouldMatch = false]
    G([FillColumn col, count\ncalled by MatchTiles or Bomb]) --> H[Spawn above grid top\nstacked positions]
    H --> I[EnqueueTile → TileGravity]
```

## 4. Tile Swapping

De speler verplaatst Tiles door ze te verwisselen met een aangrenzende Tile. Als de wissel geen match oplevert, schuift de Tile automatisch terug naar zijn originele positie. Alleen Tiles die grenzen aan de geselecteerde Tile kunnen gewisseld worden. Je kan de Tiles verwisselen door te klikken op Tile 1 en 2 en dan verwisselen ze ook van plek, of je kan een swipe doen op de tile naar de plek van waar je hem wilt hebben. 

**Voorbeeld van Positie verandering**
- Tile 1 → Tile 2
- Tile 2 → Tile 1

```mermaid
---
config:
  layout: elk
---
flowchart TD
    A([Update called every frame]) --> B[HandleClickSwap]
    A --> C[HandleDrag]

    B --> B1{isSwapping or\ninputDisabled or\nisDragging?}
    B1 -->|yes| B2([Skip])
    B1 -->|no| B3{MouseButtonDown?}
    B3 -->|no| B2
    B3 -->|yes| B4[Raycast → get clicked tile]
    B4 --> B5{firstTile == null?}
    B5 -->|yes| B6[Set firstTile]
    B5 -->|no| B7{secondTile == null\nand different tile?}
    B7 -->|no| B2
    B7 -->|yes| B8{AreAdjacent?}
    B8 -->|no| B9[ResetSelection]
    B8 -->|yes| B10[StartCoroutine Swap]

    C --> C1{isSwapping or\ninputDisabled?}
    C1 -->|yes| C2([Skip])
    C1 -->|no| C3{Touch input?}
    C3 -->|yes| C4[Handle TouchPhase\nBegan / Moved / Ended]
    C3 -->|no| C5[Handle Mouse\nDown / Hold / Up]
    C4 --> C6[TryBeginDrag or\nTryCompleteDrag]
    C5 --> C6

    C6 --> C7{AreAdjacent?}
    C7 -->|no| C8([Wait])
    C7 -->|yes| B10

    B10 --> D[Animate swap visually\nLerp positions]
    D --> E[Update _TileGrid]
    E --> F{HasMatches?}
    F -->|no| G[Reverse animation\nRestore grid]
    G --> H[ResetSelection]
    F -->|yes| I[TriggerMatchCheck\nRegisterSwap]
    I --> H
    H --> A
```

## 5. Tile Match Check

Zodra een swap is uitgevoerd, controleert het spel automatisch of er een match aanwezig is. Een match kan gemaakt worden van drie of meer Tiles van hetzelfde type. De posities van gematchte Tiles worden opgeslagen, waarna die Tiles worden verwijderd en nieuwe Tiles spawnen op de vrijgekomen plekken.

**Match principe:**
- Match → de gematchte tiles kan kapot en de tiles vallen naar beneden.
- Geen Match → De tile gaat terug naar zijn originele plek en er gebeurt niks.

***

## 6. Deadlock System

Het Deadlock systeem werkt door intern matches te simuleren en als het niet meer kan wordt het bord compleet verwijdert en dan spawnen er rij voor rij nieuwe Tiles op de beschikbare plekken. Terwijl de Deadlock bezig is kunnen er geen matches meer gemaakt worden zodat er geen problemen tevoorschijn komen. 

```mermaid
---
config:
  layout: elk
---
flowchart TD
    A([CheckForMatches]) --> B[GetMatchingTiles\nScan horizontal + vertical triplets]
    B --> C{matches.Count >= 3?}
    C -->|no| Z([Done])
    C -->|yes| D[ResolveMatches coroutine\nPause gravity]
    D --> E[Tally per TileType\nHeal / Damage / Shield / Special]
    E --> F[CombatMeter.Instance.Add]
    F --> G[Destroy matched tiles]
    G --> H[ApplyGravityContinuously]
    H --> I[FillColumn per cleared column]
    I --> J[Resume gravity]
    J --> A
```


## 7. Tile Gravity

De Tiles vallen naar beneden als er onder die tiles een Match worden gemaakt en als die tiles kapot worden gemaakt. Ze vallen in een vorm van een smooth fall dat berekent wordt door een begin en eindpunt wordt berekent en dat hij dan met een delay naar beneden gaat vallen. ze kunnen niet overlappen met een tile die onder hun zit.

<img src="https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Gino/TIleGravity.png" width="75%">

## 8. Turn Based Rounds

De game speelt zich in turns af waarin je in een round 5 moves heb om iets te doen binnen in je turn. Als de turn voorbij is. Is het de enemies beurt om aan te vallen. Alle progress die je maakt op abilities hou je vast wanneer de turn voorbij is zodat je met techniek moet spelen. Enemy damage is iets van randomized van 1 tot 5 damage. 

<img src="https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Kiana/TurnManagerVisualSheet.png" width="80%">

<img width="80%" height="80%" alt=""/>

## 9. Combat System
**Auteur:** [Nikki van Wijngaarden]

Het Combat System koppelt de Match 3 gameplay direct aan het gevechtssysteem. Door Tiles te matchen bouwt de speler charges op voor verschillende abilities. Deze abilities kunnen gebruikt worden om schade te doen, jezelf te healen of jezelf te beschermen tegen aanvallen van de vijand.

Er zijn vier verschillende soorten combat Tiles die allemaal verbonden zijn aan een ability. Wanneer een speler een match maakt van een bepaald type Tile, wordt de bijbehorende meter opgeladen. Zodra deze meter vol is krijgt de speler een charge die gebruikt kan worden voor een ability.

De speler kan meerdere charges tegelijk opslaan zodat abilities tactisch gebruikt kunnen worden tijdens een gevecht. De normale filler Tiles geven geen charges en zijn bedoeld om het spel moeilijker te maken zodat de speler niet constant abilities kan gebruiken.

Elke ability heeft een eigen knop in de HUD. Zodra een speler een charge heeft opgebouwd wordt de knop actief en kan de speler de ability gebruiken wanneer hij dat wilt. Wanneer alle charges op zijn moet de speler opnieuw matches maken om de ability weer beschikbaar te maken.

De Special ability werkt anders dan de andere abilities. Deze ability kan maar één keer per gevecht gebruikt worden. Nadat de speler hem gebruikt heeft wordt hij permanent uitgeschakeld voor de rest van het gevecht. Hierdoor moet de speler goed nadenken over het juiste moment om hem te gebruiken.

Om te voorkomen dat spelers abilities kunnen spammen zit er een limiet op hoeveel abilities gebruikt kunnen worden per beurt. De speler kan standaard maximaal drie abilities gebruiken tijdens één beurt. Zodra de volgende beurt begint wordt deze limiet weer gereset.

Het Combat System zorgt ervoor dat iedere match belangrijk is en dat de speler constant keuzes moet maken tussen aanvallen, verdedigen, healen of sparen voor een sterkere aanval.

![Combat Visual sheet for Functional disign](https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Nikki/VisualSheetCombatSystemFD.png)

## 10. Enemy Boss Behaviour
Maak matches, verzamel ability charges en versla de enemy

### Attack
De vijand valt de speler aan na elke 5 zetten. De schade wordt willekeurig bepaald en ligt tussen de 1 en 5 damage. Lagere damagewaarden hebben hierbij een grotere kans om gerold te worden.



<img width="1200" height="900" alt="EnemyDamage" src="https://github.com/user-attachments/assets/f0b04c47-e9f3-4098-afc4-d8a8f34ce37e" />



### Health
De enemy heeft een eigen healthbar. De speler kan de enemy aanvallen met een normale attack of een special attack. Wanneer de speler een ability gebruikt, gaat de healthbar van de enemy omlaag. Zodra de healthbar leeg is, gaat de enemy dood en wint de speler het level.


<img width="240" height="426" alt="Win" src="https://github.com/user-attachments/assets/187fa60b-6a08-4031-83a6-7116bd62ca2c" />

## 11. Player Behaviour
De speler heeft toegang tot 4 verschillende abilities: Attack, Shield, Heal en Special Attack. Deze abilities moet de speler gebruiken om de enemy te verslaan. Door matches te maken, worden de abilities opgeladen. Zodra een ability volledig is opgeladen, kan de speler deze gebruiken.


### Attack
Door de rode tiles met een zwaard erop te matchen, wordt de Attack ability opgeladen. Zodra deze volledig is opgeladen, wordt de attack move vrijgespeeld. Door op de knop te drukken met hetzelfde rode zwaard als op de match tiles, activeert de speler de move. De enemy ontvangt vervolgens 5 damage.

<img width="240" height="426" alt="Damage" src="https://github.com/user-attachments/assets/f864a334-01b0-4342-84ab-79db484fae76" />


### Shield
Door de blauwe tiles met een schild erop te matchen, wordt de Shield ability opgeladen. Zodra deze volledig is opgeladen, wordt de shield move vrijgespeeld. Door op de knop te drukken met hetzelfde schild als op de match tiles, activeert de speler de move. De speler ontvangt vervolgens een shield dat de eerstvolgende 5 damage van de enemy zal blokeren.

### Heal
Door de groene tiles met een kruis erop te matchen, wordt de Heal ability opgeladen. Zodra deze volledig is opgeladen, wordt de heal move vrijgespeeld. Door op de knop te drukken met hetzelfde kruisals op de match tiles, activeert de speler de move. De speler krijgt vervolgens 5 health terug.

<img width="240" height="426" alt="Heal" src="https://github.com/user-attachments/assets/8eba4382-d555-4bbc-9318-b8302b3cb0b8" />

### Special attack
Door de gele tiles met een cirkel erop te matchen, wordt de Special Attack ability opgeladen. Zodra deze volledig is opgeladen, wordt de special attack move vrijgespeeld. Door op de knop te drukken met hetzelfde gele cirkel-symbool als op de match tiles, activeert de speler de move. De enemy ontvangt vervolgens 10 damage.


## 12. Tile PowerUp Slider

De speler heeft een PowerUp Slider die oplaadt naarmate er matches worden gemaakt. Wanneer de slider vol is, kan de speler een speciale move activeren via een knop of slider in de HUD. De Block Slider werkt op dezelfde manier en vermindert de schade van de boss wanneer hij vol is.

## Bomb
De bom zou vrij simpel moeten werken als je hem vastpakt en begint te slepen komt er een visuele indicatie dat je naar de grid moet bewegen. Wanneer je de bom hebt gesleept naar de grid verwijdert hij een 3x3 gebied dat daarna opnieuw wordt opgevuld. Als je hem hebt losgelaten gaat de bom terug naar zijn plek op de UI of hij wordt uit gezet, omdat je dan geen bom meer kan gebruiken.

<img src="https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Gino/BombLogic.png" width="70%">


## 13. Screens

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
Wordt getoond wanneer de speler het level wint. Er staat een tekst die aangeeft dat de speler heeft gewonnen. Er zijn ook twee knoppen die je of het level opnieuw laat spelen of dat je naar de level selection screen gaat
- **Retry** → Herstart het huidige level
- **Menu** → [Level Selection Screen](#level-selection-screen)


### Tutorial Screen
Een apart scherm dat uitlegt hoe het spel werkt. De speler krijgt stap voor stap te horen hoe het spel in elkaar zit en wat met elkaar te maken heeft. het is een soort boekje waar je door bladzijdes heen klikt om de volgende stap te horen. je kan ook terug gaan als je de vorige pagina opnieuw wilt lezen.
- **Skip** → Skipt de tutorial en zet hem uit
- **Previous** → Gaat terug naar de vorige pagina
- **Next** → Gaat naar de volgende pagina van de tutorial
