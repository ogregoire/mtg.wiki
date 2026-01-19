# Layer System

The layer system determines how continuous effects modify characteristics. Effects are applied in a specific order to produce the final characteristics of objects.

## Orchestration

### Who Is Responsible?

```
┌───────────────────────────────────────────────────────────────┐
│                  LAYER SYSTEM COMPONENTS                      │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  CharacteristicsCalculator                              │  │
│  │  • Entry point for "what are this object's stats?"      │  │
│  │  • Called whenever characteristics are needed           │  │
│  │  • Delegates to LayerSystem for calculation             │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│                           ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  LayerSystem                                            │  │
│  │  • Applies effects layer by layer (1-7)                 │  │
│  │  • Handles timestamp ordering within layers             │  │
│  │  • Resolves dependencies between effects                │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│           ┌───────────────┼───────────────┐                   │
│           ▼               ▼               ▼                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐    │
│  │ Continuous  │  │ Dependency  │  │  Characteristics    │    │
│  │   Effect    │  │  Resolver   │  │      Cache          │    │
│  │  Registry   │  │             │  │                     │    │
│  │             │  │ Determines  │  │ Caches results      │    │
│  │ Tracks all  │  │ effect      │  │ until invalidated   │    │
│  │ active      │  │ ordering    │  │                     │    │
│  │ effects     │  │             │  │                     │    │
│  └─────────────┘  └─────────────┘  └─────────────────────┘    │
└───────────────────────────────────────────────────────────────┘
```

| Component | Responsibility | Called By |
|-----------|---------------|-----------|
| `CharacteristicsCalculator` | Entry point; asks "what are X's characteristics?" | Anyone needing characteristics |
| `LayerSystem` | Applies all effects in layer order | `CharacteristicsCalculator` |
| `ContinuousEffectRegistry` | Tracks all active continuous effects | Layer system queries this |
| `DependencyResolver` | Determines effect ordering within a layer | `LayerSystem` |
| `CharacteristicsCache` | Caches calculated values; invalidated on change | `CharacteristicsCalculator` |

### How Are Continuous Effects Discovered?

Continuous effects come from **static abilities** on permanents (and some spells/abilities while resolving).

```
┌───────────────────────────────────────────────────────────────┐
│            CONTINUOUS EFFECT DISCOVERY                        │
│                                                               │
│  Permanent enters battlefield                                 │
│           │                                                   │
│           ▼                                                   │
│  GameActionProcessor resolves ETB event                       │
│           │                                                   │
│           ▼                                                   │
│  StaticAbilityScanner scans permanent's abilities             │
│           │                                                   │
│           ▼                                                   │
│  For each StaticAbility:                                      │
│           │                                                   │
│           ├── Does it produce a ContinuousEffect?             │
│           │   YES → Register with ContinuousEffectRegistry    │
│           │         with timestamp = now                      │
│           │                                                   │
│           ├── Does it produce a CostModifier?                 │
│           │   YES → Register with CostModifierRegistry        │
│           │                                                   │
│           └── Does it produce a ReplacementEffect?            │
│               YES → Register with ReplacementEffectRegistry   │
│                                                               │
│  ─────────────────────────────────────────────────────────    │
│                                                               │
│  Permanent leaves battlefield                                 │
│           │                                                   │
│           ▼                                                   │
│  All registries unregister effects from that source           │
│           │                                                   │
│           ▼                                                   │
│  CharacteristicsCache.invalidateAll()                         │
└───────────────────────────────────────────────────────────────┘
```

