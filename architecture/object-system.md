# Object System

The object system manages all game objects: cards, permanents, spells, tokens, abilities on the stack, emblems, and copies.

## Relevant Rules

- **Rule 108**: Cards
- **Rule 109**: Objects
- **Rule 110**: Permanents
- **Rule 111**: Tokens
- **Rule 112**: Spells
- **Rule 113**: Abilities
- **Rule 200-213**: Parts of a Card (Characteristics)
- **Rule 707**: Copying Objects

## Object Hierarchy

```
┌───────────────────────────────────────────────────────────────┐
│                        GameObject                             │
│               (sealed interface - all game objects)           │
├───────────────────────────────────────────────────────────────┤
│  ┌───────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │   Card    │  │    Token    │  │       CardCopy          │  │
│  │ (in zones)│  │(battlefield)│  │    (copy of a card)     │  │
│  └─────┬─────┘  └──────┬──────┘  └───────────┬─────────────┘  │
│        │               │                      │               │
│        └───────┬───────┴──────────────────────┘               │
│                ↓                                              │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                   PermanentSource                       │  │
│  │       (can become a permanent on the battlefield)       │  │
│  └─────────────────────────────────────────────────────────┘  │
│        │               │                      │               │
│        ↓               ↓                      ↓               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                      Permanent                          │  │
│  │            (on the battlefield - has status)            │  │
│  └─────────────────────────────────────────────────────────┘  │
├───────────────────────────────────────────────────────────────┤
│  ┌───────────┐  ┌───────────────────────────────────────┐     │
│  │   Spell   │  │          AbilityOnStack               │     │
│  │ (on stack)│  │   (triggered/activated on stack)      │     │
│  └───────────┘  └───────────────────────────────────────┘     │
│        └────────────────────┬───────────────────────────┘     │
│                             ↓                                 │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                     StackObject                         │  │
│  │    (objects on the stack - can be countered/resolve)    │  │
│  └─────────────────────────────────────────────────────────┘  │
├───────────────────────────────────────────────────────────────┤
│  ┌───────────┐                                                │
│  │  Emblem   │  (in command zone, no characteristics)         │
│  └───────────┘                                                │
└───────────────────────────────────────────────────────────────┘
```

## Who Is Responsible?

```
┌───────────────────────────────────────────────────────────────┐
│                   OBJECT ORCHESTRATION                        │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                   ObjectFactory                         │  │
│  │     (Creates cards, tokens, copies, abilities)          │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│        ┌─────────────────────┼─────────────────────────────┐  │
│        ▼                     ▼                             ▼  │
│  ┌───────────┐        ┌────────────┐        ┌───────────┐    │
│  │CardCreator│        │TokenCreator│        │CopyCreator│    │
│  └───────────┘        └────────────┘        └───────────┘    │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                CharacteristicsCalculator                │  │
│  │        (Lazily calculates via LayerSystem)              │  │
│  └─────────────────────────────────────────────────────────┘  │
│                              │                                │
│                              ▼                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                    LayerSystem                          │  │
│  │    (Applies copy effects, type changes, P/T mods)       │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

### How Are Objects Created?

```
┌───────────────────────────────────────────────────────────────┐
│                HOW ARE OBJECTS CREATED?                       │
│                                                               │
│  Cards (game start):                                          │
│  1. DeckLoader loads deck list                                │
│  2. CardDatabase looks up card definitions                    │
│  3. ObjectFactory.createCard() for each card                  │
│  4. Cards added to player's library                           │
│                                                               │
│  Tokens (during game):                                        │
│  1. Resolver executes "create a token" effect                 │
│  2. Calls ObjectFactory.createToken(blueprint)                │
│  3. GameActionProcessor.enterBattlefield(token)               │
│                                                               │
│  Copies (during game):                                        │
│  1. Resolver executes "becomes a copy" or "create a copy"     │
│  2. CopyCreator.createCopy(original)                          │
│  3. Copies copiable values (Rule 707.2)                       │
│  4. Registers copy effect with ContinuousEffectRegistry       │
└───────────────────────────────────────────────────────────────┘
```

### How Are Characteristics Calculated?

```
┌───────────────────────────────────────────────────────────────┐
│            HOW ARE CHARACTERISTICS CALCULATED?                │
│                                                               │
│  1. Component needs characteristics (e.g., SBA needs P/T)     │
│     │                                                         │
│     ▼                                                         │
│  2. Calls permanent.characteristics(state)                    │
│     │                                                         │
│     ▼                                                         │
│  3. CharacteristicsCalculator checks cache                    │
│     │                                                         │
│     ├── Cache valid → return cached value                     │
│     │                                                         │
│     ├── Cache invalid or missing:                             │
│     │   │                                                     │
│     │   ▼                                                     │
│     │   4. Start with copiable values (printed or copy)       │
│     │   │                                                     │
│     │   ▼                                                     │
│     │   5. LayerSystem applies effects in order (1→7)         │
│     │   │                                                     │
│     │   ▼                                                     │
│     │   6. Cache result, return                               │
│     │                                                         │
│     ▼                                                         │
│  7. Result returned to caller                                 │
└───────────────────────────────────────────────────────────────┘
```

### Key Classes

```java
/** Creates all game objects */
class ObjectFactory {
    private final ObjectIdGenerator idGenerator;
    private final CardDatabase cardDatabase;

