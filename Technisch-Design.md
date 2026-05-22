# Match 3

<img src="https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Gino/match3.gif" width="45%">

<img width="80%" height="80%" alt="image_2026-05-20_095117165" src="https://github.com/user-attachments/assets/ac416481-c033-4a75-929f-6aac5223a37b" />




## GridSystem

Om de grid te maken heb ik een Width en Height variabel gemaakt die de grootte bepaald en een CellSize variable of de grid te vergroten of verkleinen zonder de ander aan te passen. Er is een GetWorldPosition functie die de locatie van de grid kan aanpassen. Er was een probleem met dat de grid te hoog werd geinstantiate dus ik heb een gridOffset toegevoegd aan de height waarde in de GetWorldPosition die de grid omlaag of omhoog kan zetten. je hebt ook een offset voor de background image zodat hij perfect mee gaat met de grid.

![Unity Inspector](https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Gino/GridSystem.png)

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

## Tiles

De Tiles zijn wat gebruikt wordt in het Match3 systeem, de tiles zijn wat je kan swappen en kapot maken om te winnen. Hij pakt de TileData om zn texture te geven en de andere waardes om de Abilities eraan te plakken. Hier wordt alleen een Background gezet die kan varieren van een aantal soorten door gebruik te maken van een Random.Range tussen 0 en de array size.

![TileSO](https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Gino/TileSO.png)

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

## Tile Spawning

Om de tiles te spawnen moest ik een link leggen met het GridSystem script om de width en height te pakken en met een For loop laat ik op elk punt een tile spawnen. Het enige waar een probleem in zat is dat er matches werden gemaakt tijdens de Initial Spawn van de tiles en hoe ik dat heb opgelost is door een WouldMatch simulatie te maken en die toe te voegen in de GetNonMatchingTile functie waar attempts worden gemaakt om te spawnen en de gekozen tiles worden doorgestuurd naar de Spawn Functies.

![Tile Spawning](https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Gino/TileSpawning.png)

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

## Tile Swapping

Hoe versie 1 en de start van de Tile Swapping was door met een IEnumerator tile 1 te klikken en dan tile 2 te klikken en dan verwisselen ze van plek. Als er dan geen match wordt gemaakt verwisselt hij terug van plek. om het mooi te maken heb ik een AnimateSwap toegevoegd die met Lerps te objecten beweegt met tijd. Er is ook een AreAdjacent bool functie die de afstand tussen a en b kijkt met een SwapDistanceThreshold om alleen boven je en naast je te kunnen swappen. de threshold staat op 1.25 omdat als het hoger is kan je diagonaal swappen en als het lager is accepteerd hij de tiles niet die naast je staat.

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

---

## NEW Swap Tiles
**Auteur:** [Nikki van Wijngaarden]

---

### Introductie

**SwapTiles** is het script dat alle spelersinvoer voor het wisselen van tegels op het match 3 grid afhandelt. De speler kan tegels op twee manieren wisselen: door een tegel naar een aangrenzende tegel te slepen, of door twee aangrenzende tegels achter elkaar aan te tikken.

Als een wissel ongeldige match oplevert, wordt deze automatisch teruggedraaid met een animatie, zodat de speler duidelijke visuele feedback krijgt.

Het script communiceert met:
- `MatchTiles`
- `GridSystem`
- `TileGravity`
- `TurnManager`

---

### Input Handling

Elk frame checkt de `Update()` twee dingen voordat er iets gebeurt: is er al een wissel bezig (`_isSwapping`), en is invoer uitgeschakeld door een ander systeem (`_inputDisabled`)? Als een van beide waar is, keert de methode onmiddellijk terug.

TouchInput heeft altijd prioriteit boven MouseInput. Als er aanrakingen actief zijn, wordt `HandleTouch()` uitgevoerd met de eerste aanraking. Alleen als er geen aanrakingen zijn, wordt `HandleMouse()` uitgevoerd.

| Method | Triggered when | What it does |
|--------|--------------|-------------|
| `OnPointerDown` | Vinger/muis ingedrukt | Slaat de tegel en schermpositie op |
| `OnPointerMove` | Vinger/muis beweegt | Controleert sleepdrempel en aangrenzende tegel |
| `OnPointerUp` | Vinger/muis losgelaten | Activeert tikwissel als er niet gesleept is |

---

### Shared Pointer State

Deze velden worden gedeeld tussen pointerState en gereset na elk gebaar:

| Field | Type | Purpose |
|------|------|--------|
| `_pointerTile` | GameObject | Tegel die initieel is ingedrukt |
| `_pointerDownPos` | Vector2 | Schermpositie bij indrukken |
| `_dragStarted` | bool | True na het overschrijden van de sleepdrempel |
| `_swapQueued` | bool | Voorkomt meerdere wissels per gebaar |

---

### Drag Swap

Tijdens het bewegen meet `OnPointerMove` de afstand vanaf `_pointerDownPos`. Zodra deze de `dragThreshold` overschrijdt, wordt `_dragStarted` op true gezet en is de sleepmodus actief voor de rest van dat gebaar.

Vanaf dat moment controleert elk frame of de cursor zich boven een tegel bevindt die aangrenzend is aan de `_pointerTile`. Aangrenzendheid wordt bepaald door de WorldSpaceDistance tussen de twee tegels te vergelijken met de `swapDistance`drempel (`swapDistanceThreshold`, standaard **1.1**). Op het moment dat een aangrenzende tegel wordt gevonden, wordt `_swapQueued` op true gezet en start de coroutine.

---

### Tap Swap

Als de pointer wordt losgelaten zonder dat de sleepmodus is geactiveerd, roept `OnPointerUp` `HandleTapSwap()` aan met de oorspronkelijk ingedrukte tegel. De methode volgt een eenvoudige twee-tikstroom:

