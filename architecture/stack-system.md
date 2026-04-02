# Stack System

The stack manages spells and abilities waiting to resolve, implementing MTG's LIFO resolution order.

## Orchestration

### Who Is Responsible?

```
┌───────────────────────────────────────────────────────────────┐
│                  STACK SYSTEM COMPONENTS                      │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  DefaultStack                                           │  │
│  │  • Owns the stack data structure (Deque<StackObject>)   │  │
│  │  • Manages push/pop/peek operations                     │  │
│  │  • Resolves top of stack via resolve()                  │  │
│  │  • Delegates effect execution to EffectExecutor         │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│       ┌───────────────────┼───────────────────┐               │
│       ▼                   ▼                   ▼               │
│  ┌─────────────┐  ┌─────────────────┐  ┌─────────────────┐   │
│  │ CastEvent   │  │ AbilityOnStack  │  │ EffectExecutor  │   │
│  │             │  │                 │  │                 │   │
│  │ Card→Spell  │  │ Ceases to      │  │ Switches on     │   │
│  │ via Zone-   │  │ exist after    │  │ sealed Effect   │   │
│  │ Change-     │  │ resolving      │  │ type, executes  │   │
│  │ Resolver    │  │                 │  │ against state   │   │
│  └─────────────┘  └─────────────────┘  └─────────────────┘   │
│                                               │               │
│                                               ▼               │
│                                    ┌─────────────────────┐    │
│                                    │ GameEventProcessor  │    │
│                                    │                     │    │
│                                    │ DrawEvent,          │    │
│                                    │ DamageEvent,        │    │
│                                    │ DiesEvent, etc.     │    │
│                                    └─────────────────────┘    │
└───────────────────────────────────────────────────────────────┘
```

| Component | Responsibility | Location |
|-----------|---------------|----------|
| `DefaultStack` | Owns stack, push/pop/resolve operations | `zone.internal.DefaultStack` |
| `EffectExecutor` | Executes parsed effects against game state | `resolver.EffectExecutor` |
| `DefaultEffectExecutor` | Switches on sealed `Effect` type | `resolver.internal.DefaultEffectExecutor` |
| `ResolutionContext` | Carries spell, controller, targets, event processor | `resolver.ResolutionContext` |
| `SpellContext` | Casting-time decisions (targets) on a `Spell` | `spell.SpellContext` |
| `ZoneChangeResolver` | Handles CastEvent: card → spell → stack | `resolver.internal.ZoneChangeResolver` |
| `TriggerQueue` | Holds triggers until they go on stack | `trigger.TriggerQueue` |

## Casting Flow

### Current Implementation

Casting a spell follows a simplified path through the action system:

```
┌───────────────────────────────────────────────────────────────┐
│               SPELL CASTING FLOW (Implemented)                │
│                                                               │
│  Player creates PlayerAction.CastSpell(player, card, context) │
│           │                                                   │
│           ▼                                                   │
│  DefaultActionExecutor.executeCastSpell()                     │
│           │                                                   │
│           ├── Pay mana cost via player.pay(manaCost, ctx)     │
│           │                                                   │
│           └── Fire CastEvent(card, HAND, player, context)     │
│                      │                                        │
│                      ▼                                        │
│  ZoneChangeResolver.resolveCast()                             │
│           │                                                   │
│           ├── Record LKI for the card                         │
│           ├── Remove card from source zone                    │
│           ├── Create Spell via Spell.fromCard(card, caster)   │
│           │   └── .context(event.context()).build()            │
│           └── stack.push(spell)                               │
│                                                               │
│  Spell is now on the stack with SpellContext attached          │
└───────────────────────────────────────────────────────────────┘
```

### SpellContext Flow

`SpellContext` carries casting-time decisions through the entire chain:

```
PlayerAction.CastSpell(player, card, context)
        │
        ▼ context passed to
CastEvent(card, zone, caster, context)
        │
        ▼ context passed to
Spell.fromCard(card, caster).context(event.context()).build()
        │
        ▼ context stored on
Spell.context() → available at resolution time
```

Key types:

```java
// Casting-time decisions stored on the Spell
record SpellContext(TargetChoices targets) {
    static SpellContext empty();
}

// Ordered list of target choices
record TargetChoices(List<TargetChoice> choices) {
    static TargetChoices empty();
    Optional<Selectable> findTarget(Subject subject);
}

// Maps an effect's subject to the chosen target
record TargetChoice(Subject subject, Selectable target) {}
```

## Resolution Flow

### Rule 608.2 — Spell Resolution

When all players pass in succession with a non-empty stack, `DefaultStack.resolve()` pops the top object and resolves it.

**Critical rule**: The spell remains on the stack while its effects execute (Rule 608.2n). It only moves to the graveyard as the final step of resolution.

