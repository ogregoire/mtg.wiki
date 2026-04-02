# Zone System

Zones are the areas where game objects exist. The zone system manages object locations, visibility, and zone change events.

## Relevant Rules

- **Rule 400**: General (Zones)
- **Rule 401**: Library
- **Rule 402**: Hand
- **Rule 403**: Battlefield
- **Rule 404**: Graveyard
- **Rule 405**: Stack
- **Rule 406**: Exile
- **Rule 407**: Ante (obsolete)
- **Rule 408**: Command

## Zones Overview

```
┌───────────────────────────────────────────────────────────────┐
│                        GAME ZONES                             │
├───────────────────────────────────────────────────────────────┤
│  SHARED ZONES (one per game)                                  │
│  ┌─────────────┐  ┌───────────┐  ┌─────────────────────────┐  │
│  │ Battlefield │  │   Stack   │  │     Command Zone        │  │
│  │  (public)   │  │ (public)  │  │       (public)          │  │
│  └─────────────┘  └───────────┘  └─────────────────────────┘  │
├───────────────────────────────────────────────────────────────┤
│  PLAYER ZONES (one per player)                                │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐                  │
│  │  Library  │  │   Hand    │  │ Graveyard │                  │
│  │  (hidden) │  │ (hidden*) │  │ (public)  │                  │
│  └───────────┘  └───────────┘  └───────────┘                  │
├───────────────────────────────────────────────────────────────┤
│  SPECIAL ZONES                                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                         Exile                           │  │
│  │         (public, but face-down cards are hidden)        │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘

* Hand is hidden from opponents but known to owner
```

## Current Implementation

### Zone Type Enum

```java
public enum ZoneType {
    LIBRARY(false, true, false),    // hidden, ordered, per-player
    HAND(false, false, false),      // hidden, unordered, per-player
    BATTLEFIELD(true, false, true), // public, unordered, shared
    GRAVEYARD(true, true, false),   // public, ordered, per-player
    STACK(true, true, true),        // public, ordered, shared
    EXILE(true, false, true),       // public, unordered, shared
    COMMAND(true, false, true);     // public, unordered, shared

    private final boolean isPublic;
    private final boolean isOrdered;
    private final boolean isShared;

    public boolean isPublic() { return isPublic; }
    public boolean isOrdered() { return isOrdered; }
    public boolean isShared() { return isShared; }
    public boolean isPerPlayer() { return !isShared; }
}
```

### Generic Zone Interface

Zones are typed by their contents:

```java
public sealed interface Zone<T> permits Library, Hand, Battlefield,
        Graveyard, Stack, Exile, CommandZone {

    ZoneType type();
    int size();
    boolean isEmpty();
    boolean contains(ObjectId id);
    Optional<T> findById(ObjectId id);
    Stream<T> stream();
}
```

### Zone Contents by Type

| Zone | Interface | Contains | Notes |
|------|-----------|----------|-------|
| Library | `Zone<Card>` | Cards | Player's deck, ordered |
| Hand | `Zone<Card>` | Cards | Player's hand |
| Graveyard | `Zone<Card>` | Cards | Player's discard pile, ordered |
| Exile | `Zone<Card>` | Cards | Face-up or face-down |
| Battlefield | `Zone<Permanent>` | Permanents | Created from Card/Token |
| Stack | `Zone<StackObject>` | Spell, AbilityOnStack | LIFO order |
| Command | `Zone<GameObject>` | Cards, Emblems | Commanders and emblems |

### Player Zone Access

Players expose their zones directly:

```java
public interface Player {
    Library library();
    Hand hand();
    Graveyard graveyard();
}
```

### GameState

GameState aggregates all zones and provides unified access:

```java
public interface GameState {
    // Shared zones
    Battlefield battlefield();
    Stack stack();
    Exile exile();
    CommandZone commandZone();

    // Per-player zones (accessed via player)
    Library library(Player player);
    Hand hand(Player player);
    Graveyard graveyard(Player player);

    // Object lookup across all zones
    Optional<GameObject> findObject(ObjectId id);
    Optional<Zone<?>> findZone(ObjectId id);

    // Last known information
    LastKnownInformation lastKnownInformation();
}
```

GameState discovers player zones through the Player interface:

```java
public DefaultGameState(..., List<Player> players) {
    // Shared zones injected directly
    this.battlefield = battlefield;
    // ...

    // Player zones discovered from players
    for (var player : players) {
        libraries.put(player, player.library());
        hands.put(player, player.hand());
        graveyards.put(player, player.graveyard());
    }
}
```

## Zone Properties