```java
class ContinuousEffectRegistry {
    private final List<RegisteredEffect> effects = new ArrayList<>();

    record RegisteredEffect(
        ContinuousEffect effect,
        ObjectId source,
        Timestamp timestamp,
        Duration duration
    ) {}

    /** Called when a permanent with a static ability enters */
    void register(ContinuousEffect effect, ObjectId source, Timestamp timestamp) {
        effects.add(new RegisteredEffect(effect, source, timestamp, Duration.STATIC));
        characteristicsCache.invalidateAll();
    }

    /** Called when a resolving spell/ability creates an effect */
    void registerTemporary(ContinuousEffect effect, ObjectId source,
                          Timestamp timestamp, Duration duration) {
        effects.add(new RegisteredEffect(effect, source, timestamp, duration));
        characteristicsCache.invalidateAll();
    }

    /** Get effects that apply in a specific layer */
    List<RegisteredEffect> effectsInLayer(Layer layer) {
        return effects.stream()
            .filter(e -> e.effect().appliesInLayer(layer))
            .toList();
    }

    /** Remove effects from a source (when it leaves battlefield) */
    void unregister(ObjectId source) {
        effects.removeIf(e -> e.source().equals(source));
        characteristicsCache.invalidateAll();
    }

    /** Remove expired effects (end of turn, etc.) */
    void cleanupExpired(GameState state) {
        effects.removeIf(e -> e.duration().hasExpired(state));
        characteristicsCache.invalidateAll();
    }
}
```

### When Is Recalculation Triggered?

Characteristics are recalculated **lazily** - only when requested and if the cache is invalid.

```java
class CharacteristicsCalculator {
    private final LayerSystem layerSystem;
    private final CharacteristicsCache cache;

    Characteristics calculate(ObjectId objectId, GameState state) {
        // Check cache first
        var cached = cache.get(objectId);
        if (cached.isPresent()) {
            return cached.get();
        }

        // Calculate through layer system
        var base = state.getBaseCharacteristics(objectId);
        var calculated = layerSystem.apply(objectId, base, state);

        // Cache result
        cache.put(objectId, calculated);
        return calculated;
    }
}

class CharacteristicsCache {
    private final Map<ObjectId, Characteristics> cache = new HashMap<>();
    private boolean valid = true;

    /** Invalidate entire cache (effect added/removed) */
    void invalidateAll() {
        valid = false;
        cache.clear();
    }

    /** Invalidate specific object (object changed zones) */
    void invalidate(ObjectId id) {
        cache.remove(id);
    }
}
```

**Cache invalidation happens when:**
- A continuous effect is added or removed
- A permanent enters or leaves the battlefield
- A permanent changes controllers
- An Aura/Equipment attaches or detaches
- A permanent transforms or turns face-up

### Integration with Other Systems

| System | Integration Point | Description |
|--------|------------------|-------------|
| **Action Processing** | Effect registration | ETB triggers effect registration |
| **Combat System** | P/T queries | Combat damage uses calculated P/T |
| **State-Based Actions** | Characteristic checks | SBAs check calculated toughness, etc. |
| **Ability System** | Ability presence | "Does X have flying?" queries layer 6 |
| **Cost System** | None | Costs are not characteristics |

**Important Distinction**:
- **Layer system**: Modifies characteristics (P/T, color, types, abilities)
- **Cost modifiers**: Tracked separately (not characteristics)
- **Replacement effects**: Tracked separately (modify events, not characteristics)

## Relevant Rules

- **Rule 613**: Interaction of Continuous Effects
- **Rule 611**: Continuous Effects
- **Rule 604.3**: Characteristic-Defining Abilities

## Overview

Characteristics are never stored directly. They're calculated by applying effects in layer order:

```
┌───────────────────────────────────────────────────────────────┐
│                     LAYER CALCULATION                         │
│                                                               │
│  Base Characteristics (printed/copiable values)               │
│           ↓                                                   │
│  Layer 1: Copy Effects                                        │
│           ↓                                                   │
│  Layer 2: Control-Changing Effects                            │
│           ↓                                                   │
│  Layer 3: Text-Changing Effects                               │
│           ↓                                                   │
│  Layer 4: Type-Changing Effects                               │
│           ↓                                                   │
│  Layer 5: Color-Changing Effects                              │
│           ↓                                                   │
│  Layer 6: Ability-Adding/Removing Effects                     │
│           ↓                                                   │
│  Layer 7: Power/Toughness Effects                             │
│     7a: Characteristic-Defining Abilities (CDAs)              │
│     7b: Set P/T to specific value                             │
│     7c: Modify P/T (+N/+N, -N/-N)                             │
│     7d: Switch P/T                                            │
│           ↓                                                   │
│  Final Characteristics                                        │
└───────────────────────────────────────────────────────────────┘
```

