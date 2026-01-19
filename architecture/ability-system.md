# Ability System

The ability system handles all MTG abilities according to Rule 113.

## Relevant Rules

- **Rule 113**: Abilities
- **Rule 602**: Activating Activated Abilities
- **Rule 603**: Handling Triggered Abilities
- **Rule 604**: Handling Static Abilities
- **Rule 605**: Mana Abilities
- **Rule 606**: Loyalty Abilities
- **Rule 607**: Linked Abilities

## The Four Ability Types (Rule 113.3)

There are exactly **four categories** of abilities:

```
┌───────────────────────────────────────────────────────────────┐
│                    ABILITY CATEGORIES                         │
│                        (Rule 113.3)                           │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  1. SPELL ABILITIES (113.3a)                                  │
│     • Instructions on instant/sorcery spells                  │
│     • Followed as the spell resolves                          │
│     • Any text that isn't activated, triggered, or static     │
│                                                               │
│  2. ACTIVATED ABILITIES (113.3b)                              │
│     • Written as "[Cost]: [Effect]"                           │
│     • Player activates when they have priority                │
│     • Goes on the stack                                       │
│                                                               │
│  3. TRIGGERED ABILITIES (113.3c)                              │
│     • Written as "When/Whenever/At [condition], [effect]"     │
│     • Triggers automatically when condition is met            │
│     • Goes on the stack                                       │
│                                                               │
│  4. STATIC ABILITIES (113.3d)                                 │
│     • Written as statements that are simply true              │
│     • Creates continuous effects                              │
│     • Does NOT use the stack                                  │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

### Mana Abilities and Loyalty Abilities Are NOT Separate Types

**Mana abilities** (Rule 113.4) are a **classification** that can apply to:
- Some **activated** abilities
- Some **triggered** abilities

**Loyalty abilities** (Rule 113.5) are a **classification** of certain **activated** abilities.

These are views/filters on the four main types, not separate types themselves:

```
┌───────────────────────────────────────────────────────────────┐
│                  ABILITY CLASSIFICATIONS                      │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐     │
│  │              ACTIVATED ABILITIES                     │     │
│  │  ┌────────────────────────────────────────────────┐  │     │
│  │  │ Some are MANA ABILITIES (113.4)                │  │     │
│  │  │ • Could add mana to a pool                     │  │     │
│  │  │ • Not a loyalty ability                        │  │     │
│  │  │ • Doesn't target                               │  │     │
│  │  │ → Don't use the stack, special timing          │  │     │
│  │  └────────────────────────────────────────────────┘  │     │
│  │  ┌────────────────────────────────────────────────┐  │     │
│  │  │ Some are LOYALTY ABILITIES (113.5)             │  │     │
│  │  │ • Cost includes loyalty symbol                 │  │     │
│  │  │ → Once per turn, sorcery timing                │  │     │
│  │  └────────────────────────────────────────────────┘  │     │
│  └──────────────────────────────────────────────────────┘     │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐     │
│  │              TRIGGERED ABILITIES                     │     │
│  │  ┌────────────────────────────────────────────────┐  │     │
│  │  │ Some are MANA ABILITIES (113.4)                │  │     │
│  │  │ • Triggers from mana being added               │  │     │
│  │  │ • Could add mana to a pool                     │  │     │
│  │  │ • Doesn't require a target                     │  │     │
│  │  │ → Don't use the stack, special timing          │  │     │
│  │  └────────────────────────────────────────────────┘  │     │
│  └──────────────────────────────────────────────────────┘     │
└───────────────────────────────────────────────────────────────┘
```

## Orchestration

### Who Is Responsible?

```
┌───────────────────────────────────────────────────────────────┐
│                 ABILITY SYSTEM COMPONENTS                     │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  AbilityManager                                         │  │
│  │  • Central coordinator for all ability operations       │  │
│  │  • Routes to appropriate handler based on ability type  │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│       ┌───────────────────┼───────────────────┐               │
│       ▼                   ▼                   ▼               │
│  ┌─────────────┐  ┌─────────────────┐  ┌─────────────────┐    │
│  │ Activated   │  │   Triggered     │  │    Static       │    │
│  │  Ability    │  │    Ability      │  │   Ability       │    │
│  │  Handler    │  │    Handler      │  │   Scanner       │    │
│  │             │  │                 │  │                 │    │
│  │ Validates   │  │ Matches events  │  │ Discovers       │    │
│  │ & executes  │  │ to triggers     │  │ continuous      │    │
│  │ activations │  │                 │  │ effects         │    │
│  └─────────────┘  └─────────────────┘  └─────────────────┘    │
│                           │                   │               │
│                           ▼                   ▼               │
│                   ┌─────────────┐     ┌─────────────────┐     │
│                   │  Trigger    │     │ Effect          │     │
│                   │  Registry   │     │ Registries      │     │
│                   │             │     │ (Continuous,    │     │
│                   │ All active  │     │  Replacement,   │     │
│                   │ triggers    │     │  CostModifier)  │     │
│                   └─────────────┘     └─────────────────┘     │
└───────────────────────────────────────────────────────────────┘
```

| Component | Responsibility | Used By |
|-----------|---------------|---------|
| `AbilityManager` | Routes ability operations to correct handler | Stack system, Action processor |
| `ActivatedAbilityHandler` | Validates legality, calculates cost, creates stack object | `AbilityManager` |
| `TriggeredAbilityHandler` | Matches events to triggers, creates instances | `GameActionProcessor` |
| `StaticAbilityScanner` | Scans permanents for static abilities, registers effects | Zone changes |
| `TriggerRegistry` | Tracks all active triggered abilities by source | `TriggeredAbilityHandler` |

### How Are Abilities Discovered?

Abilities live on cards and permanents. They're discovered at different times:

```
┌───────────────────────────────────────────────────────────────┐
│               ABILITY DISCOVERY FLOW                          │
│                                                               │
│  Card/Permanent has abilities defined                         │
│           │                                                   │
│           │  ┌─────────────────────────────────────────────┐  │
│           ├─▶│ ACTIVATED ABILITIES                         │  │
│           │  │ • Always available on the object            │  │
│           │  │ • Player asks "can I activate X?"           │  │
│           │  │ • ActivatedAbilityHandler checks legality   │  │
│           │  └─────────────────────────────────────────────┘  │
│           │                                                   │
│           │  ┌─────────────────────────────────────────────┐  │
│           ├─▶│ TRIGGERED ABILITIES                         │  │
│           │  │ • Registered when source enters zone        │  │
│           │  │ • TriggerRegistry.register(source, trigger) │  │
│           │  │ • Unregistered when source leaves zone      │  │
│           │  └─────────────────────────────────────────────┘  │
│           │                                                   │
│           │  ┌─────────────────────────────────────────────┐  │
│           └─▶│ STATIC ABILITIES                            │  │
│              │ • Scanned when permanent enters battlefield │  │
│              │ • Effects registered with appropriate       │  │
│              │   registry (Continuous, Replacement, Cost)  │  │
│              │ • Unregistered when permanent leaves        │  │
│              └─────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