| Zone | Public | Ordered | Owner | Contains |
|------|--------|---------|-------|----------|
| Library | No | Yes (top/bottom) | Player | Cards |
| Hand | No* | No | Player | Cards |
| Battlefield | Yes | No | Shared | Permanents |
| Graveyard | Yes | Yes | Player | Cards |
| Stack | Yes | Yes (LIFO) | Shared | Spells, Abilities |
| Exile | Yes** | No | Shared | Cards |
| Command | Yes | No | Shared | Commanders, Emblems |

\* Known to owner
\*\* Face-down exiled cards are hidden

## Library (Rule 401)

The library is a hidden, ordered zone:

```java
public non-sealed interface Library extends Zone<Card> {
    Player owner();

    Optional<Card> peekTop();
    List<Card> peekTop(int count);
    Optional<Card> drawTop();
    List<Card> drawTop(int count);
    Optional<Card> peekBottom();

    void putOnTop(Card card);
    void putOnTop(List<Card> cards);
    void putOnBottom(Card card);
    void putOnBottom(List<Card> cards);

    Optional<Card> remove(ObjectId id);
    void shuffle();
    List<Card> search(Predicate<Card> predicate);
}
```

### Library Rules

- Face-down by default (Rule 401.2)
- Owner controls order (Rule 401.4)
- "Infinite loops" while searching are handled (Rule 401.5)
- Searching doesn't require finding (Rule 701.19)

## Hand (Rule 402)

The hand is hidden from opponents but known to the owner:

```java
public non-sealed interface Hand extends Zone<Card> {
    Player owner();

    void add(Card card);
    void addAll(List<Card> cards);
    Optional<Card> remove(ObjectId id);
    List<Card> cards();
}
```

## Battlefield (Rule 403)

The battlefield contains all permanents:

```java
public non-sealed interface Battlefield extends Zone<Permanent> {
    void enter(Permanent permanent);
    Optional<Permanent> remove(ObjectId id);

    List<Permanent> controlledBy(Player player);
    List<Permanent> all();
}
```

### Battlefield Rules

- Only permanents exist here (Rule 403.1)
- Phased-out permanents are treated as non-existent (Rule 702.26)
- Permanents enter untapped unless specified (Rule 110.6)

## Graveyard (Rule 404)

The graveyard is public and ordered:

```java
public non-sealed interface Graveyard extends Zone<Card> {
    Player owner();

    Optional<Card> peekTop();
    void put(Card card);
    Optional<Card> remove(ObjectId id);
    List<Card> cards();
}
```

### Graveyard Rules

- Face-up, publicly known (Rule 404.2)
- Order maintained (Rule 404.3)
- Any player can look at any time (Rule 404.2)

## Stack (Rule 405)

The stack holds spells and abilities waiting to resolve:

```java
public non-sealed interface Stack extends Zone<StackObject> {
    void push(StackObject object);
    Optional<StackObject> peek();
    Optional<StackObject> pop();
    Optional<StackObject> remove(ObjectId id);
    List<StackObject> all();
}
```

### Stack Rules

- LIFO (Last In, First Out) (Rule 405.3)
- Resolves one at a time (Rule 405.5)
- Non-instant/non-flash spells only castable with empty stack (Rule 505.6)
- Split-second prevents casting while on stack (Rule 702.61)

## Exile (Rule 406)

Exile is a public zone for removed cards:

```java
public non-sealed interface Exile extends Zone<Card> {
    void exile(Card card);
    void exileFaceDown(Card card);
    boolean isFaceDown(ObjectId id);
    Optional<Card> remove(ObjectId id);
    List<Card> faceUp();
    List<Card> all();
}
```

### Exile Rules

- Face-up by default (Rule 406.2)
- Face-down exile has special rules (Rule 406.3)
- No inherent order (Rule 406.2)
- "Exile piles" for associated cards

## Command Zone (Rule 408)

Special zone for commanders, emblems, planes, etc.:

```java
public non-sealed interface CommandZone extends Zone<GameObject> {
    void addCommander(Card commander, Player owner);
    List<Card> commanders(Player owner);
    Optional<Card> removeCommander(ObjectId id);
    List<Card> allCommanders();
    List<GameObject> all();
}
```

## Object Storage

All game objects are stored in a central `ObjectStore`. Zones are thin views over the store — they delegate containment, counting, and streaming to it. The store maintains indexed maps for O(1) lookups.

### ObjectStore Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      ObjectStore                         │
│                                                         │
│  Primary indices:                                       │
│  ┌─────────────────────────────────────────────────┐    │
│  │  byZone:  Zone → List<GameObject>               │    │
│  │  zoneOf:  GameObject → Zone  (reverse lookup)    │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
│  Secondary indices:                                     │
│  ┌─────────────────────────────────────────────────┐    │
│  │  byController:      Player → List<Permanent>    │    │
│  │  faceDown:          Set<GameObject>              │    │
│  │  commandersByOwner: Player → List<Card>          │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
│  All comparisons use identity (==), matching MTG's      │
│  object identity rules.                                 │
└────────────────────┬────────────────────────────────────┘
                     │
       ┌─────────────┼──────────────┐
       ▼             ▼              ▼
  ┌──────────┐ ┌──────────┐ ┌────────────┐
  │   Hand   │ │  Exile   │ │ Battlefield│  ... (all zones)
  │  (view)  │ │  (view)  │ │   (view)   │
  └──────────┘ └──────────┘ └────────────┘