## Layers in Detail

### Layer 1: Copy Effects (Rule 613.2)

Copy effects establish what an object is a copy of:

```java
interface Layer1Effect extends ContinuousEffect {
    /** Apply copy effect to determine copiable values */
    CopiableValues apply(GameObject object, GameState state);
}

// Sub-layers within Layer 1
enum Layer1Sublayer {
    FACE_DOWN,           // 1b: Face-down status (2/2 no abilities)
    COPY_EFFECTS,        // 1a: "becomes a copy of" effects
    MUTATE,              // 1c: Mutate merge
    PROTOTYPE            // 1d: Prototype alternate characteristics
}
```

Examples:
- Clone copying another creature
- Metamorphic Alteration making creature a copy
- Face-down creatures (2/2 with no name, types, or abilities)

### Layer 2: Control-Changing Effects (Rule 613.3)

```java
interface Layer2Effect extends ContinuousEffect {
    /** Change controller of an object */
    PlayerId newController(Permanent permanent, GameState state);
}
```

Examples:
- Control Magic
- Act of Treason (until end of turn)
- Bribery (enters under your control)

### Layer 3: Text-Changing Effects (Rule 613.4)

```java
interface Layer3Effect extends ContinuousEffect {
    /** Modify text of an object */
    String modifyText(String originalText, GameObject object, GameState state);
}

// Common text changes
interface TextChange {
    record ColorWordChange(Color from, Color to) implements TextChange {}
    record TypeWordChange(String from, String to) implements TextChange {}
    record BasicLandTypeChange(BasicLandType from, BasicLandType to) implements TextChange {}
}
```

Examples:
- Magical Hack changing "Island" to "Mountain"
- Sleight of Mind changing color words
- Mind Bend changing basic land types

### Layer 4: Type-Changing Effects (Rule 613.5)

```java
interface Layer4Effect extends ContinuousEffect {
    /** Modify types of an object */
    void modifyTypes(TypesBuilder builder, GameObject object, GameState state);
}

interface TypesBuilder {
    void addType(Type type);
    void removeType(Type type);
    void setTypes(Set<Type> types);
    void addSubtype(Subtype subtype);
    void removeSubtype(Subtype subtype);
    void addSupertype(Supertype supertype);
    void removeSupertype(Supertype supertype);
}
```

Examples:
- Blood Moon making nonbasic lands Mountains
- Humility making creatures lose creature type
- Conspiracy setting creature type

**Important**: Type changes can affect what abilities an object has (since some abilities are type-dependent).

### Layer 5: Color-Changing Effects (Rule 613.6)

```java
interface Layer5Effect extends ContinuousEffect {
    /** Modify colors of an object */
    Colors modifyColors(Colors currentColors, GameObject object, GameState state);
}
```

Examples:
- Painter's Servant adding a color
- Darkest Hour making creatures black
- Alter Reality changing color

### Layer 6: Ability-Adding/Removing Effects (Rule 613.7)

```java
interface Layer6Effect extends ContinuousEffect {
    /** Modify abilities of an object */
    void modifyAbilities(AbilitiesBuilder builder, GameObject object, GameState state);
}

interface AbilitiesBuilder {
    void addAbility(Ability ability);
    void removeAbility(Ability ability);
    void removeAllAbilities();
    void removeAbilitiesMatching(Predicate<Ability> condition);
}
```

Examples:
- Equipment granting abilities
- Humility removing all abilities
- Riding the Dilu Horse giving horsemanship

### Layer 7: Power/Toughness Effects (Rule 613.8)

Layer 7 has four sublayers applied in order:

```java
interface Layer7Effect extends ContinuousEffect {
    /** Which sublayer this effect applies in */
    Layer7Sublayer sublayer();
}

enum Layer7Sublayer {
    /** 7a: Characteristic-Defining Abilities */
    CDA,
    /** 7b: Set P/T to specific values */
    SET,
    /** 7c: Modify P/T */
    MODIFY,
    /** 7d: Switch P/T */
    SWITCH
}

// Layer 7a: CDAs
interface Layer7aCDA extends Layer7Effect {
    default Layer7Sublayer sublayer() { return Layer7Sublayer.CDA; }
    PowerToughness calculate(GameObject creature, GameState state);
}

// Layer 7b: Set effects ("has base power and toughness X/Y")
interface Layer7bSet extends Layer7Effect {
    default Layer7Sublayer sublayer() { return Layer7Sublayer.SET; }
    PowerToughness setTo();
}

// Layer 7c: Modify effects ("+N/+N", "-N/-N")
interface Layer7cModify extends Layer7Effect {
    default Layer7Sublayer sublayer() { return Layer7Sublayer.MODIFY; }
    PowerToughnessModifier modifier();
}

// Layer 7d: Switch effects ("switch power and toughness")
interface Layer7dSwitch extends Layer7Effect {
    default Layer7Sublayer sublayer() { return Layer7Sublayer.SWITCH; }
}
```

Examples:
- 7a: Tarmogoyf's \*/\*+1
- 7b: Humility setting P/T to 1/1
- 7c: Giant Growth giving +3/+3
- 7d: About Face switching P/T

## Timestamp Order (Rule 613.7)

Within a layer/sublayer, effects apply in timestamp order:

```java
interface Timestamp extends Comparable<Timestamp> {
    /** When the effect started */
    Instant startTime();

    /** Source of the effect */
    ObjectId source();
}

record TimestampedEffect(
    ContinuousEffect effect,
    Timestamp timestamp
) implements Comparable<TimestampedEffect> {
    @Override
    public int compareTo(TimestampedEffect other) {
        return this.timestamp.compareTo(other.timestamp);
    }
}
```

### Timestamp Rules

- **Static abilities**: Timestamp when permanent entered battlefield
- **Auras/Equipment**: New timestamp when attached
- **Face-down turning up**: Gets new timestamp
- **Transforming**: Gets new timestamp
- **Phasing in**: Keeps original timestamp

## Dependency System (Rule 613.8)

Sometimes effects depend on each other, overriding timestamp order:

```java
interface DependencyChecker {
    /** Check if effect A depends on effect B */
    boolean dependsOn(ContinuousEffect a, ContinuousEffect b, GameState state);
}
```

Effect A depends on B if:
1. They apply in the same layer/sublayer
2. Effect B could modify what A applies to, whether A applies, or what A does
3. Neither effect is characteristic-defining

```java
// Example: Opalescence + Humility dependency
// Opalescence: Enchantments are creatures with P/T = mana value
// Humility: Creatures are 1/1 with no abilities

// If Opalescence entered first (older timestamp):
// - Naively: Opalescence applies, then Humility (1/1, no abilities)
// - But: Humility depends on Opalescence (affects what Humility applies to)
// - So: Opalescence applies AFTER Humility

class HumilityOpalescenceDependency implements DependencyChecker {
    @Override
    public boolean dependsOn(ContinuousEffect a, ContinuousEffect b, GameState state) {
        // Humility depends on Opalescence because Opalescence determines
        // whether enchantments are creatures (which Humility affects)
        if (a instanceof HumilityEffect && b instanceof OpalescenceEffect) {
            return true;
        }
        return false;
    }
}
```

### Dependency Loops

If dependencies form a cycle, fall back to timestamp (Rule 613.8b):

```java
interface DependencyResolver {
    /** Sort effects respecting dependencies, using timestamp for cycles */
    List<ContinuousEffect> sortForApplication(
        List<ContinuousEffect> effects,
        GameState state
    );
}
```

## Characteristic-Defining Abilities (CDAs)

CDAs are special abilities that define characteristics (Rule 604.3):

```java
interface CharacteristicDefiningAbility extends StaticAbility {
    /** Which characteristic this defines */
    CharacteristicType defines();

    /** Calculate the value (works in all zones) */
    Object calculate(GameObject self, GameState state);

    /** CDAs are always "on" */
    default boolean functionsInAllZones() { return true; }
}
```

CDA requirements:
1. Defines only P/T, colors, or subtypes
2. Only affects the card it's on
3. Not conditional on game state (except CDAs)
4. Is a static ability

Examples:
- Tarmogoyf: Power equal to card types in graveyards
- Nightmare: Power/toughness equal to swamps you control
- Dryad Arbor: Is green (color CDA)

