het Technisch Ontwerp

# Match 3

## GridSystem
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

```mermaid
---
config:
  layout: elk
---
flowchart TD
    A([Start]) --> B{PlayerPrefs.HasKey?}
    B -->|yes| C[Load levelProgress\nGetInt saveKey]
    B -->|no| D[Set targetFrameRate 60]
    C --> E[UpdateLevelButtons\ni <= levelProgress → interactable]
    D --> E
    E --> F([UpdateLevelProgress\nlevelProgress++ → save → update])
    E --> G([ResetProgress\nlevelProgress=0 → save → update])
```

## Tiles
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
```mermaid
---
config:
  layout: elk
---
stateDiagram-v2
    [*] --> Idle
    Idle --> ClickFirstSelected : MouseDown hits tile
    ClickFirstSelected --> ClickSecondSelected : MouseDown hits different tile
    ClickSecondSelected --> Swapping : AreAdjacent = true
    ClickSecondSelected --> Idle : AreAdjacent = false

    Idle --> DragStarted : MouseDown / TouchBegan
    DragStarted --> DragTargetFound : MouseHeld / TouchMoved
    DragTargetFound --> Swapping : AreAdjacent = true

    Swapping --> ValidSwap : HasMatches = true
    Swapping --> InvalidSwap : HasMatches = false
    ValidSwap --> Idle : TriggerMatchCheck · RegisterSwap
    InvalidSwap --> Idle : Reverse animation · ResetSelection
```

## Tile Matching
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



## Combat System
**Author:** [Nikki van Wijngaarden]  
**Created on:** 08-04-2026  
**Last edited on:** 09-04-2026  
**Last edited by:** [Nikki van Wijngaarden]  

---

## Introduction
In our match-3 game, every tile the player matches represents a combat action. Matching tiles of a specific type fills a corresponding meter. Once that meter is full, the player gains a charge which can be used to execute an ability. This system connects the match-3 gameplay directly to the combat loop.

---

## Tile Data
Each tile in the playing field is defined by a `TileSO` ScriptableObject. This contains the tile's sprite, its type, and the combat values it contributes when matched:

- **HealAmount** — how much the heal meter fills
- **DamageAmount** — how much the damage meter fills
- **ShieldAmount** — how much the shield meter fills
- **SpecialAmount** — how much the special meter fills

The `TileType` enum defines which meter the tile belongs to:
Normal, Heal, Shield, Damage, Special

This makes it easy to add new tile types in the future by simply creating a new ScriptableObject and extending the enum.

---

## Combat Meter
The `CombatMeter` is a singleton that manages four separate meters, one per tile type. When a match is made, `MatchTiles` collects the combat values of all matched tiles and sends the totals to the meter via `CombatMeter.Add(TileType, amount)`.

Each meter works as follows:

1. Tiles are matched → `Add()` is called → the meter fills up
2. Meter reaches its max value (default: 100) → meter resets to 0 → **charge +1**
3. An `OnChargeGained` event fires so other systems like the UI can react

**Charge limits per type:**

| Type    | Max Charges | Can refill after use? |
|---------|-------------|----------------------|
| Heal    | 5           | Yes                  |
| Damage  | 5           | Yes                  |
| Shield  | 5           | Yes                  |
| Special | 1           | No — permanently locked after use |

If a meter is already at max charges, it stops filling. This prevents overflow and wasted progress.

---

## Abilities
Each charge type corresponds to a player ability. Abilities are executed by calling `CombatMeter.UseCharge(TileType)`. This returns `true` if a charge was available and deducts it, or `false` if not — in which case nothing happens.

| Type    | Ability                        | Script          |
|---------|--------------------------------|-----------------|
| Heal    | Restore player HP              | `PlayerHealth`  |
| Damage  | Deal damage to the enemy       | `PlayerAttack`  |
| Shield  | Add shield HP to the player    | `PlayerShield`  |
| Special | Powerful one-time attack       | `PlayerAttack`  |

The Special ability is permanently locked after being used once. Even if the player keeps matching Special tiles, the meter will no longer fill and the ability cannot be used again.

---

## Ability Buttons
Each ability has a corresponding `AbilityButton` in the UI. The button listens to the `OnChargeGained` event on the `CombatMeter`. When a charge is gained for its type, the button becomes interactable. When clicked it calls `UseCharge()` and executes the ability. If charges remain after use the button stays active, otherwise it deactivates until the next charge is gained.

---

## System Flow

```mermaid
flowchart TD
    A[Player matches tiles] --> B[MatchTiles collects tile values]
    B --> C[CombatMeter.Add TileType + amount]
    C --> D{Meter full?}
    D -- No --> E[Meter fills up further]
    D -- Yes --> F[Meter resets to 0\nCharge +1]
    F --> G{Max charges reached?}
    G -- Yes --> H[Meter locked\nstops filling]
    G -- No --> I[OnChargeGained event fires]
    I --> J[AbilityButton becomes interactable]
    J --> K{Player clicks button}
    K -- No charges --> L[Nothing happens]
    K -- Has charges --> M[UseCharge deducts charge]
    M --> N{Ability type?}
    N -- Heal --> O[PlayerHealth.TryHeal]
    N -- Damage --> P[PlayerAttack.TryDoDamage]
    N -- Shield --> Q[PlayerShield.TryGainShield]
    N -- Special --> R[PlayerAttack.TrySpecialAttack\nPermanently locked after use]
```
---

## Conclusion
The combat system is split into clear layers: **tile data** defines what a tile contributes, the **combat meter** tracks progress and manages charges, and the **ability buttons** bridge the meter to player actions. This keeps each part independent and easy to extend — adding a new ability type only requires a new `TileType`, a new `TileSO`, and hooking into the existing charge system.

---

## Visual Sheet
![Tiledata](https://github.com/TheGingino/ExamenGame/blob/Develop/WikiResources/Nikki/Visual%20sheet%20Tile%20Data.png)