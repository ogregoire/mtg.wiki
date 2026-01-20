# Stack System

The stack manages spells and abilities waiting to resolve, implementing MTG's LIFO resolution order.

## Orchestration

### Who Is Responsible?

```
┌───────────────────────────────────────────────────────────────┐
│                  STACK SYSTEM COMPONENTS                      │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  StackManager                                           │  │
│  │  • Owns the stack data structure                        │  │
│  │  • Manages push/pop/peek operations                     │  │
│  │  • Coordinates with PrioritySystem for resolution       │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│       ┌───────────────────┼───────────────────┐               │
│       ▼                   ▼                   ▼               │
│  ┌─────────────┐  ┌─────────────────┐  ┌─────────────────┐    │
│  │   Spell     │  │   Ability       │  │    Resolver     │    │
│  │  Casting    │  │   Activation    │  │                 │    │
│  │  Process    │  │   Process       │  │ Executes top    │    │
│  │             │  │                 │  │ of stack when   │    │
│  │ Steps       │  │ Steps           │  │ all pass        │    │
│  │ 601.2a-h    │  │ 602.2a-d        │  │                 │    │
│  └─────────────┘  └─────────────────┘  └─────────────────┘    │
│                                               │               │
│                                               ▼               │
│                                       ┌─────────────────┐     │
│                                       │ GameAction      │     │
│                                       │ Processor       │     │
│                                       │                 │     │
│                                       │ Processes       │     │
│                                       │ resolution      │     │
│                                       │ events          │     │
│                                       └─────────────────┘     │
└───────────────────────────────────────────────────────────────┘
```

| Component | Responsibility | Called By |
|-----------|---------------|-----------|
| `StackManager` | Owns stack, push/pop operations | Casting/Activation processes |
| `SpellCastingProcess` | Executes Rule 601.2 steps | Player casting spell |
| `AbilityActivationProcess` | Executes Rule 602.2 steps | Player activating ability |
| `Resolver` | Resolves top of stack (Rule 608) | Priority system (all pass) |
| `TriggerQueue` | Holds triggers until they go on stack | Game loop (APNAP ordering) |

### How Does a Spell Get On the Stack?

```
┌───────────────────────────────────────────────────────────────┐
│               SPELL CASTING FLOW                              │
│                                                               │
│  Player declares intent to cast spell                         │
│           │                                                   │
│           ▼                                                   │
│  PrioritySystem validates player has priority                 │
│           │                                                   │
│           ▼                                                   │
│  SpellCastingProcess.begin(card, player)                      │
│           │                                                   │
│           ├── 601.2a: Move card to stack, announce spell      │
│           │   └── StackManager.push(spell)                    │
│           │                                                   │
│           ├── 601.2b: Choose modes (if modal)                 │
│           │   └── Player chooses, stored on Spell             │
│           │                                                   │
│           ├── 601.2c: Choose targets                          │
│           │   └── TargetingSystem validates legality          │
│           │                                                   │
│           ├── 601.2d: Divide/distribute (if applicable)       │
│           │                                                   │
│           ├── 601.2e: Check legality                          │
│           │                                                   │
│           ├── 601.2f: Calculate total cost                    │
│           │   └── CostCalculator.calculate(...)               │
│           │                                                   │
│           ├── 601.2g: Activate mana abilities                 │
│           │   └── ManaAbilityWindow opens                     │
│           │                                                   │
│           └── 601.2h: Pay costs                               │
│               └── CostPayment.pay(...)                        │
│                                                               │
│  Spell is now "cast" → SpellCastEvent fired                   │
│           │                                                   │
│           ▼                                                   │
│  Priority returns to active player                            │
└───────────────────────────────────────────────────────────────┘
```

### How Do Triggered Abilities Get On the Stack?

Triggered abilities go through a **queue** before reaching the stack:

```
┌───────────────────────────────────────────────────────────────┐
│            TRIGGER → STACK FLOW                               │
│                                                               │
│  Event occurs (e.g., creature dies)                           │
│           │                                                   │
│           ▼                                                   │
│  GameEventProcessor.process(DiesEvent)                       │
│           │                                                   │
│           ├── Resolution: creature moves to graveyard         │
│           │                                                   │
│           └── TriggerDetector.detect(event)                   │
│                      │                                        │
│                      ▼                                        │
│               TriggerQueue.add(instances)                     │
│                                                               │
│  ─────────────────────────────────────────────────────────    │
│                                                               │
│  Later, when priority would be given:                         │
│           │                                                   │
│           ▼                                                   │
│  GameLoop: SBAs done, time to put triggers on stack           │
│           │                                                   │
│           ▼                                                   │
│  TriggerQueue.flushToStack(stack, state)                      │
│           │                                                   │
│           ├── Group by controller                             │
│           ├── APNAP order (active player first)               │
│           ├── Each player orders their own triggers           │
│           └── Push to stack in that order                     │
│                                                               │
│  Stack now has triggered abilities, priority given            │
└───────────────────────────────────────────────────────────────┘
```