- **Eerste tik** → opgeslagen in `_firstClickTile`. Er gebeurt nog niets.
- **Tweede tik op dezelfde tegel** → deselecteert deze door `_firstClickTile` op null te zetten.
- **Tweede tik op een aangrenzende tegel** → start de `Swap`-coroutine en wist `_firstClickTile`.

`_firstClickTile` wordt bewust niet gereset bij het loslaten van de cursor. Het blijft behouden tussen tikken zodat de speler kan indrukken, loslaten en dan opnieuw indrukken om het paar te voltooien. Het wordt alleen gewist wanneer een wissel plaatsvindt of dezelfde tegel twee keer wordt getikt.

---

### Swap Coroutine

Zowel drag als tapswap roepen dezelfde `Swap(tegelA, tegelB)` coroutine aan. Een coroutine loopt over meerdere frames, wat de vloeiende animatie mogelijk maakt. De coroutine doorloopt zes stappen in volgorde:


| Step | What happens |
|------|------|
|1. Lock input | `_isSwapping = true`. `MatchTiles.SetSwappingState(true)`. Geen nieuwe wissels kunnen starten. |
|2. Animate| `AnimateSwap` schuift beide tegels naar elkaars posities over 0,2 seconden. | 
|3. Update positions | Transformatieposities worden vastgezet en de `_TileGrid` array in `TileGravity` wordt bijgewerkt. |
|4. Validate | `MatchTiles.HasMatches()` controleert of de nieuwe posities een match opleveren. |
|5. Rollback | Als er geen match is: `AnimateSwap` speelt in omgekeerde volgorde, posities en raster worden hersteld. |
|6. Finish | `FinishSwap()` reset alle status. `TriggerMatchCheck()` start de matchafhandeling. Als geldig: `TurnManager.RegisterSwap()` wordt aangeroepen. |

Als een van de tegels halverwege de animatie wordt vernietigd (door een ander systeem), zorgen null checks in de coroutine ervoor dat `FinishSwap()` wordt aangeroepen en de coroutine netjes afsluit zonder te crashen.

---

### System flow

```mermaid
flowchart TD

A[Update] --> B{Input allowed?}
B -- No --> Z[Stop]
B -- Yes --> C{Touch or Mouse}

C --> D[Pointer Down]
C --> E[Pointer Move]
C --> F[Pointer Up]

%% DOWN
D --> G[Store selected tile]

%% MOVE (DRAG)
E --> H{Drag threshold reached?}
H -- No --> Z
H -- Yes --> I{Adjacent tile found?}
I -- Yes --> J[Start Swap]
I -- No --> Z

%% UP (TAP)
F --> K{Was dragging?}
K -- Yes --> Z
K -- No --> L[Handle Tap Swap]

L --> M{Second tap + adjacent?}
M -- Yes --> J
M -- No --> Z

%% SWAP FLOW
J --> N[Animate Swap]
N --> O[Update Grid]
O --> P{Match found?}

P -- No --> Q[Rollback Swap]
P -- Yes --> R[Confirm Swap]

Q --> S[Finish]
R --> S

S --> T[Trigger Match Check]
T --> U{Valid swap?}
U -- Yes --> V[Register Turn]
U -- No --> Z

V --> Z
```

---

## Tile Matching

Het was lastig om tiles te matchen en dan te laten Destroyen en het is gedaan door een List<Vector2Int> functie maken die GetMatchingTile heet die met een Hashset<Vector2Int> de matches opslaat. Hij doet voor beide Horizontaal en Verticaal een For loop met beide de width en height om de tiles naast je op tiles op te slaan en als a,b en c de zelfde soort zijjn worden ze toegevoegd aan de list. in de CheckForMatches pakt hij de matches en checkt of the count hoger of gelijk is aan 3 en als dat zo is verwijderd hij die tiles en spawnt nieuwe in en als er geen matches gemaakt kunnen worden verwijdert hij de grid. Matchende tiles worden verwijdert door gebruik te maken van een Dictionary en slaat daar de positie op van elke gematchte tile en die Destroyt hij dan. Na de Gravity en wachttijd spawnt hij nieuwe tiles gebaseerd op de hoeveelheid per column die verwijdert is. Het pakt ook de matches en checkt de tiledata om dat toe te voegen aan de Combat Meter.

### Deadlock
De deadlock is wat dat de grid verwijdert als er geen mogelijke matches gemaakt kunnen worden. Dat doet hij door een match te simuleren tussen de posities van de tiles om zich heen en die bindt hij aan een bool met de matches.Count en dan switcht hij ze terug en dat resultaat returnt hij. Die functie wordt daarna gebruikt om Horizontaal en Verticaal te checken en als er iets is returnt hij true en zo niet dan returnt hij false. en als het false is wordt de grid verwijdert en dan Instantiate het nieuwe tiles

<img src="https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Gino/Deadlock.gif" width="45%">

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
### Ontwikkelingsproces 
<Sup><sub>**Auteur:** [Nikki van Wijngaarden]</sub></sup>

Het implementeren van de deadlock was één van de lastigste onderdelen van het project. De detectie zelf  het simuleren van mogelijke matches werkte relatief snel, maar het probleem zat in wat er daarna moest gebeuren: het correct verwijderen van het volledige bord en het opnieuw spawnen van tiles zonder dat er bugs ontstonden.

Er waren meerdere problemen die tegelijk speelden. De deadlock triggerde wel maar het bord resetde niet goed, waardoor tiles op verkeerde posities bleven staan. Daarnaast spawenden nieuwe tiles achter de bestaande tiles in plaats van op de juiste gridposities, zoals te zien is in de gif hieronder. Dit zorgde er ook voor dat de grid de verkeerde tile data oppakte bij het swappen, waardoor swaps de foute tiles verwisselden of helemaal niet meer werkten.

