# MTG Engine Architecture

This document provides an overview of the MTG rules engine architecture, describing how the various systems interact to enforce the comprehensive rules.

## Design Principles

### 1. Action Processing Architecture

The engine is built around a **GameEventProcessor** that orchestrates all game state changes. This is distinct from the **EventBus**, which is a simple pub/sub notification mechanism.

- **GameEventProcessor**: Handles replacement effects, resolves state changes, detects triggers
- **EventBus**: Notifies observers (UI, history, logging) after events are finalized

This separation enables:

- **Replacement effects**: Modify events before they occur (in the processor)
- **Triggered abilities**: React to events after they occur (detected by processor)
- **State tracking**: Maintain history for "last known information"
- **Clean architecture**: Game logic separate from notification routing

### 2. Separation of Rules from Effects

Abilities are parsed **context-free** (just the text/mechanics), then applied **with context** (the game state). This separation allows:

- Abilities to be defined once and used in multiple contexts
- Text-changing effects to work correctly
- Copy effects to duplicate ability text properly

### 3. Continuous Recalculation

Game state characteristics are **continuously recalculated** through the layer system whenever anything changes. The engine never stores "final" characteristics - only base values and active effects.

### 4. Golden Rules (Rule 101)

The architecture must support MTG's golden rules:

- **Card text beats rules**: Effects can override any rule
- **"Can't" beats "can"**: Prohibitions override permissions
- **Impossible instructions are ignored**: Do as much as possible

## System Overview

```
┌───────────────────────────────────────────────────────────────┐
│                          Game Loop                            │
│  ┌───────────┐  ┌───────────┐  ┌───────┐  ┌───────────────┐  │
│  │Turn/Phase │→ │ Priority  │→ │ Stack │→ │  State-Based  │  │
│  │ Manager   │  │  System   │  │Manager│  │Actions Engine │  │
│  └───────────┘  └───────────┘  └───────┘  └───────────────┘  │
└───────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌───────────────────────────────────────────────────────────────┐
│                    GameEventProcessor                        │
│                (Orchestrates all state changes)               │
│                                                               │
│  ┌───────────┐  ┌───────────┐  ┌─────────┐  ┌─────────────┐  │
│  │Replacement│→ │Resolution │→ │ Trigger │→ │  EventBus   │  │
│  │ Registry  │  │ (mutate)  │  │Detection│  │(pub/sub)    │  │
│  └───────────┘  └───────────┘  └─────────┘  └─────────────┘  │
└───────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌───────────────────────────────────────────────────────────────┐
│                        Game State                             │
│  ┌───────────┐  ┌───────────┐  ┌─────────┐  ┌─────────────┐  │
│  │  Zones    │  │  Objects  │  │ Players │  │ Continuous  │  │
│  │  Manager  │  │  Manager  │  │ Manager │  │  Effects    │  │
│  └───────────┘  └───────────┘  └─────────┘  └─────────────┘  │
└───────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌───────────────────────────────────────────────────────────────┐
│                    Supporting Systems                         │
│  ┌───────────┐  ┌───────────┐  ┌─────────┐  ┌─────────────┐  │
│  │  Combat   │  │ Costs &   │  │Targeting│  │  Keywords   │  │
│  │  Manager  │  │ Payments  │  │ System  │  │  Registry   │  │
│  └───────────┘  └───────────┘  └─────────┘  └─────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

## Core Systems

| System | Document | Rules | Description |
|--------|----------|-------|-------------|
| Action Processing | [action-processing.md](action-processing.md) | 614-616 | Orchestrates replacement, resolution, triggers |
| Event System | [event-system.md](event-system.md) | - | Event types and pub/sub notification |
| Replacement Effects | [action-processing.md](action-processing.md#replacement-system) | 614-616 | Modify events before they occur |
| Trigger System | [action-processing.md](action-processing.md#trigger-system) | 603 | Detect and queue triggered abilities |
| Event Resolvers | [action-processing.md](action-processing.md#event-resolvers) | - | Type-specific state mutation logic |
| Turn Tracker | [turn-tracker.md](turn-tracker.md) | 500-514, 117, 703-704, 103-104 | Turn structure, phases, steps, priority |
| Object System | [object-system.md](object-system.md) | 108-110, 200-213 | Cards, permanents, spells, tokens |
| Zone System | [zone-system.md](zone-system.md) | 400-408 | Library, hand, battlefield, etc. |
| Stack System | [stack-system.md](stack-system.md) | 405, 601-608 | Spells, abilities, resolution |
| State-Based Actions | [state-based-actions.md](state-based-actions.md) | 704 | Automatic game state checks |
| Layer System | [layer-system.md](layer-system.md) | 613 | Continuous effects application |
| Combat System | [combat-system.md](combat-system.md) | 506-511 | Attack, block, damage |
| Ability System | [ability-system.md](ability-system.md) | 112-113, 602-607 | Activated, triggered, static |
| Cost System | [cost-system.md](cost-system.md) | 117-118 | Mana, life, sacrifice, etc. |

## Action Processing Flow

Every game state change is processed by the **GameEventProcessor** (not the EventBus):

```
Action Initiated (e.g., PlayLandAction)
       ↓