### Integration with Other Systems

| System | Integration Point | Description |
|--------|------------------|-------------|
| **Priority System** | Resolution trigger | Resolver runs when all players pass |
| **Cost System** | Cost calculation | SpellCastingProcess uses CostCalculator at 601.2f |
| **Ability System** | Ability resolution | AbilityOnStack resolves through Resolver |
| **Action Processing** | Resolution events | All effects go through GameEventProcessor |
| **Game Loop** | Trigger flushing | TriggerQueue flushes before priority given |

## Relevant Rules

- **Rule 405**: Stack
- **Rule 601**: Casting Spells
- **Rule 602**: Activating Abilities
- **Rule 603**: Handling Triggered Abilities
- **Rule 608**: Resolving Spells and Abilities
- **Rule 117**: Timing and Priority

## Stack Overview

The stack is a shared zone where spells and abilities wait to resolve:

```
┌───────────────────────────────────────────────────────────────┐
│                           STACK                               │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  TOP (resolves next)                                    │  │
│  │  ┌───────────────────────────────────────────────────┐  │  │
│  │  │ Lightning Bolt targeting opponent                 │  │  │
│  │  └───────────────────────────────────────────────────┘  │  │
│  │  ┌───────────────────────────────────────────────────┐  │  │
│  │  │ Counterspell targeting Lightning Bolt             │  │  │
│  │  └───────────────────────────────────────────────────┘  │  │
│  │  ┌───────────────────────────────────────────────────┐  │  │
│  │  │ Ability: "When ~ enters, draw a card"             │  │  │
│  │  └───────────────────────────────────────────────────┘  │  │
│  │  BOTTOM (added first)                                   │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

## Stack Objects

```java
sealed interface StackObject permits Spell, AbilityOnStack {
    /** Unique identifier */
    ObjectId id();

    /** Controller of this object on the stack */
    PlayerId controller();

    /** Targets chosen when put on stack */
    TargetChoices targets();

    /** Modes chosen when put on stack */
    ModeChoices modes();

    /** Resolve this object */
    void resolve(GameState state);

    /** Check if targets are still legal */
    boolean hasLegalTargets(GameState state);
}
```

## Casting Spells (Rule 601)

Casting a spell is a multi-step process:

```
┌───────────────────────────────────────────────────────────────┐
│                     CASTING A SPELL                           │
│                                                               │
│  601.2a: Announce spell, move to stack                        │
│           ↓                                                   │
│  601.2b: Choose modes (if modal)                              │
│           ↓                                                   │
│  601.2c: Choose targets                                       │
│           ↓                                                   │
│  601.2d: Choose how to divide/distribute effects              │
│           ↓                                                   │
│  601.2e: Check legality (can still be cast?)                  │
│           ↓                                                   │
│  601.2f: Determine total cost                                 │
│          (base + additional + increases - reductions)         │
│           ↓                                                   │
│  601.2g: Activate mana abilities (if needed)                  │
│           ↓                                                   │
│  601.2h: Pay costs                                            │
│           ↓                                                   │
│  SPELL IS NOW "CAST" - Triggers fire                          │
└───────────────────────────────────────────────────────────────┘
```

### Implementation

```java
interface SpellCaster {
    /** Begin the casting process */
    CastingProcess beginCast(Card card, PlayerId player, CastingContext context);
}

interface CastingProcess {
    /** Current step in the casting process */
    CastingStep currentStep();

    /** Choose modes for modal spells */
    void chooseModes(ModeChoices modes);

    /** Choose targets */
    void chooseTargets(TargetChoices targets);

    /** Choose division (for "divided as you choose" effects) */
    void chooseDivision(DivisionChoices division);

    /** Get the calculated total cost */
    TotalCost calculateTotalCost();

    /** Pay the costs */
    void payCosts(CostPayment payment);

    /** Finalize casting (puts spell on stack) */
    Spell finalize();

    /** Abort casting (illegal or player choice) */
    void abort();
}