### How Is an Activated Ability Executed?

```java
class ActivatedAbilityHandler {
    private final CostCalculator costCalculator;
    private final Stack stack;
    private final ManaAbilityHandler manaAbilityHandler;

    /** Player attempts to activate an ability */
    ActivationResult activate(ActivatedAbility ability, AbilityContext ctx) {

        // 1. Check if ability can be activated
        var legality = checkLegality(ability, ctx);
        if (!legality.isLegal()) {
            return ActivationResult.illegal(legality.reason());
        }

        // 2. Check timing restrictions
        if (!ability.restriction().canActivate(ctx)) {
            return ActivationResult.illegal("Cannot activate at this time");
        }

        // 3. Check activation limits (once per turn, etc.)
        if (ability.limit().isPresent()) {
            if (!ability.limit().get().canActivateAgain(ctx)) {
                return ActivationResult.illegal("Activation limit reached");
            }
        }

        // 4. Calculate cost (uses CostCalculator, same as spells)
        var cost = costCalculator.calculate(ability.activationCost(), ctx);

        // 5. If mana ability, resolve immediately (doesn't use stack)
        if (ability.isManaAbility()) {
            return manaAbilityHandler.activate(ability, ctx);
        }

        // 6. Create ability on stack
        var abilityOnStack = new AbilityOnStackImpl(ability, ctx);
        stack.push(abilityOnStack);

        // 7. Pay costs
        costPayment.pay(cost, ctx);

        // 8. Record activation (for limits)
        if (ability.limit().isPresent()) {
            ability.limit().get().recordActivation(ctx);
        }

        return ActivationResult.success(abilityOnStack);
    }
}
```