```

### Zone Delegation Patterns

Zones fall into two categories:

**Unordered zones** (Hand, Exile) are pure views — they delegate all operations to ObjectStore.

**Ordered zones** (Library, Graveyard, Stack) maintain their own ordering list for position-dependent operations (`peekTop`, `drawTop`, LIFO) but still call `store.add()`/`store.remove()` to keep the central indices in sync. The ordering list is the source of truth for iteration order.

| Zone | Owns ordering? | Secondary index in store |
|------|---------------|--------------------------|
| Hand | No | — |
| Exile | No | `faceDown` |
| Battlefield | No | `byController` |
| CommandZone | No | `commandersByOwner` |
| Library | Yes (`List<Card>`) | — |
| Graveyard | Yes (`List<Card>`) | — |
| Stack | Yes (`Deque<StackObject>`) | — |

### GameState

GameState aggregates zones and delegates cross-zone queries to the store:

- `objects()` → streams all `LocatedObject` entries from the store
- `findZone(object)` → O(1) reverse lookup via `zoneOf` map
- `select(selector, perspective)` → streams store objects + players, filtered by selector

## Future: Zone Change Orchestration

Zone changes will be orchestrated by `GameEventProcessor` (not yet implemented):

```
┌───────────────────────────────────────────────────────────────┐
│                   ZONE ORCHESTRATION                          │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                    Requesters                           │  │
│  │  SpellCastingProcess, Resolver, SBAEngine, CombatMgr    │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │ "move object to zone"          │
│                              ▼                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                GameEventProcessor                       │  │
│  │           (Single entry point for zone moves)           │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│        ┌─────────────────────┼─────────────────────────────┐  │
│        ▼                     ▼                             ▼  │
│  ┌───────────┐        ┌────────────┐        ┌───────────┐    │
│  │  Library  │        │ Battlefield│        │ Graveyard │    │
│  └───────────┘        └────────────┘        └───────────┘    │
└───────────────────────────────────────────────────────────────┘
```

### How Zone Changes Will Work

```
┌───────────────────────────────────────────────────────────────┐
│               HOW DOES A ZONE CHANGE HAPPEN?                  │
│                                                               │
│  Example: Creature dies (battlefield → graveyard)             │
│                                                               │
│  1. SBAEngine detects lethal damage                           │
│     │                                                         │
│     ▼                                                         │
│  2. Calls processor.destroy(creatureId, cause)                │
│     │                                                         │
│     ▼                                                         │
│  3. GameEventProcessor checks replacement effects            │
│     ("If ~ would die, exile it instead")                      │
│     │                                                         │
│     ▼                                                         │
│  4. LastKnownInfo stores creature snapshot                    │
│     │                                                         │
│     ▼                                                         │
│  5. Zone operations execute:                                  │
│     • Removes permanent from battlefield                      │
│     • Card moves to graveyard                                 │
│     │                                                         │
│     ▼                                                         │
│  6. EventBus.post(diesEvent) → triggers detected              │
└───────────────────────────────────────────────────────────────┘
```

## Last Known Information (Rule 400.7)

When triggers reference objects that have moved:

```java
public interface LastKnownInformation {
    Optional<ObjectSnapshot> get(ObjectId id);
    void store(ObjectId id, ObjectSnapshot snapshot);
    void clear(ObjectId id);
}

public record ObjectSnapshot(
    ObjectId id,
    ZoneType zone,
    Player owner,
    Player controller,
    // ... characteristics, counters, damage, etc.
) {}
```

## Guice Module Structure

```
Game Injector
├── SharedZonesModule
│   ├── Battlefield (singleton)
│   ├── Stack (singleton)
│   ├── Exile (singleton)
│   └── CommandZone (singleton)
├── GameStateModule
│   ├── GameState (singleton, receives List<Player>)
│   └── LastKnownInformation (singleton)
│
├── Player 1 Child Injector
│   └── PlayerZonesModule
│       ├── Library (singleton)
│       ├── Hand (singleton)
│       └── Graveyard (singleton)
│
└── Player 2 Child Injector
    └── PlayerZonesModule
        ├── Library (singleton)
        ├── Hand (singleton)
        └── Graveyard (singleton)
```

## Related Systems

- [Object System](object-system.md) - What exists in zones
- [Event System](event-system.md) - Zone change events
- [Stack System](stack-system.md) - The stack zone
- [State-Based Actions](state-based-actions.md) - Tokens leaving battlefield