![Deadlock Kinda Working](https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Nikki/DeadLock%20system%20kinda%20working.gif)

In de gif is te zien dat de deadlock zichzelf al probeerde op te lossen  het bord werd gereset maar de nieuwe tiles spawenden op de verkeerde posities waardoor het systeem daarna vastliep.

Omdat het maar niet wilde werken binnen het hoofdproject heb ik besloten om de deadlock in een apart testproject opnieuw op te bouwen, los van alle andere systemen. Zo kon ik precies zien wat er misging zonder dat andere scripts de boel beïnvloedden.

![Eigen testproject](https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Nikki/my%20try%20at%20everyting.gif)

Na veel pogingen heb ik besloten om de deadlock tijdelijk te laten voor wat het was en verder te gaan met andere features. ik heb dit besloten zodat ik meerdere afgeronde systemen kon laten zien tijdens het examen in plaats van vast te blijven zitten op één onderdeel. De deadlock is uiteindelijk wel werkend geïmplementeerd door Gino Schaap in het hoofdproject.

## Tile Gravity

Zodra de Tiles inspawnen vallen ze naar hun positie op de grid. Het vallen is gedaan door de grid te gebruiken en met een For loop de tiles te laten vallen maar de height heeft een -1 om te zorgen dat ze niet te hoog spawnen. Het checkt ook of er wat boven zit en laat die dan ook valle en breakt erna. De tiles die niet bewegen worden ook opgeslagen voor wanneer er iets onder de tiles breekt dat ze ook naar beneden vallen naar hun nieuwe positie. De fall wordt geanimeerd met een IEnumator die een Start en End positie pakken die hij in een While gebruikt die de duration pakt om hem in gedurende de duration te laten bewegen naar het eindpunt. De PurgeDestroyedTiles is om ze uit de Pending Gravity List te halen

<img src="https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Gino/TIleGravity.png" width="75%">

---

## Bomb PowerUp
De Bomb is bedoeld om een 3x3 gedeelte van de grid te breken als hij op de grid wordt gegooid. Dat werd gedaan om maar een stuk kapot te kunnen maken en niet het hele bord of een rij van de grid. Er was een probleem met het draggen van de Bomb, want hij wilde niet op de positie van je muis blijven, als UI element werkt het wel maar dan wilde hij niet interacten met de grid en om dat op te lossen heb ik de bomb een element in de wereld gemaakt en toen werkte het met de grid en met de muis door ook een gridoffset variabel erin te zetten.

![BombPowerup](https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Gino/Bomb.gif)
<img src="https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Gino/BombLogic.png" width="75%">


## Combat System
**Auteur:** [Nikki van Wijngaarden]

---

### Introductie
In ons match 3 game hebben we 5 tegels 4 van de tegels stellen een gevechtsactie voor. Het matchen van tegels van een bepaald type vult een bijbehorende meter. Zodra die meter vol is, krijgt de speler een lading die gebruikt kan worden om een vaardigheid uit te voeren. Dit systeem koppelt de match 3 gameplay rechtstreeks aan de combatloop.

---

### Tile Data
Elke tegel op het speelveld wordt gedefinieerd door een `TileSO` ScriptableObject. Dit bevat de sprite van de tegel, het type en de gevechtswaarden die de tegel bijdraagt wanneer deze gematcht wordt:

- **HealAmount**    how much the heal meter fills
- **DamageAmount**  how much the damage meter fills
- **ShieldAmount**  how much the shield meter fills
- **SpecialAmount** how much the special meter fills

De `TileType` enum definieert bij welke meter de tegel hoort: Heal, Shield, Damage, Special, en dan zijn er de normale tegels. Deze tegels zijn vullingstegels. De vultegels zijn er om het spel iets moeilijker te maken en te zorgen dat je niet altijd Abilitie Tiles kunt matchen.

---

### Combat Meter
De `CombatMeter` is een singleton die vier afzonderlijke meters beheert, één per tegeltype. Wanneer een match gemaakt wordt, verzamelt `MatchTiles` de gevechtswaarden van alle gematchte tegels en stuurt de totalen naar de meter via `CombatMeter.Add(TileType, hoeveelheid)`.

Elke meter werkt als volgt:

1. Tegels worden gematcht > de waarden van de tegels worden opgeteld > de meter vult op
2. Meter bereikt zijn maximale waarde (standaard: 100) > meter reset naar 0 > **lading +1**
3. Een `OnChargeGained` event wordt afgevuurd zodat andere systemen, zoals de UI, hierop kunnen reageren

**Charge limits per type:**

| Type    | Max Charges | Can refill after use? |
|---------|-------------|----------------------|
| Heal    | 3           | Ja                   |
| Damage  | 3           | Ja                   |
| Shield  | 3           | Ja                   |
| Special | 1           | Ja - meter herlaadt na gebruik, zodat de vaardigheid opnieuw opgebouwd kan worden  |

Als een meter al op het maximum aantal charges zit, stopt deze met vullen. Dit voorkomt overloop en verspild voortgang.

