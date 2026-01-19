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

## Who Is Responsible?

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
│  │                GameActionProcessor                      │  │
│  │           (Single entry point for zone moves)           │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│                              ▼                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                    ZoneManager                          │  │
│  │       (Executes moves, assigns new object IDs)          │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│        ┌─────────────────────┼─────────────────────────────┐  │
│        ▼                     ▼                             ▼  │
│  ┌───────────┐        ┌────────────┐        ┌───────────┐    │
│  │  Library  │        │ Battlefield│        │ Graveyard │    │
│  └───────────┘        └────────────┘        └───────────┘    │
└───────────────────────────────────────────────────────────────┘
```

### How Does a Zone Change Happen?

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
│  3. GameActionProcessor checks replacement effects            │
│     ("If ~ would die, exile it instead")                      │
│     │                                                         │
│     ▼                                                         │
│  4. LastKnownInfo stores creature snapshot                    │
│     │                                                         │
│     ▼                                                         │
│  5. ZoneManager.move(creatureId, GRAVEYARD)                   │
│     • Removes from battlefield                                │
│     • Assigns new ObjectId for graveyard                      │
│     • Adds card to graveyard                                  │
│     │                                                         │
│     ▼                                                         │
│  6. EventFactory creates DiesEvent                            │
│     │                                                         │
│     ▼                                                         │
│  7. EventBus.post(diesEvent) → triggers detected              │
└───────────────────────────────────────────────────────────────┘
```

### Key Classes

```java
/** All zone changes go through GameActionProcessor */
class GameActionProcessor {
    private final ZoneManager zoneManager;
    private final ReplacementEffectRegistry replacements;
    private final LastKnownInformation lki;
    private final EventBus eventBus;

    public void moveToZone(ObjectId objectId, Zone destination, Cause cause) {
        // 1. Check for replacement effects
        var event = new PendingZoneChange(objectId, destination, cause);
        event = replacements.applyAll(event);

        // 2. Store LKI before the move
        lki.store(objectId, createSnapshot(objectId));

        // 3. Execute the zone change
        var result = zoneManager.move(objectId, event.destination(), cause);

        // 4. Create and post appropriate event
        var zoneEvent = createZoneChangeEvent(result);
        eventBus.post(zoneEvent);
    }
}

/** Manages the actual zone data structures */
class ZoneManager {
    private final Map<ZoneType, Zone> sharedZones;
    private final Map<PlayerId, Map<ZoneType, Zone>> playerZones;
    private final ObjectIdGenerator idGenerator;

    public ZoneChangeResult move(ObjectId objectId, Zone destination, Cause cause) {
        // Find current zone
        var sourceZone = findZone(objectId);
        var object = sourceZone.remove(objectId);

        // Assign new identity (Rule 400.7)
        var newId = idGenerator.nextId();
        var newObject = object.withId(newId);

        // Add to destination
        destination.add(newObject);

        return new ZoneChangeResult(objectId, newId, sourceZone, destination);
    }
}
```

### Integration with Other Systems

| System                | Role with Zones                                     |
|-----------------------|-----------------------------------------------------|
| GameActionProcessor   | Entry point for all zone changes                    |
| ZoneManager           | Low-level zone operations, ID reassignment          |
| ReplacementEffectReg. | Modifies destination before move happens            |
| LastKnownInformation  | Stores snapshots before moves for trigger reference |
| StaticAbilityScanner  | Called when permanents enter battlefield            |
| EventBus              | Notified after zone changes complete                |
| TriggerRegistry       | Detects "enters", "leaves", "dies" triggers         |

## Zone Interface

```java
interface Zone {
    /** Zone type identifier */
    ZoneType type();

    /** Owner of this zone (null for shared zones) */
    Optional<PlayerId> owner();

    /** Whether this zone's contents are public */
    boolean isPublic();

    /** All objects currently in this zone */
    List<GameObject> objects();

    /** Find an object by ID */
    Optional<GameObject> findObject(ObjectId id);

    /** Check if zone contains an object */
    boolean contains(ObjectId id);
}

enum ZoneType {
    LIBRARY,
    HAND,
    BATTLEFIELD,
    GRAVEYARD,
    STACK,
    EXILE,
    COMMAND
}
```