## Layer System Implementation

```java
interface LayerSystem {
    /** Calculate final characteristics for an object */
    Characteristics calculate(GameObject object, GameState state);
}

class LayerSystemImpl implements LayerSystem {
    private final DependencyResolver dependencyResolver;

    @Override
    public Characteristics calculate(GameObject object, GameState state) {
        // Start with base characteristics
        var builder = CharacteristicsBuilder.from(object.baseCharacteristics());

        // Apply each layer in order
        for (var layer : Layer.values()) {
            applyLayer(layer, object, builder, state);
        }

        return builder.build();
    }

    private void applyLayer(Layer layer, GameObject object,
                           CharacteristicsBuilder builder, GameState state) {
        // Get all effects that apply in this layer
        var effects = state.continuousEffects()
            .stream()
            .filter(e -> e.appliesInLayer(layer))
            .filter(e -> e.appliesTo(object, state))
            .collect(toList());

        // Sort by dependency then timestamp
        var sorted = dependencyResolver.sortForApplication(effects, state);

        // Apply in order
        for (var effect : sorted) {
            effect.apply(object, builder, state);
        }
    }
}

enum Layer {
    COPY(1),
    CONTROL(2),
    TEXT(3),
    TYPE(4),
    COLOR(5),
    ABILITY(6),
    POWER_TOUGHNESS_CDA(7, 'a'),
    POWER_TOUGHNESS_SET(7, 'b'),
    POWER_TOUGHNESS_MODIFY(7, 'c'),
    POWER_TOUGHNESS_SWITCH(7, 'd');

    private final int number;
    private final char sublayer;

    Layer(int number) { this(number, ' '); }
    Layer(int number, char sublayer) {
        this.number = number;
        this.sublayer = sublayer;
    }
}
```

## Continuous Effect Tracking

```java
interface ContinuousEffectRegistry {
    /** Register a continuous effect */
    void register(ContinuousEffect effect, Timestamp timestamp, Duration duration);

    /** Remove an effect */
    void remove(ContinuousEffect effect);

    /** Get all active effects */
    List<TimestampedEffect> activeEffects();

    /** Clean up expired effects */
    void cleanup(GameState state);
}

enum Duration {
    /** Permanent (static ability) - ends when source leaves */
    STATIC,
    /** Until end of turn */
    END_OF_TURN,
    /** Until end of combat */
    END_OF_COMBAT,
    /** Until specific condition */
    CONDITIONAL,
    /** Indefinite (until removed) */
    INDEFINITE
}
```

## Implementation Notes

### Lazy Calculation

Characteristics should be calculated lazily and cached:

```java
interface CharacteristicsCache {
    /** Get cached characteristics or calculate if dirty */
    Characteristics get(ObjectId id, GameState state);

    /** Mark an object's characteristics as needing recalculation */
    void invalidate(ObjectId id);

    /** Invalidate all (when continuous effects change) */
    void invalidateAll();
}
```

### Effect Dependencies on Characteristics

Some effects depend on characteristics that are being calculated:

```java
// "Enchanted creature gets +X/+X where X is its power"
class SelfPowerBoost implements Layer7cModify {
    @Override
    public PowerToughnessModifier modifier(GameObject creature, GameState state) {
        // Use power BEFORE this effect is applied
        int power = creature.powerBefore(this, state);
        return new PowerToughnessModifier(power, power);
    }
}
```

### Effects That Span Layers

Some effects modify multiple characteristics:

```java
// "Target creature becomes a 3/3 green Frog with no abilities"
class TurnToFrog implements ContinuousEffect {
    @Override
    public Set<Layer> appliesInLayers() {
        return Set.of(Layer.TYPE, Layer.COLOR, Layer.ABILITY,
                      Layer.POWER_TOUGHNESS_SET);
    }

    // Apply different parts in different layers
}
```

## Related Systems

- [Object System](object-system.md) - What objects have characteristics
- [Ability System](ability-system.md) - Static abilities create continuous effects
- [State-Based Actions](state-based-actions.md) - Use calculated characteristics
- [Combat System](combat-system.md) - P/T matters for combat damage