    /** Create a card from deck list */
    public Card createCard(CardName name, Player owner) {
        var definition = cardDatabase.getDefinition(name);
        return new Card(
            idGenerator.nextId(),
            owner,
            definition.copiableValues()
        );
    }

    /** Create a token from blueprint */
    public Token createToken(TokenBlueprint blueprint, Player owner) {
        return new Token(
            idGenerator.nextId(),
            owner,
            blueprint
        );
    }

    /** Create a copy of an object */
    public Copy createCopy(GameObject original, Player owner) {
        return new Copy(
            idGenerator.nextId(),
            owner,
            original.copiableValues()  // Rule 707.2
        );
    }
}

/** Calculates characteristics through layers */
class CharacteristicsCalculator {
    private final LayerSystem layerSystem;
    private final Cache<ObjectId, Characteristics> cache;

    public Characteristics calculate(ObjectId objectId, GameState state) {
        return cache.get(objectId, () -> {
            var base = state.getObject(objectId).copiableValues();
            return layerSystem.applyAllLayers(objectId, base, state);
        });
    }

    /** Called when continuous effects change */
    public void invalidateCache(ObjectId objectId) {
        cache.invalidate(objectId);
    }
}
```

### Integration with Other Systems

| System                | Role with Objects                                   |
|-----------------------|-----------------------------------------------------|
| ObjectFactory         | Creates cards, tokens, copies                       |
| CharacteristicsCalc.  | Calculates characteristics via LayerSystem          |
| LayerSystem           | Applies continuous effects to characteristics       |
| GameState             | Aggregates all zones, provides object lookup        |
| ObjectIdGenerator     | Assigns unique IDs to all objects                   |
| CardDatabase          | Provides card definitions for card creation         |
| ContinuousEffectReg.  | Stores copy/modification effects for layer system   |

## Object Identity

Every object has a unique identity that persists within a zone:

```java
record ObjectId(UUID value) {
    public static ObjectId generate() {
        return new ObjectId(UUIDv7.generate());
    }
}
```

### Zone Change Identity Rule (Rule 400.7)

When an object moves to a new zone, it becomes a **new object** with no memory of its previous existence.

Zone changes are orchestrated by `GameActionProcessor` (not yet implemented). Currently, zones are data structures accessed through `GameState`:

```java
// Current: GameState provides zone access
public interface GameState {
    Optional<GameObject> findObject(ObjectId id);
    Optional<Zone<?>> findZone(ObjectId id);
    // ... zone accessors
}