enum CastingStep {
    ANNOUNCE,
    CHOOSE_MODES,
    CHOOSE_TARGETS,
    CHOOSE_DIVISION,
    DETERMINE_COST,
    ACTIVATE_MANA_ABILITIES,
    PAY_COSTS,
    FINALIZED
}
```

### Alternative Costs (Rule 118.9)

```java
interface AlternativeCost extends Cost {
    /** Description for UI */
    String description();

    /** Check if this alternative can be used */
    boolean canUse(Card card, GameState state);
}

// Examples
record FlashbackCost(ManaCost cost) implements AlternativeCost {}
record MorphCost() implements AlternativeCost {}  // Always {3}
record MiracleCost(ManaCost cost) implements AlternativeCost {}
```

### Additional Costs (Rule 118.8)

```java
interface AdditionalCost extends Cost {
    /** Whether this is mandatory or optional */
    boolean isOptional();

    /** Description */
    String description();
}

// Examples
record KickerCost(ManaCost cost, boolean multikicker) implements AdditionalCost {}
record BuybackCost(ManaCost cost) implements AdditionalCost {}
record EnlistCost() implements AdditionalCost {}  // Tap untapped creature you control
```

## Activating Abilities (Rule 602)

Similar process to casting spells:

```java
interface AbilityActivator {
    /** Begin activation */
    ActivationProcess beginActivate(
        ActivatedAbility ability,
        ObjectId source,
        PlayerId player
    );
}

interface ActivationProcess {
    void chooseModes(ModeChoices modes);
    void chooseTargets(TargetChoices targets);
    void chooseDivision(DivisionChoices division);
    TotalCost calculateTotalCost();
    void payCosts(CostPayment payment);
    AbilityOnStack finalize();
    void abort();
}
```

## Triggered Abilities (Rule 603)

Triggered abilities go on the stack when their trigger condition is met:

```java
interface TriggerHandler {
    /** Check if any abilities trigger from an event */
    List<TriggeredAbilityInstance> checkTriggers(Event event, GameState state);

    /** Put triggered abilities on the stack (APNAP order) */
    void putOnStack(List<TriggeredAbilityInstance> triggers, Stack stack);
}

record TriggeredAbilityInstance(
    TriggeredAbility ability,
    ObjectId source,
    PlayerId controller,
    Event triggeringEvent,
    /** For intervening "if" clause */
    Optional<Predicate<GameState>> interveningIf
) {}
```

### Trigger Timing

Triggers don't go on stack immediately:
1. Event occurs
2. Triggers are identified and queued
3. Before next player gets priority:
   - State-based actions checked
   - Queued triggers put on stack (APNAP order)
   - Active player gets priority

## Resolution (Rule 608)

When all players pass in succession with a non-empty stack:

```
┌───────────────────────────────────────────────────────────────┐
│                        RESOLUTION                             │
│                                                               │
│  608.2a: Check if spell/ability has targets                   │
│           ↓                                                   │
│  608.2b: Check if all targets are still legal                 │
│          ├── All illegal → Counter (fizzle)                   │
│          └── Some legal → Continue with legal ones            │
│           ↓                                                   │
│  608.2c-d: Execute instructions in order                      │
│           ↓                                                   │
│  For spells:                                                  │
│  ├── Permanent spell → Enter battlefield                      │
│  └── Non-permanent → Move to graveyard (or exile, etc.)       │
│           ↓                                                   │
│  For abilities:                                               │
│  └── Ability ceases to exist                                  │
│           ↓                                                   │
│  State-based actions checked, triggers queued                 │
└───────────────────────────────────────────────────────────────┘
```

### Implementation

```java
interface StackResolver {
    /** Resolve the top of the stack */
    ResolutionResult resolveTop(Stack stack, GameState state);
}

sealed interface ResolutionResult {
    record Resolved(StackObject object, List<Effect> effectsApplied) implements ResolutionResult {}
    record Countered(StackObject object, CounterReason reason) implements ResolutionResult {}
    record Fizzled(StackObject object) implements ResolutionResult {}  // All targets illegal
}

enum CounterReason {
    SPELL_OR_ABILITY,    // Countered by another effect
    FIZZLE,              // All targets became illegal
    RULES                // Game rules (e.g., illegal when resolving)
}
```

## Targets

Targets are chosen when spells/abilities are put on stack:

```java
record TargetChoices(List<TargetInstance> targets) {
    /** Check if all targets are still legal */
    boolean allLegal(GameState state) {
        return targets.stream().allMatch(t -> t.isLegal(state));
    }

    /** Get legal targets only */
    List<TargetInstance> legalTargets(GameState state) {
        return targets.stream().filter(t -> t.isLegal(state)).toList();
    }
}