## Zone Properties

| Zone | Public | Ordered | Owner | Objects |
|------|--------|---------|-------|---------|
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
interface Library extends Zone {
    /** Draw from top (removes and returns) */
    Optional<Card> drawTop();

    /** Look at top N cards */
    List<Card> peekTop(int n);

    /** Put card on top */
    void putOnTop(Card card);

    /** Put card on bottom */
    void putOnBottom(Card card);

    /** Put card at specific position from top */
    void putAt(Card card, int positionFromTop);

    /** Shuffle the library */
    void shuffle();

    /** Search the library (reveals to searcher) */
    List<Card> search(Predicate<Card> condition);

    /** Number of cards */
    int size();

    /** Check if empty */
    boolean isEmpty();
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
interface Hand extends Zone {
    /** Cards in hand */
    List<Card> cards();

    /** Revealed cards (known to all) */
    Set<ObjectId> revealedCards();

    /** Reveal a card */
    void reveal(ObjectId cardId);

    /** Hide a revealed card */
    void hideRevealed(ObjectId cardId);

    /** Maximum hand size (default 7) */
    int maxSize();
}
```

## Battlefield (Rule 403)

The battlefield contains all permanents:

```java
interface Battlefield extends Zone {
    /** All permanents */
    List<Permanent> permanents();

    /** Permanents controlled by a player */
    List<Permanent> controlledBy(PlayerId player);

    /** Permanents owned by a player */
    List<Permanent> ownedBy(PlayerId player);

    /** Find permanents matching criteria */
    List<Permanent> find(Predicate<Permanent> condition);

    /** Creatures only */
    List<Permanent> creatures();

    /** Lands only */
    List<Permanent> lands();

    /** Enter the battlefield */
    Permanent enter(PermanentSource source, PlayerId controller);

    /** Leave the battlefield */
    void leave(ObjectId permanentId);
}
```

### Battlefield Rules

- Only permanents exist here (Rule 403.1)
- Phased-out permanents are treated as non-existent (Rule 702.26)
- Permanents enter untapped unless specified (Rule 110.6)

## Graveyard (Rule 404)

The graveyard is public and ordered:

```java
interface Graveyard extends Zone {
    /** Cards from top to bottom */
    List<Card> cards();

    /** Most recently added card */
    Optional<Card> top();

    /** Put card in graveyard (on top) */
    void put(Card card);

    /** Get card by position (0 = top) */
    Card at(int position);

    /** Card types present (for Tarmogoyf, Delirium) */
    Set<Type> cardTypesPresent();
}
```

### Graveyard Rules

- Face-up, publicly known (Rule 404.2)
- Order maintained (Rule 404.3)
- Any player can look at any time (Rule 404.2)

## Stack (Rule 405)

The stack holds spells and abilities waiting to resolve:

```java
interface Stack extends Zone {
    /** All objects on stack (top first) */
    List<StackObject> objects();

    /** Top object (will resolve next) */
    Optional<StackObject> top();

    /** Push a spell onto the stack */
    void push(Spell spell);

    /** Push an ability onto the stack */
    void push(AbilityOnStack ability);

    /** Resolve the top object */
    void resolveTop(GameState state);

    /** Remove object (countered, etc.) */
    void remove(ObjectId id);

    /** Check if empty */
    boolean isEmpty();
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
interface Exile extends Zone {
    /** All exiled cards */
    List<Card> cards();

    /** Cards exiled face-down */
    Set<ObjectId> faceDownCards();

    /** Cards exiled by a specific effect */
    List<Card> exiledBy(ObjectId source);

    /** Exile a card */
    void exile(Card card, ObjectId source, boolean faceDown);

    /** Return from exile */
    void returnFrom(ObjectId cardId);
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
interface CommandZone extends Zone {
    /** Commanders in command zone */
    List<Card> commanders();

