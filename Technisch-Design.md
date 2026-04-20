het Technisch Ontwerp

# Match 3

## GridSystem

Om de grid te maken heb ik een Width en Height variabel gemaakt die de grootte bepaald en een CellSize variable of de grid te vergroten of verkleinen zonder de ander aan te passen. Er is een GetWorldPosition functie die de locatie van de grid kan aanpassen. Er was een probleem met dat de grid te hoog werd geinstantiate dus ik heb een gridOffset toegevoegd aan de height waarde in de GetWorldPosition die de grid omlaag of omhoog kan zetten.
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
**Author:** [Nikki van Wijngaarden]  
**Created on:** 16-04-2026  
**Last edited on:** 16-04-2026  
**Last edited by:** [Nikki van Wijngaarden]  

---

### Introduction

**SwapTiles** is the script that handles all player input for swapping tiles on the match 3 grid. The player can swap tiles in to ways: by dragging one tile into an neighbour tile, or by tapping two adjacent tiles in sequence.

If a swap does not produce a valid match, it is automatically rolled back with an animation, giving the player clear visual feedback.

The script communicates with:
- `MatchTiles`
- `GridSystem`
- `TileGravity`
- `TurnManager`

---

### Input Handling

Every frame, `Update()` checks two things before doing anything: Is a swap already in progress (`_isSwapping`), and has input been disabled by another system (`_inputDisabled`)? If either is true, the method returns immediately.

Touch input has always priority over mouse input. If any touches are active `HandleTouch()` runs with the first touch, Only if there are no touches does `HandleMouse()` run.

| Method | Triggered when | What it does |
|--------|--------------|-------------|
| `OnPointerDown` | Finger/mouse pressed | Records the tile and screen position |
| `OnPointerMove` | Finger/mouse moves | Checks drag threshold and adjacent tile |
| `OnPointerUp` | Finger/mouse released | Triggers tap swap if no drag occurred |

---

### Shared Pointer State

These fields are shared across pointer methods and reset after each gesture:

| Field | Type | Purpose |
|------|------|--------|
| `_pointerTile` | GameObject | Tile initially pressed |
| `_pointerDownPos` | Vector2 | Screen position at press |
| `_dragStarted` | bool | True after exceeding drag threshold |
| `_swapQueued` | bool | Prevents multiple swaps per gesture |

---

### Drag Swap

While moving, `OnPointerMove` measures distance from `_pointerDownPos`. Once this exceeds `dragThreshold`, _dragStarted is set to true and drag mode is active for the rest of that gesture.

from that point onwards, every frame checks whether the pointer is currently over a tile adjacent to the `_pointerTile`. Adjacency is determend by comparing the world space distance between the two tiles against `swapDistance` threshold(`swapDistanceThreshold`, default **1.1**). The moment an adjacent tile is found, `_swapQueued` is set to true and the coroutine starts.

---

### Tap Swap

If the pointer is released without drag mode activated, `OnPointerUp` calls `HandleTapSwap()` with the originally pressed tile. The method follows a simple two-tap flow:

- **First tap** → stored in `_firstClickTile`. Nothing tiles happens yet
- **Second tap on the same tile** → deselects it by resetting `_firstClickTile` to null.
- **Second tap on an adjacent tile** → starts `Swap` coroutine and clears the `_firstClickTile`.

_firstClickTile is intentionally not reset on pointer-up. It persists between taps so the player can press, release, and then press again to complete the pair. It is only cleared when a swap fires or the same tile is tapped twice.

---

### Swap Coroutine

Both drag and tap swap call the same Swap(tileA, tileB) coroutine. A coroutine runs across multiple frames, which is what makes the smooth animation possible. The coroutine runs through six steps in order:


| Step | What happens |
|------|------|
|1. Lock input | _isSwapping = true. MatchTiles.SetSwappingState(true). No new swaps can start. |
|2. Animate| AnimateSwap lerps both tiles to each other's positions over 0.2 seconds. | 
|3. Update positions | Transform positions are snapped and the _TileGrid array in TileGravity is updated. |
|4. Validate | MatchTiles.HasMatches() checks whether the new positions produce a match. |
|5. Rollback | If no match: AnimateSwap plays in reverse, positions and grid are restored. |
|6. Finish | FinishSwap() resets all state. TriggerMatchCheck() starts match resolution. If valid: TurnManager.RegisterSwap() is called. |

If either tile is destroyed mid-animation (by another system of some sorts), null checks inside the coroutine allow it to call FinishSwap() and exit cleanly rather than crashing.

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

Het was lastig om tiles te matchen en dan te laten Destroyen en het is  gedaan door een List<Vector2Int> functie maken die GetMatchingTile heet die met een Hashset<Vector2Int> de matches opslaat. Hij doet voor beide Horizontaal en Verticaal een For loop met beide de width en height om de tiles naast je op tiles op te slaan en als a,b en c de zelfde soort zijjn worden ze toegevoegd aan de list. in de CheckForMatches pakt hij de matches en checkt of the count hoger of gelijk is aan 3 en als dat zo is verwijderd hij die tiles en spawnt nieuwe in en als er geen matches gemaakt kunnen worden verwijdert hij de grid. Matchende tiles worden verwijdert door gebruik te maken van een Dictionary en slaat daar de positie op van elke gematchte tile en die Destroyt hij dan. Na de Gravity en wachttijd spawnt hij nieuwe tiles gebaseerd op de hoeveelheid per column die verwijdert is. Het pakt ook de matches en checkt de tiledata om dat toe te voegen aan de Combat Meter.