Alle waarden, zoals het maximum aantal charges, de maximale meterwaarde en de tegelwaarden, kunnen in de inspector worden aangepast om het balanceren van het spel eenvoudiger te maken.`

---

### CombatMeter Charges

Het `CombatMeterBar` script beheert de visuele balk van een combat meter in Unity. Het script zorgt ervoor dat de meter soepel vult op basis van de huidige waarde in de `CombatMeter`. Wanneer een meter volledig gevuld raakt, speelt het script een animatie en een geluid af via een coroutine. Daarnaast schaalt het script de UI-balk dynamisch en verbergt het de balk wanneer deze leeg is. Het script ondersteunt meerdere types meters, zoals Heal, Damage, Shield en Special, en reageert via events op veranderingen in de combat meter.


### Flowchart

```mermaid
flowchart TD

    A["Game Starts"] --> B["Start"]

    B --> C{"CombatMeter Instance Exists"}

    C -->|Yes| D["Subscribe To OnChargeGained Event"]

    C -->|No| E["Do Nothing"]

    D --> F["Update Loop"]

    F --> G{"Full Routine Running"}

    G -->|Yes| H["Return"]

    G -->|No| I["Get Fill Percentage"]

    I --> J["Lerp Current Fill Toward Target"]

    J --> K["Clamp Fill Between 0 and 1"]

    K --> L["ApplyScale"]

    L --> M["Scale Bar UI"]

    M --> N{"Current Fill > 0.01"}

    N -->|Yes| O["Show Bar"]

    N -->|No| P["Hide Bar"]

    F --> Q["Charge Event Triggered"]

    Q --> R["HandleChargeGained"]

    R --> S{"Charge Type Matches"}

    S -->|No| T["Return"]

    S -->|Yes| U["Start HandleFull Coroutine"]

    U --> V["Set Full Routine Running True"]

    V --> W["Set Fill To 1"]

    W --> X["ApplyScale"]

    X --> Y["Trigger Surge Animation"]

    Y --> Z["Play Charge SFX"]

    Z --> AA["Wait Full Pause Time"]

    AA --> AB["Set Fill To 0"]

    AB --> AC["ApplyScale"]

    AC --> AD["Set Full Routine Running False"]

    F --> AE["Object Destroyed"]

    AE --> AF{"CombatMeter Exists"}

    AF -->|Yes| AG["Unsubscribe Event"]

    AF -->|No| AH["End"]
```

### Class Diagram

```mermaid
classDiagram

class CombatMeterBar {
    - TileType type
    - Transform bar
    - float lerpSpeed
    - float fullPauseTime
    - Animator animator
    - AudioSource chargeSFX
    - float currentFill
    - bool isFullRoutineRunning

    + Start()
    + OnDestroy()
    + Update()
    + HandleChargeGained(TileType gainedType)
    + HandleFull()
    + ApplyScale()
    + GetFillPercentage()
}

class CombatMeter {
    + Instance
    + OnChargeGained
    + HealCurrent
    + DamageCurrent
    + ShieldCurrent
    + SpecialCurrent
    + healMax
    + damageMax
    + shieldMax
    + specialMax
}

class Animator {
    + SetTrigger(string triggerName)
}

class AudioSource {
    + Play()
}

class Transform {
    + localScale
    + gameObject.SetActive()
}

class TileType

CombatMeterBar --> CombatMeter : reads charge values
CombatMeterBar --> Animator : triggers animation
CombatMeterBar --> AudioSource : plays audio
CombatMeterBar --> Transform : scales UI bar
CombatMeterBar --> TileType : checks meter type
```

<img width="426" height="240" alt="Bar" src="https://github.com/user-attachments/assets/6d3db3ca-4b0e-4e52-a4ee-be94d4f89a50" />



---

### Abilities
Elk chargegstype komt overeen met een player ability. Abilties worden uitgevoerd door `CombatMeter.UseCharge(TileType)` aan te roepen. Dit geeft `true` terug als er een charge beschikbaar was en trekt deze af, of `false` als dat niet het geval gebeurt er niets.

| Type    | Ability                                | Script          |
|---------|----------------------------------------|-----------------|
| Heal    | Herstel spelers HP                     | `PlayerHealth`  |
| Damage  | Deal schade aan de vijand              | `PlayerAttack`  |
| Shield  | Voeg schildpunten toe aan de speler    | `PlayerShield`  |
| Special | Krachtige eenmalige aanval             | `PlayerAttack`  |

De SpecialAbilitie kan slechts één lading tegelijk bevatten. Nadat de speler de vaardigheid heeft gebruikt, reset de meter naar nul en kan de speler opnieuw special tiles matchen om de meter te vullen en de vaardigheid nogmaals te ontgrendelen.

---

### Ability Buttons
Elke ability heeft een bijbehorende `AbilityButton` in de UI. De knop luistert naar het `OnChargeGained` event op de `CombatMeter`. Wanneer een charge wordt verkregen voor het bijbehorende type, wordt de knop klikbaar. Bij klikken wordt `UseCharge()` aangeroepen en de ability uitgevoerd. Als er na gebruik nog charges over zijn, blijft de knop actief anders deactiveert hij totdat de volgende charge is verkregen.

---

### Ability Use Limit
Om het spammen van Abilities te voorkomen, houdt de `CombatMeter` via `abilitiesUsedThisTurn` bij hoeveel ability de speler per beurt heeft gebruikt. Dit wordt begrensd door `maxAbilitiesPerTurn` (standaard: 3).

Elke beurt wordt de teller gereset via `ResetAbilityUses()`, die door `TurnManager` wordt aangeroepen aan het begin van elke spelersbeurt.

---

### System Flow
```mermaid
flowchart TD
    A[Player matches tiles] --> B[MatchTiles collects tile values]
    B --> C[CombatMeter.Add TileType + amount]
    C --> D{Meter full?}
    D -- No --> E[Meter fills up further]
    D -- Yes --> F[Meter resets to 0 / Charge +1]
    F --> G{Max charges reached?}
    G -- Yes --> H[Meter locked / stops filling]
    G -- No --> I[OnChargeGained event fires]
    I --> J[AbilityButton becomes interactable]
    J --> K{Player clicks button}
    K -- No charges --> L[Nothing happens]
    K -- Has charges --> M{Ability limit reached?}
    M -- Yes --> N[Button blocked / nothing happens]
    M -- No --> O[UseCharge deducts charge + increments turn counter]
    O --> P[OnAbilityLimitChanged fires]
    P --> Q[AbilityCounterUI hides one dot]
    O --> R{Ability type?}
    R -- Heal --> S[PlayerHealth.Heal]
    R -- Damage --> T[PlayerAttack.DoDamage]
    R -- Shield --> U[PlayerShield.GainShield]
    R -- Special --> V[PlayerAttack.SpecialAttack / meter reset na gebruik, opnieuw op te laden]