### How Are Triggered Abilities Detected?

The `GameActionProcessor` calls `TriggerDetector` after every event:

```java
class TriggerDetector {
    private final TriggerRegistry registry;

    /** Find all abilities triggered by this event */
    List<TriggeredAbilityInstance> detect(Event event, GameState state) {
        return registry.allTriggers().stream()
            // Does this trigger's condition match the event?
            .filter(trigger -> trigger.condition().matches(event, state))
            // Is the source in a zone where this trigger functions?
            .filter(trigger -> trigger.functionsIn(state.zone(trigger.source())))
            // Check intervening-if clause (if any)
            .filter(trigger -> checkInterveningIf(trigger, state))
            // Create instance with event details
            .map(trigger -> createInstance(trigger, event, state))
            .toList();
    }

    private TriggeredAbilityInstance createInstance(
            TriggeredAbility trigger, Event event, GameState state) {
        return new TriggeredAbilityInstance(
            trigger,
            trigger.source(),
            state.controller(trigger.source()),
            event,  // Store triggering event for "that creature" references
            state.snapshot(trigger.source())  // LKI of source
        );
    }
}

class TriggerRegistry {
    private final Multimap<ObjectId, TriggeredAbility> triggersBySource =
        ArrayListMultimap.create();

    /** Called when an object enters a zone where triggers function */
    void register(ObjectId source, TriggeredAbility trigger) {
        triggersBySource.put(source, trigger);
    }

    /** Called when an object leaves the zone */
    void unregister(ObjectId source) {
        triggersBySource.removeAll(source);
    }

    /** Get all active triggers */
    Collection<TriggeredAbility> allTriggers() {
        return triggersBySource.values();
    }
}
```

### How Are Static Abilities Processed?

Static abilities don't go on the stack. They produce effects that are tracked by registries:

```java
class StaticAbilityScanner {
    private final ContinuousEffectRegistry continuousEffects;
    private final ReplacementEffectRegistry replacementEffects;
    private final CostModifierRegistry costModifiers;
    private final TriggerRegistry triggers;

    /** Called when a permanent enters the battlefield */
    void scanAndRegister(Permanent permanent, Timestamp timestamp) {
        for (var ability : permanent.abilities()) {
            if (ability instanceof StaticAbility staticAbility) {
                registerStaticAbility(staticAbility, permanent.id(), timestamp);
            }
            if (ability instanceof TriggeredAbility trigger) {
                triggers.register(permanent.id(), trigger);
            }
        }
    }

    private void registerStaticAbility(StaticAbility ability,
                                       ObjectId source, Timestamp timestamp) {
        var effect = ability.effect();

        // Continuous effects go to layer system
        if (effect instanceof ContinuousEffect ce) {
            continuousEffects.register(ce, source, timestamp);
        }

        // Replacement effects go to action processor
        if (effect instanceof ReplacementEffect re) {
            replacementEffects.register(re, source);
        }

        // Cost modifiers go to cost system
        if (effect instanceof CostModifier cm) {
            costModifiers.register(cm, source);
        }
    }

    /** Called when a permanent leaves the battlefield */
    void unregisterAll(ObjectId source) {
        continuousEffects.unregister(source);
        replacementEffects.unregister(source);
        costModifiers.unregister(source);
        triggers.unregister(source);
    }
}
```

### Integration with Other Systems

| System | Integration Point | Description |
|--------|------------------|-------------|
| **Stack System** | Activated/triggered abilities | Abilities go on stack (except mana abilities) |
| **Action Processing** | Trigger detection | Processor calls TriggerDetector after events |
| **Layer System** | Static ability effects | Continuous effects registered in layers |
| **Cost System** | Activation costs | Uses same CostCalculator as spells |
| **Zone System** | Zone-based registration | Abilities registered/unregistered on zone change |

## Ability Type Hierarchy

The type hierarchy reflects the four categories from Rule 113.3. Mana and loyalty are
**not types** - they are runtime classifications checked via predicates.