record TargetInstance(
    TargetRequirement requirement,  // What can be targeted
    ObjectOrPlayer target,          // What was chosen
    int targetIndex                 // Which "target" in the text
) {
    boolean isLegal(GameState state) {
        return requirement.isLegal(target, state);
    }
}

sealed interface ObjectOrPlayer {
    record Object(ObjectId id) implements ObjectOrPlayer {}
    record Player(PlayerId id) implements ObjectOrPlayer {}
}
```

### Target Legality (Rule 608.2b)

A target is illegal if:
- It no longer exists
- It's no longer in the correct zone
- It no longer matches the targeting restriction
- It has protection from the source
- It has shroud/hexproof (if opponent controls source)

## Modes

Modal spells have modes chosen during casting:

```java
record ModeChoices(List<Mode> chosenModes) {}

record Mode(
    int index,           // Which mode (1, 2, 3...)
    String text,         // The mode's text
    Effect effect,       // What happens
    List<TargetRequirement> targets  // Targets specific to this mode
) {}

interface ModalSpell {
    /** Available modes */
    List<Mode> modes();

    /** How many modes to choose (e.g., "Choose one", "Choose two") */
    ModeSelection modeSelection();

    /** Whether modes can be chosen multiple times */
    boolean canRepeatModes();
}

record ModeSelection(int min, int max, boolean exactly) {}
```

## Mana Abilities (Rule 605)

Mana abilities don't use the stack:

```java
interface ManaAbility extends ActivatedAbility {
    /** Mana abilities resolve immediately */
    @Override
    default boolean usesStack() { return false; }

    /** Produce mana */
    ManaProduction produce(GameState state);
}

// Mana abilities can be activated during casting (Rule 601.2g)
interface ManaAbilityWindow {
    /** Activate mana abilities to pay costs */
    void activateManaAbilities(CostRequirement remaining);
}
```

## Special Cases

### Split Second (Rule 702.61)

```java
interface SplitSecond {
    /** While a spell with split second is on the stack */
    boolean canCastSpells();  // false
    boolean canActivateAbilities();  // false (except mana abilities)
    boolean canTakeSpecialActions();  // true (some)
}
```

### Copy on Stack (Rule 707.10)

When copying a spell:

```java
interface SpellCopier {
    /** Copy a spell on the stack */
    Spell copy(Spell original, PlayerId newController);

    /** Copy with new targets */
    Spell copyWithTargets(Spell original, PlayerId newController, TargetChoices newTargets);
}
```

### Reflexive Triggers (Rule 603.12)

Some spells have "when you do" clauses that trigger during resolution:

```java
interface ReflexiveTrigger {
    /** The condition ("when you do") */
    TriggerCondition condition();

    /** Effect that triggers */
    Effect effect();

    /** Triggers during resolution, goes on stack after */
    void checkDuringResolution(GameState state);
}
```

## Stack Manipulation

Effects can interact with the stack:

```java
interface StackManipulation {
    /** Counter a spell or ability */
    void counter(ObjectId stackObjectId, Cause cause);

    /** Copy a spell */
    Spell copySpell(ObjectId spellId, PlayerId newController);

    /** Change targets of a spell */
    void changeTargets(ObjectId stackObjectId, TargetChoices newTargets);

    /** Add to a player's mana pool during resolution */
    void addMana(PlayerId player, ManaAmount amount);
}
```

## Implementation Notes

### Casting Cost Lock-in

Costs are determined at step 601.2f and don't change:

```java
record LockedCosts(
    ManaCost manaCost,
    List<AdditionalCost> additionalCosts,
    int totalManaValue  // For X spells, includes X
) {}
```

### Illegal Action Rollback (Rule 732)

If a casting/activation becomes illegal, the game state rewinds:

```java
interface GameStateCheckpoint {
    /** Create a checkpoint before casting begins */
    Checkpoint create(GameState state);

    /** Rollback to checkpoint if casting fails */
    void rollback(Checkpoint checkpoint);
}
```

### X Values

X is determined during casting and locked:

```java
interface XValueDetermination {
    /** Get X value for a spell */
    int determineX(Spell spell, CostCalculation costs);

    /** X in mana cost (paid) */
    int xInManaCost();

    /** X defined by ability ("X is the number of...") */
    Optional<Integer> xDefinedByAbility(GameState state);
}
```

## Related Systems

- [Turn Tracker](turn-tracker.md) - Priority and resolution timing
- [Cost System](cost-system.md) - Cost calculation and payment
- [Event System](event-system.md) - Spell cast and resolve events
- [Ability System](ability-system.md) - Ability types and activation