// Future: GameActionProcessor will handle zone moves with proper
// replacement effects, LKI, and event firing
```

Exceptions (object "remembers" itself):
- Returns to hand/library from stack (spell countered/resolved)
- Effects that track "that card" across zones
- Linked abilities that reference specific objects

## Characteristics

Characteristics are the properties that define an object (Rule 109.3):

| Characteristic | Rule | Description |
|---------------|------|-------------|
| Name | 201 | The card's name |
| Mana Cost | 202 | Cost to cast (defines mana value) |
| Color | 105, 202 | Derived from mana cost or color indicator |
| Color Indicator | 204 | Explicit color marker |
| Card Type | 205 | Artifact, Creature, etc. |
| Subtype | 205.3 | Creature types, land types, etc. |
| Supertype | 205.4 | Basic, Legendary, Snow, World |
| Rules Text | 207 | Abilities and effects |
| Abilities | 113 | Parsed from rules text |
| Power/Toughness | 208 | For creatures |
| Loyalty | 209 | For planeswalkers |
| Defense | 210 | For battles |
| Hand Modifier | 211 | For Vanguard |
| Life Modifier | 212 | For Vanguard |

### Copiable Values (Rule 707.2)

When copying an object, only copiable values are copied:

```java
interface CopiableValues {
    String name();
    ManaCost manaCost();
    Optional<ColorIndicator> colorIndicator();
    Types types();
    Supertypes supertypes();
    Subtypes subtypes();
    String rulesText();
    Abilities abilities();
    Optional<Power> power();
    Optional<Toughness> toughness();
    Optional<Loyalty> loyalty();
    Optional<Defense> defense();
}
```

**Not copiable**: Counters, damage, status (tapped/flipped/etc.), attached objects, choices made.

### Characteristic-Defining Abilities (CDA) (Rule 604.3)

Some abilities define characteristics and work in all zones:

```java
interface CharacteristicDefiningAbility extends StaticAbility {
    /** Which characteristic this defines */
    CharacteristicType definesCharacteristic();

    /** Calculate the value */
    Object calculateValue(GameObject self, GameState state);
}

// Example: Tarmogoyf's power/toughness
class TarmogoyfPT implements CharacteristicDefiningAbility {
    @Override
    public CharacteristicType definesCharacteristic() {
        return CharacteristicType.POWER_TOUGHNESS;
    }

    @Override
    public Object calculateValue(GameObject self, GameState state) {
        int types = state.allGraveyards().stream()
            .flatMap(gy -> gy.cards().stream())
            .map(c -> c.types())
            .flatMap(t -> t.stream())
            .collect(Collectors.toSet())
            .size();
        return new PowerToughness(types, types + 1);
    }
}
```

## Ownership and Control

Every object has an owner and (if relevant) a controller:

```java
interface Owned {
    /** The player who owns this object (never changes) */
    Player owner();
}

interface Controlled extends Owned {
    /** The player who controls this object (can change) */
    Player controller();
}
```

### Ownership Rules (Rule 108.3)

- Owner of a card = player who started with it in their deck
- Owner of a token = player who created it
- Owner of a copy = player who created it
- Objects always go to owner's zones (hand, graveyard, library)

### Control Rules (Rule 110.2)

- Default controller = owner
- Control-changing effects override this
- Control is tracked through the layer system

## Object Status (Rule 110.5)

Permanents have status (not a characteristic):

```java
record ObjectStatus(
    boolean tapped,
    boolean flipped,
    boolean faceDown,
    boolean phasedOut,
    boolean transformed,   // for DFCs
    boolean monstrous,     // for Monstrosity
    boolean renowned       // for Renown
) {
    public static final ObjectStatus DEFAULT = new ObjectStatus(
        false, false, false, false, false, false, false
    );
}
```

## Cards

Cards exist in all zones except the stack (where they become spells):

```java
interface Card extends GameObject, PermanentSource, SpellSource {
    /** The printed/base characteristics */
    CopiableValues printedValues();

    /** Whether this is a token card (some tokens are represented by cards) */
    boolean isTokenCard();
}
```

## Tokens

Tokens are created by effects, not from cards:

```java
interface Token extends GameObject, PermanentSource {
    /** The effect that created this token */
    TokenBlueprint blueprint();

    /** Tokens don't exist outside the battlefield (Rule 111.8) */
    default boolean existsIn(Zone zone) {
        return zone == Zone.BATTLEFIELD;
    }
}