```
┌───────────────────────────────────────────────────────────────┐
│                          Ability                              │
│                     (sealed interface)                        │
├───────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐  │
│  │               SpellAbility (113.3a)                     │  │
│  │  • Instructions followed as instant/sorcery resolves    │  │
│  │  • Any text not activated, triggered, or static         │  │
│  │  • Does NOT go on stack separately (part of spell)      │  │
│  └─────────────────────────────────────────────────────────┘  │
├───────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐  │
│  │               ActivatedAbility (113.3b)                 │  │
│  │  • Has a cost and effect                                │  │
│  │  • Written as "[Cost]: [Effect]"                        │  │
│  │  • Goes on the stack (unless mana ability)              │  │
│  └─────────────────────────────────────────────────────────┘  │
├───────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐  │
│  │               TriggeredAbility (113.3c)                 │  │
│  │  • Has a trigger condition and effect                   │  │
│  │  • Written as "When/Whenever/At [condition], [effect]"  │  │
│  │  • Goes on the stack (unless mana ability)              │  │
│  └─────────────────────────────────────────────────────────┘  │
├───────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                StaticAbility (113.3d)                   │  │
│  │  • Written as statements that are simply true           │  │
│  │  • Creates continuous effects                           │  │
│  │  • Does NOT use the stack                               │  │
│  ├─────────────────────────────────────────────────────────┤  │
│  │  CharacteristicDefiningAbility is a static ability      │  │
│  │  that works in all zones (Rule 604.3, 113.6a)           │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘

CLASSIFICATIONS (checked via default methods on the ability):

  activatedAbility.isManaAbility()   → boolean  (Rule 605)
  activatedAbility.isLoyaltyAbility() → boolean  (Rule 606)
  triggeredAbility.isManaAbility()   → boolean  (Rule 605)
```

```java
sealed interface Ability permits
    SpellAbility,
    ActivatedAbility,
    TriggeredAbility,
    StaticAbility {}

/** Context for ability operations - groups common parameters */
record AbilityContext(
    ObjectId source,
    PlayerId controller,
    GameState state
) {
    /** Snapshot of source for LKI */
    public ObjectSnapshot sourceSnapshot() {
        return state.snapshot(source);
    }
}

interface ActivatedAbility extends Ability {
    Cost activationCost();
    Effect effect();

    /** Rule 605.1a: Mana ability if adds mana, not loyalty, no targets */
    default boolean isManaAbility() {
        return effect().couldAddMana()
            && !isLoyaltyAbility()
            && !hasTargets();
    }

    /** Rule 606.1: Loyalty ability if cost includes loyalty symbol */
    default boolean isLoyaltyAbility() {
        return activationCost().hasLoyaltyCost();
    }

    default boolean hasTargets() {
        return effect().hasTargets();
    }
}

interface TriggeredAbility extends Ability {
    TriggerCondition triggerCondition();
    Effect effect();

    /** Rule 605.1b: Mana ability if adds mana, triggers from mana, no targets */
    default boolean isManaAbility() {
        return effect().couldAddMana()
            && triggerCondition().triggersFromManaEvent()
            && !hasTargets();
    }

    default boolean hasTargets() {
        return effect().hasTargets();
    }
}
```

## Activated Abilities (Rule 602)

```java
interface ActivatedAbility extends Ability {
    /** The cost to activate */
    Cost activationCost();

    /** The effect when it resolves */
    Effect effect();

    /** Restrictions on when it can be activated */
    ActivationRestriction restriction();

    /** Whether this can be activated at instant speed */
    default boolean isInstantSpeed() {
        return true;  // Most activated abilities are instant speed
    }
}

interface ActivationRestriction {
    /** Check if ability can be activated */
    boolean canActivate(AbilityContext ctx);

    /** Timing restriction */
    ActivationTiming timing();
}

enum ActivationTiming {
    /** Can activate any time you have priority */
    INSTANT,
    /** Only when you could cast a sorcery */
    SORCERY,
    /** Only during combat */
    COMBAT,
    /** Only during your turn */
    YOUR_TURN
}
```

### Activation Limit

Some abilities have activation limits:

```java
interface ActivationLimit {
    /** Check if ability can be activated again */
    boolean canActivateAgain(AbilityContext ctx);

    /** Record an activation */
    void recordActivation(AbilityContext ctx);
}

class OncePerTurn implements ActivationLimit {
    private final AbilityId abilityId;

    @Override
    public boolean canActivateAgain(AbilityContext ctx) {
        return !ctx.state().hasActivatedThisTurn(ctx.source(), abilityId);
    }

    @Override
    public void recordActivation(AbilityContext ctx) {
        ctx.state().recordActivation(ctx.source(), abilityId);
    }
}

class TwicePerTurn implements ActivationLimit {
    private final AbilityId abilityId;

    @Override
    public boolean canActivateAgain(AbilityContext ctx) {
        return ctx.state().activationCountThisTurn(ctx.source(), abilityId) < 2;
    }

    @Override
    public void recordActivation(AbilityContext ctx) {
        ctx.state().recordActivation(ctx.source(), abilityId);
    }
}
```

## Mana Abilities (Rule 605)

Mana abilities are **not a separate type** - they are activated or triggered abilities
that meet specific criteria. They don't use the stack and can be activated during
mana payment. The check is done via `ability.isManaAbility()` default method.

```java
/**
 * Handles mana ability execution.
 * Mana abilities resolve immediately without using the stack.
 */
class ManaAbilityHandler {

    /** Execute a mana ability (doesn't use stack) */
    ActivationResult activate(Ability ability, AbilityContext ctx) {
        // Verify it's actually a mana ability
        boolean isMana = switch (ability) {
            case ActivatedAbility a -> a.isManaAbility();
            case TriggeredAbility t -> t.isManaAbility();
            default -> false;
        };
        if (!isMana) {
            throw new IllegalArgumentException("Not a mana ability");
        }

        // Pay cost (for activated mana abilities)
        if (ability instanceof ActivatedAbility activated) {
            costPayment.pay(activated.activationCost(), ctx);
        }

        // Resolve immediately (no stack)
        var effect = getEffect(ability);
        effect.execute(new ResolutionContext(ctx));

        return ActivationResult.success();
    }
}

/** Mana production effects */
record AddManaEffect(
    ManaProduction production,
    PlayerSelection toPool
) implements Effect {}

record ManaProduction(
    List<ManaOption> options  // For choices like "add {R} or {G}"
) {}

record ManaOption(
    ManaAmount amount,
    Optional<ManaRestriction> restriction  // "spend only to cast..."
) {}

/** Example: Llanowar Elves - "{T}: Add {G}" */
// This is an ActivatedAbility where isManaAbility() returns true
var llanowarAbility = new ActivatedAbility(
    new TapCost(),
    new AddManaEffect(ManaProduction.of(Mana.GREEN), PlayerSelection.YOU)
);
assert classifier.isManaAbility(llanowarAbility);

/** Example: Wild Growth trigger - "Whenever enchanted land is tapped for mana, add {G}" */
// This is a TriggeredAbility where isManaAbility() returns true
var wildGrowthTrigger = new TriggeredAbility(
    new TappedForManaTrigger(enchantedLand),
    new AddManaEffect(ManaProduction.of(Mana.GREEN), PlayerSelection.LANDS_CONTROLLER)
);
assert classifier.isManaAbility(wildGrowthTrigger);
```

## Triggered Abilities (Rule 603)

```java
interface TriggeredAbility extends Ability {
    /** When this triggers */
    TriggerCondition triggerCondition();

    /** Optional "intervening if" clause */
    Optional<Predicate<GameState>> interveningIf();

    /** The effect */
    Effect effect();

    /** Zone(s) where this ability functions */
    Set<Zone> functionalZones();
}

interface TriggerCondition {
    /** Check if event triggers this ability */
    boolean triggers(Event event, GameState state);

    /** Trigger word used */
    TriggerWord word();
}

enum TriggerWord {
    WHEN,       // Single event
    WHENEVER,   // Recurring event
    AT          // Beginning/end of something
}
```

### Trigger Patterns