    /** Emblems */
    List<Emblem> emblems();

    /** Add an emblem */
    void addEmblem(Emblem emblem);

    /** Commander tax (times cast from command zone) */
    int commanderTax(ObjectId commanderId);
}
```

## Zone Changes

Zone changes are fundamental events that trigger abilities:

```java
interface ZoneChangeEvent extends Event {
    ObjectId objectId();
    Zone sourceZone();
    Zone destinationZone();
    Cause cause();
}

// Specific zone change events for triggers/replacement
record EntersBattlefieldEvent(ObjectId id, Zone from, PermanentSource source)
    implements ZoneChangeEvent {}
record LeavesBattlefieldEvent(ObjectId id, Zone to, Permanent permanent)
    implements ZoneChangeEvent {}
record DiesEvent(ObjectId id, Permanent creature)
    implements ZoneChangeEvent {}  // Battlefield → Graveyard for creatures
record DrawEvent(PlayerId player, ObjectId cardId)
    implements ZoneChangeEvent {}
record DiscardEvent(PlayerId player, ObjectId cardId, Cause cause)
    implements ZoneChangeEvent {}
record MillEvent(PlayerId player, ObjectId cardId)
    implements ZoneChangeEvent {}
```

### Zone Change Identity (Rule 400.7)

When an object changes zones, it becomes a **new object**:

```java
interface ZoneManager {
    /** Move object between zones */
    ZoneChangeResult move(ObjectId objectId, Zone destination, Cause cause);

    /** Move multiple objects (for simultaneous movement) */
    List<ZoneChangeResult> moveAll(List<ObjectId> objectIds, Zone destination, Cause cause);
}

record ZoneChangeResult(
    ObjectId previousId,
    ObjectId newId,  // New identity in new zone
    Zone from,
    Zone to,
    ObjectSnapshot lastKnownInfo
) {}
```

### Last Known Information (Rule 400.7)

When triggers reference objects that have moved:

```java
interface LastKnownInformation {
    /** Get LKI for an object that may have moved */
    ObjectSnapshot get(ObjectId originalId);

    /** Store LKI when object moves */
    void store(ObjectId id, ObjectSnapshot snapshot);
}

record ObjectSnapshot(
    ObjectId id,
    Zone zone,
    PlayerId owner,
    PlayerId controller,
    Characteristics characteristics,
    ObjectStatus status,
    Counters counters,
    int markedDamage
) {}
```

## Zone Visibility

Different players see different information:

```java
interface ZoneView {
    /** What a specific player can see in a zone */
    List<ObjectView> visibleTo(PlayerId viewer);
}

sealed interface ObjectView {
    ObjectId id();

    record FullView(ObjectId id, GameObject object) implements ObjectView {}
    record HiddenView(ObjectId id) implements ObjectView {}  // Card back only
    record PartialView(ObjectId id, /* limited info */) implements ObjectView {}
}
```

## Implementation Notes

### Efficient Lookups

Zones should support efficient lookups:

```java
class BattlefieldImpl implements Battlefield {
    private final Map<ObjectId, Permanent> byId = new HashMap<>();
    private final Multimap<PlayerId, Permanent> byController = HashMultimap.create();
    private final Multimap<Type, Permanent> byType = HashMultimap.create();

    // Fast lookups by ID, controller, and type
}
```

### Atomic Zone Changes

Multiple zone changes from a single event should be atomic:

```java
try (var batch = zoneManager.batch()) {
    zoneManager.move(card1, Zone.GRAVEYARD, cause);
    zoneManager.move(card2, Zone.GRAVEYARD, cause);
    // Both moves complete atomically
}
```

### Event Ordering

Zone changes generate events in order:
1. Object leaves source zone
2. Object enters destination zone
3. Triggers from leaving checked (LKI used)
4. Triggers from entering checked

## Related Systems

- [Object System](object-system.md) - What exists in zones
- [Event System](event-system.md) - Zone change events
- [Stack System](stack-system.md) - The stack zone
- [State-Based Actions](state-based-actions.md) - Tokens leaving battlefield