```

---
### Visual Sheet
![Tiledata](https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Nikki/Visual%20sheet%20Tile%20Data.png)
---

---
### Healthbar
Zowel de speler als de enemy maken gebruik van een healthbar. Beide maken ze gebruik van hetzelde systeem. De healthbar laat zien hoeveel health de speler en enemy hebben. Iedere keer dat een van hun damage krijgt of juist health erbij krijgt, word de healthbar met behulp van lerp bewogen. 

### Flowchart
```mermaid
flowchart TD

    A["Game Starts"] --> B["SetMaxHealth Called"]

    B --> C["Set Slider Max Value"]

    C --> D["Set Slider Current Value"]

    D --> E["Set Target Value"]

    E --> F["Update Loop"]

    F --> G["Lerp Slider Value Toward Target"]

    G --> H{"Difference < 0.1"}

    H -->|Yes| I["Snap Slider To Target"]

    H -->|No| J["Continue Smooth Interpolation"]

    F --> K["SetHealth Called"]

    K --> L["Update Target Value"]

    F --> M["ShowShieldVisual Called"]

    M --> N["Set Shield Sprite"]

    F --> O["HideShieldVisual Called"]

    O --> P["Set Normal Sprite"]
```
### Class Diagram

```mermaid
classDiagram

class HealthBar {
    + Slider slider
    - float smoothSpeed
    - float targetValue
    - Image healthBarImage
    - Sprite normalSprite
    - Sprite shieldSprite

    + SetMaxHealth(int health)
    + SetHealth(int health)
    + Update()
    + ShowShieldVisual()
    + HideShieldVisual()
}

class Slider {
    + maxValue
    + value
}

class Image {
    + sprite
}

class Sprite

HealthBar --> Slider : updates slider values
HealthBar --> Image : changes UI sprite
HealthBar --> Sprite : uses sprites

```


<img width="500" height="300" alt="Healthbar" src="https://github.com/user-attachments/assets/b8f5141e-defa-4c91-bd50-13a1be15b989" />



## Enemy Behaviour
De speler moet de vijand verslaan om het level te winnen.

## Enemy Attack
Na elke 5 matches van de speler start de beurt van de vijand. De vijand voert vervolgens een aanval uit met een willekeurig gekozen attack animation. Tijdens deze aanval wordt er ook een sound effect afgespeeld om de aanval meer feedback te geven aan de speler.

Wanneer de aanval is uitgevoerd, gebruikt het systeem een random roll om te bepalen hoeveel damage de speler ontvangt. Dit gebeurt met een gewogen random systeem. Eerst wordt er een willekeurig getal tussen de 0 en 100 gerold. Op basis van deze uitkomst wordt bepaald hoeveel damage de vijand doet.

De kansverdeling werkt als volgt:

* 1 damage → 50% kans
* 2 damage → 25% kans
* 3 damage → 15% kans
* 4 damage → 10% kans

Hierdoor komen lage damagewaarden vaker voor dan hoge damagewaarden. Dit zorgt ervoor dat de aanvallen van de vijand onvoorspelbaar blijven, terwijl de speler meestal geen extreem hoge damage ontvangt. Zodra de damage is berekend, verliest de speler health en gaat de healthbar omlaag.


### Flowchart
```mermaid
flowchart TD

    A["Game Starts"] --> B["Awake"]
    B --> C["Find PlayerHealth"]

    C --> D["DoDamage Called"]

    D --> E["Start AttackRoutine Coroutine"]

    E --> F["Generate Random Attack Index 1-3"]

    F --> G["Trigger Attack Animation"]

    G --> H["Play Attack SFX"]

    H --> I["Wait 1 Second"]

    I --> J["RollDamage"]

    J --> K["Generate Random Number 0-99"]

    K --> L{"Damage Roll Result"}

    L -->|0-49| M["Damage = 1"]
    L -->|50-74| N["Damage = 2"]
    L -->|75-89| O["Damage = 3"]
    L -->|90-99| P["Damage = 4"]

    M --> Q["Debug Log Damage"]
    N --> Q
    O --> Q
    P --> Q

    Q --> R["PlayerHealth TakeDamage"]
```
### Class Diagram

```mermaid
classDiagram

class EnemyAttack {
    - PlayerHealth playerHealth
    - bool enemyTurn
    - Animator animator
    - AudioSource attackSFX

    + Awake()
    + DoDamage()
    + RollDamage()
    + AttackRoutine()
}

class PlayerHealth {
    + TakeDamage(int damage)
}

class Animator {
    + SetTrigger(string triggerName)
}

class AudioSource {
    + Play()
}

class Random {
    + Range(int min, int max)
}