Create proposed Event
       ↓
┌──────────────────────────────────────────────────────────────────┐
│                    GameEventProcessor                            │
├──────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────────┐                                            │
│  │ 1. REPLACEMENT   │  Replacement effects can modify or replace │
│  │    PHASE         │  (e.g., "If ~ would die, exile it instead")│
│  │                  │  Loop until no more replacements apply     │
│  └────────┬─────────┘                                            │
│           ↓                                                       │
│  ┌──────────────────┐                                            │
│  │ 2. RESOLUTION    │  The event actually occurs, state mutates  │
│  │    PHASE         │  (e.g., creature moves to graveyard)       │
│  └────────┬─────────┘                                            │
│           ↓                                                       │
│  ┌──────────────────┐                                            │
│  │ 3. TRIGGER       │  Triggered abilities are identified        │
│  │    DETECTION     │  and queued (not yet on stack)             │
│  └────────┬─────────┘                                            │
│           ↓                                                       │
│  ┌──────────────────┐                                            │
│  │ 4. NOTIFICATION  │  Final event posted to EventBus            │
│  │    (EventBus)    │  UI/observers notified (pub/sub)           │
│  └──────────────────┘                                            │
│                                                                   │
└──────────────────────────────────────────────────────────────────┘
```

**Key distinction**: The GameEventProcessor orchestrates the MTG-specific logic (replacement, resolution, triggers). The EventBus is just a simple pub/sub mechanism for notifying observers of finalized events.

## Priority and Action Flow

The game loop follows this cycle (Rule 117):

```
┌───────────────────────────────────────────────────────────────┐
│                      PRIORITY CYCLE                           │
│                                                               │
│  1. Turn-based actions (if any)                               │
│  2. State-based actions checked (loop until none)             │
│  3. Triggered abilities added to stack (APNAP order)          │
│  4. Active player receives priority                           │
│       ↓                                                       │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  Player with priority may:                              │  │
│  │  • Cast a spell                                         │  │
│  │  • Activate an ability                                  │  │
│  │  • Take a special action                                │  │
│  │  • Pass priority                                        │  │
│  └─────────────────────────────────────────────────────────┘  │
│       ↓                                                       │
│  If action taken → Back to step 2                             │
│  If passed → Next player in APNAP order gets priority         │
│       ↓                                                       │
│  All players passed in succession:                            │
│  • If stack empty → Phase/step ends                           │
│  • If stack non-empty → Top of stack resolves, back to step 2 │
└───────────────────────────────────────────────────────────────┘
```

## Object Identity

Objects in MTG have complex identity rules (Rule 400.7):

- Objects become **new objects** when changing zones
- **Last known information** is preserved for triggers
- **Linked abilities** track specific objects across zones
- **Tokens** cease to exist when leaving the battlefield

The engine tracks:

```
┌───────────────────────────────────────────────────────────────┐
│                        GameObject                             │
├───────────────────────────────────────────────────────────────┤
│  id: ObjectId           (unique identifier)                   │
│  owner: Player          (never changes)                       │
│  controller: Player     (can change)                          │
│  zone: Zone             (current location)                    │
│  zoneTimestamp: long    (when entered zone)                   │
│  characteristics: ...   (calculated)                          │
│  status: ObjectStatus   (tapped, etc.)                        │
└───────────────────────────────────────────────────────────────┘
```

## Characteristic Calculation

Characteristics are never stored directly. They're calculated through the layer system:

```
Base Characteristics (printed/copiable values)
           ↓
    Layer 1: Copy Effects
           ↓
    Layer 2: Control-Changing Effects
           ↓
    Layer 3: Text-Changing Effects
           ↓
    Layer 4: Type-Changing Effects
           ↓
    Layer 5: Color-Changing Effects
           ↓
    Layer 6: Ability-Adding/Removing Effects
           ↓
    Layer 7: Power/Toughness Effects
        7a: Characteristic-Defining Abilities
        7b: Set P/T to specific values
        7c: Modify P/T (+N/+N, -N/-N)
        7d: Switch P/T
           ↓