```java
// "When ~ enters the battlefield"
class EntersBattlefieldTrigger implements TriggerCondition {
    @Override
    public boolean triggers(Event event, GameState state) {
        return event instanceof EntersBattlefieldEvent etb
            && etb.objectId().equals(sourceId);
    }
}

// "Whenever a creature dies"
class CreatureDiesTrigger implements TriggerCondition {
    @Override
    public boolean triggers(Event event, GameState state) {
        if (!(event instanceof DiesEvent dies)) return false;
        var lki = state.lastKnownInfo(dies.objectId());
        return lki.characteristics().isCreature();
    }
}

// "At the beginning of your upkeep"
class BeginningOfUpkeepTrigger implements TriggerCondition {
    private final WhoseUpkeep whose;

    @Override
    public boolean triggers(Event event, GameState state) {
        if (!(event instanceof StepStartedEvent step)) return false;
        if (step.step() != Step.UPKEEP) return false;
        return whose.matches(state.activePlayer(), controller(state));
    }
}
```

### Delayed Triggered Abilities (Rule 603.7)

Created by resolving spells/abilities:

```java
interface DelayedTriggeredAbility extends TriggeredAbility {
    /** When this delayed trigger was created */
    Timestamp createdAt();

    /** How long this trigger lasts */
    DelayedDuration duration();

    /** Whether it triggers only once */
    boolean triggersOnlyOnce();
}

enum DelayedDuration {
    THIS_TURN,
    UNTIL_END_OF_TURN,
    UNTIL_YOUR_NEXT_TURN,
    NEXT_OCCURRENCE,  // Triggers once then gone
    INDEFINITE
}
```

### Reflexive Triggered Abilities (Rule 603.12)

Trigger during resolution of another ability:

```java
// "When you do, ..."
interface ReflexiveTriggeredAbility {
    /** The condition that triggers this */
    Predicate<ResolutionContext> condition();

    /** The effect */
    Effect effect();
}

// Example: "You may sacrifice a creature. When you do, draw two cards."
class SacrificeDrawReflexive implements ReflexiveTriggeredAbility {
    @Override
    public Predicate<ResolutionContext> condition() {
        return ctx -> ctx.wasCreatureSacrificed();
    }

    @Override
    public Effect effect() {
        return new DrawCardsEffect(2);
    }
}
```

## Static Abilities (Rule 604)

```java
interface StaticAbility extends Ability {
    /** The continuous effect this generates */
    ContinuousEffect effect();

    /** Zone(s) where this ability functions */
    Set<Zone> functionalZones();

    /** Condition for the effect to apply */
    Optional<Predicate<GameState>> condition();
}

// Example: "Flying"
class Flying implements StaticAbility {
    @Override
    public ContinuousEffect effect() {
        return new EvasionEffect(this);
    }

    @Override
    public Set<Zone> functionalZones() {
        return Set.of(Zone.BATTLEFIELD);
    }
}

// Example: "Other creatures you control get +1/+1"
class AnthemEffect implements StaticAbility {
    @Override
    public ContinuousEffect effect() {
        return new ModifyPTEffect(
            creature -> creature.controller().equals(controller())
                     && !creature.id().equals(sourceId),
            +1, +1
        );
    }
}
```

## Loyalty Abilities (Rule 606)

Loyalty abilities are **not a separate type** - they are activated abilities whose
cost includes a loyalty symbol. They have special timing restrictions.
The check is done via `ability.isLoyaltyAbility()` default method.

```java
/**
 * Handles loyalty ability restrictions.
 * Rule 606.3 - Can only activate at sorcery speed, once per turn per planeswalker
 */
class LoyaltyAbilityHandler {

    boolean canActivate(ActivatedAbility ability, AbilityContext ctx) {
        if (!ability.isLoyaltyAbility()) {
            return true;  // Not a loyalty ability, normal rules apply
        }

        // Rule 606.3: Sorcery timing
        if (!ctx.state().canCastSorcery(ctx.controller())) {
            return false;
        }

        // Rule 606.3: Only one loyalty ability per planeswalker per turn
        if (ctx.state().hasActivatedLoyaltyAbilityThisTurn(ctx.source())) {
            return false;
        }

        return true;
    }
}

/** Loyalty cost is part of ActivationCost, not a separate type */
sealed interface CostComponent {
    record ManaCost(ManaAmount amount) implements CostComponent {}
    record TapCost() implements CostComponent {}
    record SacrificeCost(ObjectFilter what) implements CostComponent {}
    record LoyaltyCost(int amount) implements CostComponent {}  // +N or -N
    // ... etc
}
```

## Zone Functionality (Rule 113.6)

