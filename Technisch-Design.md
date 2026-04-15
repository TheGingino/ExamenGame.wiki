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
---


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