Final Characteristics
```

Within each layer, effects are applied in **timestamp order**, unless **dependencies** override this.

## System Interactions

### Casting a Spell (Rule 601.2)

```
1. Announce spell (move to stack)
2. Choose modes (if modal)
3. Choose targets
4. Choose how to divide/distribute (if applicable)
5. Determine total cost (base + additional + increases - reductions)
6. Activate mana abilities (if needed)
7. Pay costs
8. Spell is now "cast" - triggers fire
```

### Resolving a Spell (Rule 608)

```
1. Check if spell is still legal (targets valid)
2. If all targets illegal → counter (fizzle)
3. Execute effects in order
4. If permanent spell → enter battlefield
5. If non-permanent → move to graveyard
6. State-based actions checked
7. Triggered abilities queued
8. Priority given to active player
```

### Combat Flow (Rules 506-511)

```
Beginning of Combat Step
    ↓
Declare Attackers Step
  - Active player declares attackers
  - Attacking triggers fire
    ↓
Declare Blockers Step
  - Defending player declares blockers
  - Blocking triggers fire
  - Attacker orders blockers
    ↓
Combat Damage Step
  - Assign damage
  - Deal damage simultaneously
  - (First strike creates extra damage step)
    ↓
End of Combat Step
  - "End of combat" triggers fire
  - Creatures removed from combat
```

## Implementation Guidelines

### 1. Immutability

Game state should be treated as immutable. Changes create new state snapshots, enabling:

- Undo/rollback for illegal actions
- History for "last known information"
- Replay/spectator features

### 2. Event Granularity

Events should be **fine-grained** enough for replacement effects:

- `DamageEvent` not `AttackEvent` (damage can be prevented individually)
- `ZoneChangeEvent` for each object (not batch moves)
- `CounterAddedEvent` per counter (for replacement)

### 3. Lazy Evaluation

Characteristics should be calculated **lazily** and **cached** with invalidation:

- Mark dirty when continuous effects change
- Recalculate on access
- Cache until next change

### 4. APNAP Order

Many simultaneous choices follow **Active Player, Nonactive Player** order:

- Triggered abilities going on stack
- Replacement effect choices
- Simultaneous actions

## File Organization

```
mtg-engine/
├── src/main/java/be/imgn/mtg/engine/
│   ├── event/               # GameEvent base, EventBus, GameEventProcessor
│   │   └── internal/        # DefaultEventBus, DefaultGameEventProcessor, EventModule
│   ├── replacement/         # Replacement effects
│   │   └── internal/        # DefaultReplacementEffectRegistry, ReplacementModule
│   ├── trigger/             # Trigger detection and queue
│   │   └── internal/        # DefaultTriggerDetector, DefaultTriggerQueue, TriggerModule
│   ├── resolver/            # Event resolvers
│   │   └── internal/        # ZoneChangeResolver, DamageResolver, etc.
│   ├── zone/                # Zone management + ZoneChangeEvent types
│   │   └── internal/        # Zone implementations
│   ├── game/                # Game, Player, LifeChangeEvent
│   │   └── internal/        # Player implementations
│   ├── object/              # GameObject hierarchy, TapEvent
│   ├── characteristics/     # Colors, types, CounterEvent
│   ├── combat/              # Combat system, DamageEvent
│   ├── stack/               # Stack and resolution
│   ├── ability/             # Ability types and parsing
│   ├── effect/              # Effects (continuous, one-shot)
│   ├── cost/                # Cost calculation and payment
│   ├── layer/               # Layer system for continuous effects
│   ├── sba/                 # State-based actions
│   ├── state/               # GameState management
│   │   └── internal/        # LastKnownInformation, GameStateModule
│   └── util/                # Utilities
```

## References

- [MTG Comprehensive Rules](https://magic.wizards.com/en/rules)
- [Rules 100-199](../rules/100-game-concepts.md): Game Concepts
- [Rules 200-299](../rules/200-parts-of-card.md): Parts of a Card
- [Rules 300-399](../rules/300-card-types.md): Card Types
- [Rules 400-499](../rules/400-zones.md): Zones
- [Rules 500-599](../rules/500-turn-structure.md): Turn Structure
- [Rules 600-699](../rules/600-spells-abilities.md): Spells, Abilities, Effects
- [Rules 700-799](../rules/700-additional-rules.md): Additional Rules