Abilities usually only function in specific zones. Rule 113.6 defines the exceptions:

```java
/**
 * Determines which zones an ability functions in.
 * Most abilities only work on the battlefield, but many exceptions exist.
 */
interface ZoneFunctionality {
    /** Get zones where this ability functions */
    Set<Zone> functionalZones(Ability ability, GameObject source);
}

class ZoneFunctionalityImpl implements ZoneFunctionality {
    @Override
    public Set<Zone> functionalZones(Ability ability, GameObject source) {
        // Default: Battlefield for permanents, Stack for spells
        var defaultZones = source.isSpell()
            ? Set.of(Zone.STACK)
            : Set.of(Zone.BATTLEFIELD);

        // 113.6a: CDAs function everywhere
        if (ability instanceof CharacteristicDefiningAbility) {
            return Set.of(Zone.values());  // All zones, even outside game
        }

        // 113.6b: Ability states which zones it functions in
        if (ability.explicitZones().isPresent()) {
            return ability.explicitZones().get();
        }

        // 113.6d: Alternative/additional cost abilities function on stack
        if (isAlternativeCostAbility(ability)) {
            return Set.of(Zone.STACK);
        }

        // 113.6e: Play/cast restriction abilities function in playable zones + stack
        if (isPlayRestrictionAbility(ability)) {
            return playableZones(source).plus(Zone.STACK);
        }

        // 113.6f: Zone restriction abilities function everywhere
        if (isZoneRestrictionAbility(ability)) {
            return Set.of(Zone.values());
        }

        // 113.6h: ETB modification abilities function as entering
        if (isEntersBattlefieldModifier(ability)) {
            return Set.of(Zone.ENTERING_BATTLEFIELD);  // Special pseudo-zone
        }

        // 113.6j: Activated ability with unpayable-on-battlefield cost
        if (ability instanceof ActivatedAbility activated) {
            if (!canPayCostOnBattlefield(activated.activationCost())) {
                return zonesWhereCostCanBePaid(activated.activationCost());
            }
        }

        // 113.6k: Trigger that can't trigger from battlefield
        if (ability instanceof TriggeredAbility triggered) {
            if (!canTriggerFromBattlefield(triggered.triggerCondition())) {
                return zonesWhereCanTrigger(triggered.triggerCondition());
            }
        }

        // 113.6m: Ability that moves itself out of a zone
        if (movesSelfOutOfZone(ability)) {
            return Set.of(zoneItMovesFrom(ability));
        }

        return defaultZones;
    }
}
```

### Examples of Zone-Specific Abilities

```java
// 113.6a: Tarmogoyf's P/T works everywhere (CDA)
// "*/*" where * is number of card types in all graveyards

// 113.6b: "Cycling {2}" - explicitly functions in hand
// "{2}, Discard this card: Draw a card."

// 113.6d: "You may pay {0} rather than pay this spell's mana cost"
// Functions on stack during casting

// 113.6h: "~ enters the battlefield tapped"
// Functions as it's entering

// 113.6j: Reassembling Skeleton - "{1}{B}: Return this card from your graveyard..."
// Cost can't be paid on battlefield, functions in graveyard

// 113.6k: "When you cycle this card, ..."
// Can't trigger from battlefield, functions in hand

// 113.6m: Flashback - "You may cast this card from your graveyard..."
// Functions in graveyard
```

## Linked Abilities (Rule 607)

Some abilities are linked and refer to each other:

```java
interface LinkedAbilities {
    /** Check if two abilities are linked */
    boolean areLinked(Ability a, Ability b);

    /** Get objects referenced by a linked ability */
    Set<ObjectId> linkedObjects(Ability ability, GameState state);
}

// Example: "Imprint - When ~ enters, exile a card. ~ has abilities of exiled card."
class ImprintLink implements LinkedAbilities {
    private final TriggeredAbility exileAbility;
    private final StaticAbility grantAbility;

    @Override
    public boolean areLinked(Ability a, Ability b) {
        return (a == exileAbility && b == grantAbility)
            || (a == grantAbility && b == exileAbility);
    }

    @Override
    public Set<ObjectId> linkedObjects(Ability ability, GameState state) {
        // Return cards exiled by the linked ETB ability
        return state.exile().exiledBy(sourceId);
    }
}
```