EnemyAttack --> PlayerHealth : damages player
EnemyAttack --> Animator : triggers animations
EnemyAttack --> AudioSource : plays audio
EnemyAttack --> Random : generates values
```

## Enemy Health
De enemy heeft een eigen health systeem dat gekoppeld is aan een healthbar. Wanneer de speler een attack of special attack gebruikt, ontvangt de enemy damage en gaat de healthbar omlaag. Hierdoor krijgt de speler direct visuele feedback over hoeveel health de enemy nog over heeft.

De damage wordt verwerkt via het enemy health script. Dit script houdt bij hoeveel health de enemy nog heeft en vermindert deze waarde wanneer de enemy geraakt wordt. Daarna wordt de healthbar automatisch geüpdatet zodat de nieuwe hoeveelheid health zichtbaar wordt op het scherm.

Als de health van de enemy op 0 komt, wordt de enemy verslagen. Er wordt dan een death state geactiveerd en de speler wint het level. Hierdoor vormt de healthbar niet alleen een visuele indicator, maar ook een belangrijk onderdeel van de gameplay loop.


### Flowchart

```mermaid
flowchart TD

    A["Game Starts"] --> B["Start"]

    B --> C["Set Current Health = Max Health"]

    C --> D["HealthBar SetMaxHealth"]

    D --> E["Find GameEndManager"]

    E --> F["TakeDamage Called"]

    F --> G{"Current Health <= 0?"}

    G -->|Yes| H["Return"]

    G -->|No| I["Subtract Damage"]

    I --> J["Clamp Health Minimum To 0"]

    J --> K["Debug Log Current Health"]

    K --> L["Update HealthBar"]

    L --> M["CheckState"]

    M --> N{"Current Health <= 0?"}

    N -->|No| O["Continue Game"]

    N -->|Yes| P["Trigger Boss_Death Animation"]

    P --> Q["Start AudioEffect Coroutine"]

    Q --> R["Debug Log Won"]

    R --> S{"GameEndManager Exists?"}

    S -->|No| T["End"]

    S -->|Yes| U["Start WinAfterAnim Coroutine"]

    U --> V["Wait 3 Seconds"]

    V --> W["Trigger Win"]
```

### Class Diagram

```mermaid
classDiagram

class EnemyHealth {
    - int maxHealth
    - int currentHealth
    - Animator animator
    - AudioSource deathSFX
    - HealthBar healthBar
    - GameEndManager gameEndManager

    + Start()
    + TakeDamage(int damage)
    + CheckState()
    + AudioEffect()
    + WinAfterAnim()
}

class Animator {
    + SetTrigger(string triggerName)
}

class AudioSource {
    + Play()
}

class HealthBar {
    + SetMaxHealth(int value)
    + SetHealth(int value)
}

class GameEndManager {
    + TriggerWin()
}

EnemyHealth --> Animator : triggers death animation
EnemyHealth --> AudioSource : plays death sound
EnemyHealth --> HealthBar : updates UI
EnemyHealth --> GameEndManager : triggers win state
```

## Player behaviour
De speler heeft meerdere abilities. Hier leggen we uit hoe deze allemaal in elkaar zitten.

## Player Attack
De speler kan de enemy aanvallen met twee verschillende aanvallen: een standaard aanval en een special attack. Beide abilities moeten eerst worden opgeladen door matches te maken met de juiste tiles. Zodra een ability volledig is opgeladen, kan de speler deze activeren via de bijbehorende knop in de UI.

Een standaard aanval doet 5 damage aan de enemy en kan meerdere keren gebruikt worden tijdens een level. De special attack is krachtiger en doet 10 damage, maar kan slechts één keer gebruikt worden. Wanneer een aanval wordt uitgevoerd, ontvangt de enemy damage en gaat de healthbar omlaag. Hierdoor krijgt de speler direct feedback op de impact van de aanval.



### Flowchart

```mermaid
flowchart TD

    A["Game Starts"] --> B["Awake"]

    B --> C["Find EnemyHealth"]

    C --> D{"Player Action"}

    D -->|Normal Attack| E["DoDamage"]

    E --> F["EnemyHealth TakeDamage attackDamage"]

    F --> G{"Enemy Current Health > 0"}

    G -->|Yes| H["Trigger Hit Small Animation"]

    H --> I["Play hitSFX"]

    I --> J["Debug Log Damage"]

    G -->|No| J

    D -->|Special Attack| K["SpecialAttack"]

    K --> L["EnemyHealth TakeDamage specialAttackDamage"]

    L --> M{"Enemy Current Health > 0"}

    M -->|Yes| N["Trigger Hit Big Animation"]

    N --> O["Play specialHitSFX"]

    O --> P["Debug Log Special Damage"]

    M -->|No| P
```

### Class Diagram

```mermaid
classDiagram

class PlayerAttack {
    - int _attackDamage
    - int _specialAttackDamage
    - Animator animator
    - AudioSource hitSFX
    - AudioSource specialHitSFX
    - EnemyHealth enemyHealth

    + Awake()
    + DoDamage()
    + SpecialAttack()
}

class EnemyHealth {
    + int _currentHealth
    + TakeDamage(int damage)
}

class Animator {
    + SetTrigger(string triggerName)
}

class AudioSource {
    + Play()
}