### Deadlock
De deadlock is wat dat de grid verwijdert als er geen mogelijke matches gemaakt kunnen worden. Dat doet hij door een match te simuleren tussen de posities van de tiles om zich heen en die bindt hij aan een bool met de matches.Count en dan switcht hij ze terug en dat resultaat returnt hij. Die functie wordt daarna gebruikt om Horizontaal en Verticaal te checken en als er iets is returnt hij true en zo niet dan returnt hij false. en als het false is wordt de grid verwijdert en dan Instantiate het nieuwe tiles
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

## Tile Gravity

Zodra de Tiles inspawnen vallen ze naar hun positie op de grid. Het vallen is gedaan door de grid te gebruiken en met een For loop de tiles te laten vallen maar de height heeft een -1 om te zorgen dat ze niet te hoog spawnen. Het checkt ook of er wat boven zit en laat die dan ook valle en breakt erna. De tiles die niet bewegen worden ook opgeslagen voor wanneer er iets onder de tiles breekt dat ze ook naar beneden vallen naar hun nieuwe positie. De fall wordt geanimeerd met een IEnumator die een Start en End positie pakken die hij in een While gebruikt die de duration pakt om hem in gedurende de duration te laten bewegen naar het eindpunt. De PurgeDestroyedTiles is om ze uit de Pending Gravity List te halen

---

## Bomb PowerUp



## Combat System
**Author:** [Nikki van Wijngaarden]  
**Created on:** 08-04-2026  
**Last edited on:** 15-04-2026  
**Last edited by:** [Nikki van Wijngaarden]  

---

### Introduction
In our match 3 game, We have 5 tiles 4 of the tiles represents a combat action. Matching tiles of a specific type fills a corresponding meter. Once that meter is full, the player gains a charge which can be used to execute an ability. This system ties the match 3 gameplay directly in to the combat loop.

---

### Tile Data
Each tile in the playing field is defined by a `TileSO` ScriptableObject. This contains the tile's sprite, its type, and the combat values it contributes when matched:

- **HealAmount** — how much the heal meter fills
- **DamageAmount** — how much the damage meter fills
- **ShieldAmount** — how much the shield meter fills
- **SpecialAmount** — how much the special meter fills

The `TileType` enum defines which meter the tile belongs to:
Heal, Shield, Damage, Special and then we have the normal type tiles those tiles are filler tiles. The filler tiles are there to make the game a little bit more diffecult and to make sure you cant always match abiltie tiles.

---

### Combat Meter
The `CombatMeter` is a singleton that manages four separate meters, one per tile type. When a match is made, `MatchTiles` collects the combat values of all matched tiles and sends the totals to the meter via `CombatMeter.Add(TileType, amount)`.

Each meter works as follows:

1. Tiles are matched → adds the values of the tiles together → the meter fills up
2. Meter reaches its max value (default: 100) → meter resets to 0 → **charge +1**
3. An `OnChargeGained` event fires so other systems like the UI can react to it

**Charge limits per type:**

| Type    | Max Charges | Can refill after use? |
|---------|-------------|----------------------|
| Heal    | 5           | Yes                  |
| Damage  | 5           | Yes                  |
| Shield  | 5           | Yes                  |
| Special | 1           | No — permanently locked after use |

If a meter is already at max charges, it stops filling. This prevents overflow and wasted progress.

All the values like the max charges, max value of the meters, and the tile values can be changed in the inspector to make balancing the game easier.

---

### Abilities
Each charge type corresponds to a player ability. Abilities are executed by calling `CombatMeter.UseCharge(TileType)`. This returns `true` if a charge was available and deducts it, or `false` if not — in which case nothing happens.

| Type    | Ability                        | Script          |
|---------|--------------------------------|-----------------|
| Heal    | Restore player HP              | `PlayerHealth`  |
| Damage  | Deal damage to the enemy       | `PlayerAttack`  |
| Shield  | Add shield HP to the player    | `PlayerShield`  |
| Special | Powerful one-time attack       | `PlayerAttack`  |

The Special ability is permanently locked after being used once. Even if the player keeps matching Special tiles, the meter will no longer fill and the ability cannot be used again.

---

### Ability Buttons
Each ability has a corresponding `AbilityButton` in the UI. The button listens to the `OnChargeGained` event on the `CombatMeter`. When a charge is gained for its type, the button becomes interactable. When clicked it calls `UseCharge()` and executes the ability. If charges remain after use the button stays active, otherwise it deactivates until the next charge is gained.

---

### Ability Use Limit
To prevent ability spamming, the `CombatMeter` tracks how many abilities the player has used per turn via `abilitiesUsedThisTurn`. This is capped by `maxAbilitiesPerTurn` (default: 3).

Each turn the counter resets via `ResetAbilityUses()`, which is called by `TurnManager` at the start of every player turn.

And just like in the tile data I made it easier for us to change the amount of abilties you can use per turn for balancing the game.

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
    R -- Special --> V[PlayerAttack.SpecialAttack / permanently locked after use]
```

---
### Visual Sheet
![Tiledata](https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Nikki/Visual%20sheet%20Tile%20Data.png)
---


## Save System
The Save System is for remembering at what level you ended at and to unlock the next level. after each level the count goes up by 1 to have it go up as you keep finishing levels.

## Level Creator

## Audio