record TokenBlueprint(
    String name,
    Colors colors,
    Types types,
    Subtypes subtypes,
    Optional<Power> power,
    Optional<Toughness> toughness,
    Abilities abilities
) {}
```

### Token Rules

- Tokens cease to exist when they leave the battlefield (Rule 111.8)
- Tokens can momentarily exist in other zones (for triggers)
- Some effects create "token copies" of cards

## Spells

Spells exist only on the stack:

```java
interface Spell extends StackObject {
    /** What this spell will become when it resolves */
    SpellSource source();

    /** Targets chosen during casting */
    TargetChoices targets();

    /** Modes chosen during casting */
    ModeChoices modes();

    /** Additional costs paid */
    AdditionalCosts additionalCosts();

    /** X values if applicable */
    Map<String, Integer> xValues();
}
```

## Permanents

Permanents exist on the battlefield:

```java
interface Permanent extends GameObject, Controlled {
    /** What this permanent came from */
    PermanentSource source();

    /** Current status */
    ObjectStatus status();

    /** Attached objects (equipment, auras) */
    Set<ObjectId> attachments();

    /** What this is attached to (if an Aura/Equipment) */
    Optional<ObjectId> attachedTo();

    /** Counters on this permanent */
    Counters counters();

    /** Damage marked on this permanent */
    int markedDamage();

    /** Whether this entered the battlefield this turn */
    boolean enteredThisTurn();

    /** Whether this has summoning sickness */
    boolean hasSummoningSickness();
}
```

## Abilities on the Stack

Activated and triggered abilities become objects on the stack:

```java
interface AbilityOnStack extends StackObject {
    /** The source permanent/object */
    ObjectId source();

    /** The ability being used */
    Ability ability();

    /** Targets if applicable */
    TargetChoices targets();

    /** Modes if applicable */
    ModeChoices modes();
}
```

## Copies

Copies can be of cards or permanents:

```java
interface CardCopy extends GameObject, PermanentSource, SpellSource {
    /** What this is a copy of */
    ObjectId original();

    /** Copiable values (from original, possibly modified) */
    CopiableValues copiableValues();
}
```

### Copy Rules (Rule 707)

- Copy effects happen in Layer 1
- Copies have the copiable values of the original
- "Becomes a copy" vs "Create a copy" distinction
- Copy effects can add or modify characteristics

## Emblems

Emblems exist in the command zone and have abilities but no other characteristics:

```java
interface Emblem extends GameObject, Owned {
    /** The abilities of this emblem */
    Abilities abilities();

    /** Emblems cannot be interacted with */
    default boolean canBeTargeted() { return false; }
    default boolean canBeDestroyed() { return false; }
}
```

## Object Creation

Objects are created through builders:

```java
// Creating a card
Card card = Card.builder()
    .id(ObjectId.generate())
    .owner(playerId)
    .printedValues(cardPrinting.copiableValues())
    .build();

// Creating a token
Token token = Token.builder()
    .id(ObjectId.generate())
    .owner(playerId)
    .blueprint(TokenBlueprints.SOLDIER_1_1_WHITE)
    .build();

// Creating a permanent from a card
Permanent permanent = card.enterBattlefield(controller, state);
```

## Implementation Notes

### Lazy Characteristic Calculation

Characteristics should be calculated lazily through the layer system:

```java
interface GameObject {
    /** Get current characteristics (calculated through layers) */
    Characteristics characteristics(GameState state);

    /** Get base/printed characteristics */
    CopiableValues baseCharacteristics();
}
```

### Object Identity Tracking

The engine must track object identity across zone changes for:
- "That card" references
- Linked abilities
- "If you do" conditionals

```java
interface ObjectTracker {
    /** Track an object moving zones */
    void track(ObjectId oldId, ObjectId newId, Zone from, Zone to);

    /** Find the new ID of a tracked object */
    Optional<ObjectId> findCurrent(ObjectId originalId);
}
```

## Related Systems

- [Zone System](zone-system.md) - Where objects exist
- [Layer System](layer-system.md) - How characteristics are calculated
- [Stack System](stack-system.md) - Spells and abilities on the stack
- [Event System](event-system.md) - Object creation/destruction events