```
┌───────────────────────────────────────────────────────────────┐
│               INSTANT/SORCERY RESOLUTION                      │
│                                                               │
│  DefaultStack.resolve()                                       │
│           │                                                   │
│           ├── Pop top StackObject                              │
│           │                                                   │
│           └── switch on type:                                 │
│               ├── Spell → resolveSpell(spell)                 │
│               └── AbilityOnStack → cease to exist             │
│                                                               │
│  resolveSpell(spell)                                          │
│           │                                                   │
│           └── switch on spell.source():                       │
│               ├── Card, permanent type:                       │
│               │   └── battlefield.enter(card, controller)     │
│               │                                               │
│               └── Card, non-permanent (instant/sorcery):      │
│                   ├── executeSpellEffects(spell)               │
│                   └── PutIntoGraveyardEvent(spell, STACK)     │
│                                                               │
│  executeSpellEffects(spell)                                   │
│           │                                                   │
│           ├── Find SpellAbility from spell.abilities()         │
│           │   └── (first Ability that is a SpellAbility)      │
│           │                                                   │
│           ├── No SpellAbility or empty effects? → return       │
│           │                                                   │
│           ├── Check target legality (Rule 608.2b)             │
│           │   ├── No targets? → proceed                       │
│           │   ├── All targets illegal? → fizzle (return)      │
│           │   └── Some legal? → proceed with all effects      │
│           │                                                   │
│           ├── Build ResolutionContext                          │
│           │   └── (gameState, spell, controller,              │
│           │       spellContext, eventProcessor)                │
│           │                                                   │
│           └── For each effect in SpellAbility.effects():      │
│               └── effectExecutor.execute(effect, context)     │
└───────────────────────────────────────────────────────────────┘
```

### Fizzle Logic (Rule 608.2b)

A spell fizzles when **all** its targets are illegal at resolution time. If at least one target is legal, the spell resolves and all effects execute (even those targeting illegal targets — those individual effects simply fail to do anything).

```java
private boolean hasLegalTarget(TargetChoices targets, Player controller) {
    return targets.choices().stream().anyMatch(choice -> {
        if (choice.subject() instanceof Subject.Select select) {
            return select.selector().matches(choice.target(), controller);
        }
        return true; // Non-Select subjects don't affect fizzle
    });
}
```

Target legality is checked by re-evaluating the original `Selector` against the chosen target. The `Selector.matches(Selectable, Player)` method checks whether the target still satisfies the targeting criteria (correct type, still on battlefield, etc.).

## Effect Execution

### Architecture

Effects are parsed from oracle text into a sealed `Effect` hierarchy (32 permitted types). The `EffectExecutor` translates these parsed effects into game state changes by switching on the sealed type.

```
┌───────────────────────────────────────────────────────────────┐
│                    EFFECT EXECUTION                            │
│                                                               │
│  Oracle Text                                                  │
│  "Deal 3 damage to target creature."                          │
│           │                                                   │
│           ▼ (parsing, at card load time)                      │
│  DealDamageEffect(Amount.Exact(3),                            │
│      Subject.Select(ObjectSelector(creature, target)))        │
│           │                                                   │
│           ▼ (stored on)                                       │
│  SpellAbility(id, oracleText, List<Effect>)                   │
│           │                                                   │
│           ▼ (at resolution)                                   │
│  DefaultEffectExecutor.execute(effect, context)               │
│           │                                                   │
│           ├── Resolve subject → look up target from           │
│           │   SpellContext.targets().findTarget(subject)       │
│           │                                                   │
│           ├── Resolve amount → Amount.Exact(3) → 3            │
│           │                                                   │
│           └── Fire DamageEvent(spell, PlayerTarget(p), 3,     │
│               combat=false, infect=false)                     │
│               via context.eventProcessor().process(...)       │
└───────────────────────────────────────────────────────────────┘
```

### ResolutionContext

The context record carries everything needed during effect execution:

```java
record ResolutionContext(
    GameState gameState,       // Access to zones, players
    Spell spell,               // The resolving spell (damage source per Rule 120.2b)
    Player controller,         // Spell's controller
    SpellContext spellContext,  // Casting-time decisions (targets)
    GameEventProcessor eventProcessor  // For firing events
) {}
```

The `spell` field is critical: per Rule 120.7, the spell on the stack is the source of damage it deals. The `EffectExecutor` passes `context.spell()` as the source for `DamageEvent`.

### DefaultEffectExecutor

Switches on the sealed `Effect` type. Currently implements 6 of 32 effect types:

| Effect | Implementation | Event Fired |
|--------|---------------|-------------|
| `GainLifeEffect` | `player.gainLife(amount)` | (direct mutation) |
| `DrawEffect` | Peek top of library per card drawn | `DrawEvent` per card |
| `DealDamageEffect` | Resolve target, build `DamageTarget` | `DamageEvent` |
| `DestroyEffect` | Resolve target, must be `Permanent` | `DiesEvent(Destroyed)` |
| `DiscardEffect` | Player chooses cards from hand | `DiscardEvent` per card |
| `CompoundEffect` | Recursively executes sub-effects | (delegates) |

Remaining 26 effect types throw `UnsupportedOperationException` until implemented.

### Subject Resolution