PlayerAttack --> EnemyHealth : damages enemy
PlayerAttack --> Animator : triggers animation
PlayerAttack --> AudioSource : plays audio
```

## Player health
De speler verliest health wanneer hij wordt aangevallen door de enemy. Iedere aanval vermindert de huidige health van de speler, waardoor de healthbar omlaag gaat. Hoeveel health de speler verliest, hangt af van de damage die de enemy tijdens zijn beurt rolt.

Om health terug te krijgen, kan de speler de Heal ability gebruiken. Deze ability wordt opgeladen door groene tiles met een hart erop te matchen. Elke match vult de ability verder op. Zodra de Heal ability volledig is opgeladen, wordt de heal move vrijgespeeld en kan de speler deze activeren via de bijbehorende knop in de UI.

Wanneer de speler de heal move gebruikt, krijgt de speler health terug en wordt de healthbar weer verhoogd. Hierdoor kan de speler langer overleven en strategisch omgaan met de aanvallen van de enemy.



<img width="1200" height="900" alt="HealVS" src="https://github.com/user-attachments/assets/8d415bcb-1b55-4c82-a933-41fb26774b22" />


### Flowchart

```mermaid
flowchart TD

    A["Game Starts"] --> B["Start"]

    B --> C["Set Current Health = Max Health"]

    C --> D["HealthBar SetMaxHealth"]

    D --> E["Find GameEndManager"]

    E --> F["Find ImageFader"]

    F --> G{"Action"}

    G -->|Take Damage| H["TakeDamage"]

    H --> I{"Current Health <= 0"}

    I -->|Yes| J["Return"]

    I -->|No| K{"Shield Amount > 0"}

    K -->|Yes| L["Shield Takes Damage"]

    L --> M{"Remaining Damage <= 0"}

    M -->|Yes| N["Return"]

    M -->|No| O["Apply Remaining Damage"]

    K -->|No| O

    O --> P["Reduce Current Health"]

    P --> Q["Clamp Health Minimum To 0"]

    Q --> R["Update Health Bar"]

    R --> S["Show Damage Effect"]

    S --> T["Debug Log Current Health"]

    T --> U["CheckState"]

    U --> V{"Current Health <= 0 AND Not Lost"}

    V -->|No| W["Continue Game"]

    V -->|Yes| X["Set hasLost = true"]

    X --> Y{"GameEndManager Exists"}

    Y -->|No| Z["End"]

    Y -->|Yes| AA["Start WaitForLos Coroutine"]

    AA --> AB["Wait 2 Seconds"]

    AB --> AC["Trigger Lose"]

    G -->|Heal| AD["Heal"]

    AD --> AE["Increase Current Health"]

    AE --> AF["Clamp To Max Health"]

    AF --> AG["Update Health Bar"]

    AG --> AH["Play Heal SFX"]

    AH --> AI["Debug Log Heal"]
```

### Class Diagram

```mermaid
classDiagram

class PlayerHealth {
    - int _maxHealth
    - int _healAmount
    - int _currentHealth
    - bool _hasLost

    - HealthBar _healthBar
    - PlayerShield _playerShield
    - AudioSource healSFX
    - GameEndManager _gameEndManager
    - ImageFader _imageFader

    + Start()
    + TakeDamage(int damage)
    + Heal()
    + CheckState()
    + WaitForLos()
}

class HealthBar {
    + SetMaxHealth(int value)
    + SetHealth(int value)
}

class PlayerShield {
    + int shieldAmmount
    + TakeDamage(int damage)
}

class AudioSource {
    + Play()
}

class GameEndManager {
    + TriggerLose()
}

class ImageFader {
    + ShowDamage()
}

PlayerHealth --> HealthBar : updates UI
PlayerHealth --> PlayerShield : absorbs damage
PlayerHealth --> AudioSource : plays heal sound
PlayerHealth --> GameEndManager : triggers lose state
PlayerHealth --> ImageFader : shows damage effect
```

## Player Shield
De speler kan een Shield ability gebruiken om zichzelf te beschermen tegen aanvallen van de enemy. De ability wordt opgeladen door blauwe tiles met een schild erop te matchen. Zodra de ability volledig is opgeladen, kan de speler de shield move activeren via de knop in de UI.

Wanneer het shield actief is, kan het maximaal 5 damage absorberen. Damage wordt eerst door het shield opgevangen voordat de speler health verliest.


### Flowchart

```mermaid
flowchart TD

    A["Game Starts"] --> B["Start"]

    B --> C["Set Shield Amount = 0"]

    C --> D{"Player Action"}

    D -->|Gain Shield| E["GainShield"]

    E --> F["Increase Shield Amount"]

    F --> G["Play Shield SFX"]

    G --> H["Debug Log Shield Amount"]

    H --> I["Show Shield Visual"]

    D -->|Take Damage| J["TakeDamage"]

    J --> K["Calculate Absorbed Damage"]

    K --> L["Reduce Shield Amount"]

    L --> M["Debug Log Remaining Shield"]

    M --> N{"Shield Amount <= 0"}

    N -->|Yes| O["Hide Shield Visual"]

    N -->|No| P["Keep Shield Visual"]

    O --> Q["Return Remaining Damage"]

    P --> Q

    D -->|Enemy Turn Starts| R["RemoveShieldVisual"]

    R --> S["Hide Shield Visual"]

    S --> T["Remove Listener From Enemy Turn Event"]
```

### Class Diagram

```mermaid
classDiagram

class PlayerShield {
    + int shieldAmmount

    - int _shieldToAdd
    - AudioSource shieldSFX
    - HealthBar playerHealth
    - TurnManager turnManager

    + Start()
    + GainShield()
    + TakeDamage(int damage)
    + RemoveShieldVisual()
}

class AudioSource {
    + Play()
}

class HealthBar {
    + ShowShieldVisual()
    + HideShieldVisual()
}

class TurnManager {
    + OnEnemyTurnStart
}