## Ability Parsing

Abilities should be parsed context-free, then applied with context:

```java
interface AbilityParser {
    /** Parse ability text into an Ability object */
    Ability parse(String text);
}

interface AbilityContext {
    /** Source object of the ability */
    ObjectId source();

    /** Controller of the ability */
    PlayerId controller();

    /** Current game state */
    GameState state();

    /** "This" or "~" in ability text */
    default ObjectId thisObject() { return source(); }
}

// Abilities reference "this" or the source
interface SelfReferencing {
    /** Replace "~" with actual reference when applied */
    Ability bind(ObjectId source);
}
```

## Keyword Abilities

Many abilities are keywords with defined rules:

```java
interface KeywordAbility extends Ability {
    /** The keyword name */
    String keyword();

    /** Reminder text */
    String reminderText();

    /** Rules reference */
    int rulesNumber();
}

// Keywords with values
interface KeywordWithValue<T> extends KeywordAbility {
    T value();
}

// Examples
record FlyingAbility() implements KeywordAbility {
    @Override public String keyword() { return "Flying"; }
    @Override public int rulesNumber() { return 702_9; }
}

record TrampleAbility() implements KeywordAbility {
    @Override public String keyword() { return "Trample"; }
    @Override public int rulesNumber() { return 702_19; }
}

record ProtectionAbility(Quality from) implements KeywordWithValue<Quality> {
    @Override public String keyword() { return "Protection"; }
    @Override public Quality value() { return from; }
}

record AnnihilatorAbility(int n) implements KeywordWithValue<Integer> {
    @Override public String keyword() { return "Annihilator"; }
    @Override public Integer value() { return n; }
}
```

## Effects

Effects are what abilities do when they resolve or are active:

```java
sealed interface Effect {
    /** Apply this effect */
    void apply(EffectContext context);
}

// One-shot effects (happen once)
sealed interface OneShotEffect extends Effect {}
record DamageEffect(TargetRef target, int amount) implements OneShotEffect {}
record DrawEffect(int cards) implements OneShotEffect {}
record DestroyEffect(TargetRef target) implements OneShotEffect {}
record CreateTokenEffect(TokenBlueprint token, int count) implements OneShotEffect {}

// Continuous effects (ongoing)
sealed interface ContinuousEffect extends Effect {
    Duration duration();
    Set<Layer> layers();
}
record ModifyPTEffect(Predicate<Permanent> filter, int power, int toughness)
    implements ContinuousEffect {}
record GainAbilityEffect(Predicate<Permanent> filter, Ability ability)
    implements ContinuousEffect {}
```

## Ability Granting

Objects can grant abilities to other objects:

```java
interface AbilityGranter {
    /** Grant an ability to target object */
    void grant(Ability ability, ObjectId target, Duration duration);

    /** Remove a granted ability */
    void removeGrant(Ability ability, ObjectId target);
}

// Tracked as continuous effects in Layer 6
class GrantedAbilityEffect implements ContinuousEffect {
    private final Ability ability;
    private final ObjectId grantedTo;
    private final Duration duration;
    private final Timestamp timestamp;
}
```

## Implementation Notes

### Ability Identity

Abilities on the stack are separate from their source:

```java
// When source leaves battlefield, ability still resolves
// using last known information
class AbilityOnStackImpl implements AbilityOnStack {
    private final ObjectId sourceId;
    private final ObjectSnapshot sourceSnapshot;  // LKI
    private final Ability ability;
}
```

### Self-Replacement

Abilities that modify how their own effect happens (Rule 614.15):

```java
// "If ~ would deal damage, it deals double that damage instead"
interface SelfReplacementAbility extends StaticAbility {
    ReplacementEffect selfReplacement();
}
```

### Abilities from Other Sources

Text-changing effects and copy effects can change abilities:

```java
// When ability text references "~", it means the current source
// not the original object with the ability
interface AbilitySourceResolution {
    ObjectId resolveSource(Ability ability, GameState state);
}
```

## Related Systems

- [Stack System](stack-system.md) - Activated/triggered abilities on stack
- [Event System](event-system.md) - Triggers from events
- [Layer System](layer-system.md) - Static abilities and continuous effects
- [Cost System](cost-system.md) - Activation costs