Effects reference their targets through the `Subject` sealed type:

```java
sealed interface Subject {
    record Select(Selector selector) implements Subject {}  // "target creature"
    record Pronoun(PronounType type) implements Subject {}  // "it", "them"
    record ThatObject(Optional<TypeMatcher>) implements Subject {} // "that creature"
}
```

At resolution, `Subject.Select` is resolved by looking up the chosen target from `SpellContext.targets().findTarget(subject)`. The `findTarget` method matches by subject equality — the same `Subject.Select` instance used in the `Effect` record is used as the key in `TargetChoices`.

### Helper Methods

```java
// Resolve player reference (currently only YOU/empty supported)
resolvePlayer(Optional<PlayerReference> ref, ResolutionContext ctx) → Player

// Resolve amount (currently only Exact supported)
resolveAmount(Amount amount) → int

// Resolve subject to target via SpellContext lookup
resolveSubject(Subject subject, ResolutionContext ctx) → Selectable
```

## SpellAbility

`SpellAbility` is a record implementing `Ability`. It stores the parsed effects for instant/sorcery cards:

```java
record SpellAbility(
    AbilityId id,
    String oracleText,
    List<Effect> effects
) implements Ability {}
```

SpellAbility is added to a card's `Abilities` collection during parsing. At resolution, `DefaultStack.executeSpellEffects()` finds it by filtering the spell's abilities for `SpellAbility` instances.

## Triggered Abilities on the Stack

Triggered abilities go through a queue before reaching the stack:

```
┌───────────────────────────────────────────────────────────────┐
│            TRIGGER → STACK FLOW                               │
│                                                               │
│  Event occurs (e.g., creature dies)                           │
│           │                                                   │
│           ▼                                                   │
│  GameEventProcessor.process(DiesEvent)                        │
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

## Guice Wiring

| Binding | Module | Provider |
|---------|--------|----------|
| `Stack` → `DefaultStack` | `SharedZonesModule` | `provideStack(eventProcessor, gameState, effectExecutor)` |
| `EffectExecutor` → `DefaultEffectExecutor` | `ResolverModule` | `provideEffectExecutor()` |

## Package Structure

```
be.imgn.mtg.engine.effect/          # Effect type hierarchy (public)
    Effect.java                      # Sealed interface (32 permitted types)
    DealDamageEffect.java            # record(Amount, Subject)
    DrawEffect.java                  # record(Optional<PlayerReference>, Amount)
    DestroyEffect.java               # record(Subject, boolean canBeRegenerated)
    GainLifeEffect.java              # record(Optional<PlayerReference>, Amount)
    DiscardEffect.java               # record(Optional<PlayerReference>, Amount)
    CompoundEffect.java              # record(List<Effect>)
    ...                              # 26 more effect types

be.imgn.mtg.engine.resolver/        # Resolution API (public)
    EffectExecutor.java              # interface: execute(Effect, ResolutionContext)
    ResolutionContext.java           # record(GameState, Spell, Player, SpellContext, GameEventProcessor)

be.imgn.mtg.engine.resolver.internal/  # Resolution implementation
    DefaultEffectExecutor.java       # Switches on sealed Effect type

be.imgn.mtg.engine.spell/           # Spell context (public)
    SpellContext.java                # record(TargetChoices)
    TargetChoices.java               # record(List<TargetChoice>)
    TargetChoice.java                # record(Subject, Selectable)

be.imgn.mtg.engine.zone.internal/   # Stack implementation
    DefaultStack.java                # resolve() → executeSpellEffects() → EffectExecutor
```

## Not Yet Implemented

The following are designed but not yet built:

- **Modes** — modal spells ("Choose one —")
- **X values** — variable costs and effects
- **Alternative/additional costs** — flashback, kicker, buyback
- **Copy effects** — copying spells on the stack
- **Reflexive triggers** — "when you do" clauses during resolution
- **Pronoun/ThatObject resolution** — "it", "them", "that creature" references
- **OPPONENT/EACH_PLAYER** — player reference resolution beyond YOU
- **Variable/Reference amounts** — only `Amount.Exact` is supported
- **26 remaining effect types** — tap, untap, exile, counter, tokens, etc.

## Relevant Rules

- **Rule 405**: Stack
- **Rule 601**: Casting Spells
- **Rule 602**: Activating Abilities
- **Rule 603**: Handling Triggered Abilities
- **Rule 608**: Resolving Spells and Abilities
- **Rule 608.2b**: Target legality check at resolution (fizzle)
- **Rule 608.2n**: Spell goes to graveyard as final step of resolution
- **Rule 117**: Timing and Priority
- **Rule 120.2b**: Spell on stack is source of damage it deals

## Related Systems

- [Turn Tracker](turn-tracker.md) — Priority and resolution timing
- [Cost System](cost-system.md) — Cost calculation and payment
- [Event System](event-system.md) — Spell cast and resolve events
- [Ability System](ability-system.md) — Ability types and activation
- [Trigger System](trigger-system.md) — Trigger conditions and queuing