PlayerShield --> AudioSource : plays shield sound
PlayerShield --> HealthBar : updates shield UI
PlayerShield --> TurnManager : listens for enemy turn
```

## Save Systeem
De Save Systeem is een systeem dat bij houdt bij welk level je bent gebleven en wat hij doet is nadat elk level gehaald is doet hij de levelIndex omhoog en zet de volgende level knop als interactable, zodat je naar de volgende level kan gaan. Ik wist origineel niet hoe ik dat ging doen met dat de level knoppen 3d objecten werden, maar dat heb ik opgelost om ze de texture te veranderen en een bool erbij te maken waarbij het er anders uitziet als je er wel of niet op kan klikken.

## Level Creator
De Level Creator zou een makkelijke manier zijn om sneller levels eruit te pompen, maar zo makkelijk ging het niet. Ik heb een Tool Window gemaakt in de Unity Editor om een Window te krijgen waar ik kan kiezen wat er in de level gaat. De scene wordt dan gemaakt in een Level folder en daarbij kan ik een naam geven en zeggen welke prefabs meegenomen worden aan de scene.

![LevelCreatorWindow](https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Gino/LevelCreator.png)

## Audio

## Level Selection Screen
Het Level Selection Screen is heel simpel, Druk op het level en hij laad. Levels die nog niet unlocked zijn laden niets en zijn dus geblokeerd. Je kan omhoog en omlaag swipen om het schip te zien en alle levels te zien en selecten. Het eerste level is achterin en het Laatste level is voorin. 

![LevelUISwipe](https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Gino/LevelUISwipe.gif)

## Turn Based System
Het "Turn-based" system is heel direct. Je hebt 5 zetten om te doen wat je wilt in je beurt en wanneer je alle zetten heb gezet is het de beurt van de Enemy. Die valt aan en dan is het weer jou beurt. 

### Flowchart 
```mermaid
flowchart TD

    A[Game Starts] --> B["TurnManager.Start()"]
    B --> C[Find SwapTiles]
    B --> D["StartPlayerTurn()"]

    %% PLAYER TURN

    D --> E[Set playerTurn = true]
    E --> F[Reset Current Swaps = 0]
    F --> G[Enable Tile Input]
    G --> H[Invoke OnPlayerTurnStart]
    H --> I[Show Player Turn Indicator]
    I --> J[Update Swap UI]

    %% PLAYER ACTION LOOP

    J --> K[Player Swaps Tiles]
    K --> L["RegisterSwap()"]

    L --> M{Is Player Turn?}

    M -->|No| N[Ignore Swap]
    M -->|Yes| O[Increase Swap Count]

    O --> P[Update Remaining Swaps UI]

    P --> Q{Swaps >= Max Swaps?}

    Q -->|No| K[Player Swaps Tiles]
    Q -->|Yes| R["EndPlayerTurn()"]

    %% END PLAYER TURN

    R --> S[Set playerTurn = false]
    S --> T[Disable Tile Input]
    T --> U[Invoke OnEnemyTurnStart]
    U --> V[Show Enemy Turn Indicator]
    V --> W["Start EnemyTurnCoroutine()"]

    %% ENEMY TURN

    W --> X[Wait 0.5 Seconds]
    X --> Y[Invoke OnEnemyTurn Event]
    Y --> Z[Wait 2.5 Seconds]
    Z --> D

    %% TURN INDICATOR FLOW

    I --> AA["ShowTurnImage(true)"]
    V --> AB["ShowTurnImage(false)"]

    AA --> AC["FadeTurnIndicator()"]
    AB --> AC

    AC --> AD[Fade Out Current Indicator]
    AD --> AE[Fade In Next Indicator]
    AE --> AF[Fade Out Next Indicator]

    %% FADE SYSTEM

    AF --> AG[Fade Coroutine]
    AG --> AH[Get or Add CanvasGroup]
    AH --> AI[Lerp Alpha Over Time]
    AI --> AJ{Target Alpha = 0?}

    AJ -->|Yes| AK[Disable Indicator]
    AJ -->|No| AL[Keep Active]

    %% UI

    P --> AM[Update Counter Text]
    AM --> AN[Remaining Swaps = Max - Current]
```

## Win Lose Condition 
De win lose condition checkt elke keer dat de enemy of de player aanvalt of de damage genoeg is om te tegenstander te vermoorden. Het endscreen zelf is modelair en verandert aangezien wie er win. Gaat de speler dood dan Kom er een Lose screen vermoord de speler de Enemy komt er een win screen.

### Flowchart

```mermaid
flowchart TD

    A[Game Starts] --> B["GameEndManager.Start()"]
    B --> C[Time.timeScale = 1]
    B --> D[Hide End Screen]

    E[Gameplay Running] --> F{Win or Lose?}

    F -->|Win| G["TriggerWin()"]
    F -->|Lose| H["TriggerLose()"]

    G --> I[Play Win SFX]
    G --> J[Set State = WIN]
    G --> K["HandleEndState()"]

    H --> L[Play Lose SFX]
    H --> M[Set State = LOSE]
    H --> K["HandleEndState()"]

    K --> N["DisableGameplay()"]
    N --> O[Time.timeScale = 0]
    N --> P[Disable SwapTiles Input]

    K --> Q[Show End Screen]

    Q --> R{Current State}

    R -->|WIN| S[Set Text: You Win!]
    S --> T[Invoke OnWin Event]
    S --> U[Button Text = Continue]

    R -->|LOSE| V[Set Text: You Lost]
    V --> W[Invoke OnLose Event]
    V --> X[Button Text = Retry]

    %% EndScreenUI

    Q --> Y[EndScreenUI Enabled]
    Y --> Z["OnEnable()"]
    Z --> AA["OnPrimaryButtonPressed()"]

    AA --> AB{Game State?}

    AB -->|WIN| AC["HandleWinAction()"]
    AC --> AD[Time.timeScale = 1]
    AC --> AE[Load Scene: LevelSelector]

    AB -->|LOSE| AF["HandleLoseAction()"]
    AF --> AG[Time.timeScale = 1]
    AF --> AH[Reload Current Scene]

    %% Main Menu Path

    Y --> AI[Main Menu Button]
    AI --> AJ[Load Scene: StartScreen]
```