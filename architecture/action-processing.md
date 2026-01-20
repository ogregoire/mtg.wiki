# Action Processing

The action processing system is the **orchestrator** that handles game actions, applying replacement effects, resolving state changes, and detecting triggers. This is distinct from the EventBus, which is a simple pub/sub notification mechanism.

## Architecture Overview

```
┌───────────────────────────────────────────────────────────────┐
│                                                               │
│  Game Action (e.g., PlayLandAction)                           │
│           │                                                   │
│           ▼                                                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                 GameEventProcessor                      │  │
│  │                  (the orchestrator)                     │  │
│  │                                                         │  │
│  │  1. Create proposed event                               │  │
│  │  2. Apply replacement effects (loop until stable)       │  │
│  │  3. Resolve event (mutate game state)                   │  │
│  │  4. Detect triggered abilities                          │  │
│  │  5. Publish final event to EventBus                     │  │
│  │                                                         │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│                           ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                      EventBus                           │  │
│  │                   (simple pub/sub)                      │  │
│  │                                                         │  │
│  │  • Receives final, resolved events                      │  │
│  │  • Notifies all subscribers                             │  │
│  │  • No game logic, just message routing                  │  │
│  │                                                         │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│             ┌─────────────┼─────────────┐                     │
│             ▼             ▼             ▼                     │
│       ┌──────────┐  ┌──────────┐  ┌──────────┐                │
│       │ Trigger  │  │    UI    │  │ History  │                │
│       │ Registry │  │ Observer │  │ Logging  │                │
│       └──────────┘  └──────────┘  └──────────┘                │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

## Implementation

### Package Structure

```
be.imgn.mtg.engine/
├── event/
│   ├── GameEventProcessor.java           # Main interface
│   ├── ReplacementResult.java            # Sealed result types
│   └── internal/
│       ├── DefaultGameEventProcessor.java
│       └── EventModule.java              # Guice bindings (includes processor)
├── replacement/
│   ├── ReplacementEffect.java
│   ├── ReplacementEffectRegistry.java
│   └── internal/
│       ├── DefaultReplacementEffectRegistry.java
│       └── ReplacementModule.java
├── trigger/
│   ├── TriggerCondition.java
│   ├── TriggeredAbility.java
│   ├── TriggeredAbilityInstance.java
│   ├── TriggerDetector.java
│   ├── TriggerQueue.java
│   └── internal/
│       ├── DefaultTriggerDetector.java
│       ├── DefaultTriggerQueue.java
│       └── TriggerModule.java
└── resolver/
    ├── EventResolver.java
    └── internal/
        ├── ZoneChangeResolver.java
        ├── DamageResolver.java
        ├── LifeChangeResolver.java
        ├── CounterResolver.java
        ├── TapResolver.java
        └── ResolverModule.java
```

### GameEventProcessor

The central orchestrator for all game state changes:

```java
public interface GameEventProcessor {
    void process(GameEvent event);
    void processBatch(List<GameEvent> events);
}
```

Implementation flow:
1. **Replacement**: Loop `findApplicable()` → order by Rule 616 → apply chosen → repeat until stable
2. **Resolution**: Dispatch to typed `EventResolver`
3. **Trigger detection**: Call `TriggerDetector.detect()` → add to `TriggerQueue`
4. **Notification**: Post to `EventBus` (uses batching for `processBatch`)

```java
class DefaultGameEventProcessor implements GameEventProcessor {
    private final ReplacementEffectRegistry replacements;
    private final TriggerDetector triggerDetector;
    private final TriggerQueue triggerQueue;
    private final Map<Class<? extends GameEvent>, EventResolver<?>> resolvers;
    private final EventBus eventBus;
    private final GameState gameState;

    @Override
    public void process(GameEvent event) {
        // Phase 1: Apply replacements until stable
        var finalEvents = applyReplacements(event);

        // Phase 2-4: For each final event
        for (var finalEvent : finalEvents) {
            // Resolution
            resolve(finalEvent);

            // Trigger detection
            var triggers = triggerDetector.detect(finalEvent, gameState);
            triggerQueue.addAll(triggers);

            // Notification
            eventBus.post(finalEvent);
        }
    }

    @Override
    public void processBatch(List<GameEvent> events) {
        try (var batch = eventBus.batch()) {
            for (var event : events) {
                process(event);
            }
        }
    }
}
```

## Replacement System

### ReplacementEffect

```java
public interface ReplacementEffect {
    boolean appliesTo(GameEvent event, GameState state);
    ReplacementResult replace(GameEvent event, GameState state);

    // Rule 616 ordering
    default boolean isSelfReplacement() { return false; }
    default boolean isControlChanging() { return false; }
    default boolean isCopyEffect() { return false; }
}
```

### ReplacementResult

```java
public sealed interface ReplacementResult {
    record Modified(GameEvent event) implements ReplacementResult {}
    record Prevented() implements ReplacementResult {}
    record Multiple(List<GameEvent> events) implements ReplacementResult {}
}
```

### ReplacementEffectRegistry

Manages all active replacement effects. GameState is injected via constructor, not passed to `findApplicable()`:

```java
public interface ReplacementEffectRegistry {
    void register(ReplacementEffect effect, ObjectId source, Player controller);
    void unregister(ObjectId source);
    List<ApplicableReplacement> findApplicable(GameEvent event);

    record ApplicableReplacement(
        ReplacementEffect effect,
        ObjectId source,
        Player controller
    ) {}
}
```

### Rule 616 Ordering

When multiple replacement effects apply, they are ordered:

1. **Self-replacement effects first** (Rule 614.15)
2. **Control-changing effects** (for ETB)
3. **Copy effects** (for ETB)
4. **Remaining**: affected player chooses

```java
private Comparator<ApplicableReplacement> rule616Comparator() {
    return Comparator.comparingInt(ar -> {
        var effect = ar.effect();
        if (effect.isSelfReplacement()) return 0;
        if (effect.isControlChanging()) return 1;
        if (effect.isCopyEffect()) return 2;
        return 3;
    });
}
```

## Trigger System

### TriggerDetector

Finds triggered abilities that match an event:

```java
public interface TriggerDetector {
    void register(TriggeredAbility ability, ObjectId source, Player controller);
    void unregister(ObjectId source);
    List<TriggeredAbilityInstance> detect(GameEvent event, GameState state);
}
```

### TriggeredAbility

```java
public interface TriggeredAbility {
    TriggerCondition condition();
    Optional<Predicate<GameState>> interveningIf();
    Set<ZoneType> triggersFrom();
}

@FunctionalInterface
public interface TriggerCondition {
    boolean matches(GameEvent event, GameState state);
}

public record TriggeredAbilityInstance(
    TriggeredAbility ability,
    ObjectId source,
    Player controller,
    GameEvent triggeringEvent
) {}
```

### TriggerQueue

Holds triggers until they go on stack:

```java
public interface TriggerQueue {
    void add(TriggeredAbilityInstance instance);
    void addAll(List<TriggeredAbilityInstance> instances);
    boolean hasPending();
    void flushToStack(Stack stack, GameState state, Player activePlayer);
    void clear();
}
```

## Event Resolvers

Type-specific resolution logic:

```java
public interface EventResolver<E extends GameEvent> {
    Class<E> eventType();
    void resolve(E event, GameState state);
}
```

The `ZoneChangeResolver` handles all zone change events:
- Records Last Known Information before zone changes
- Removes from source zone
- Adds to destination zone

```java
class ZoneChangeResolver implements EventResolver<ZoneChangeEvent> {
    private final LastKnownInformation lki;

    @Override
    public void resolve(ZoneChangeEvent event, GameState state) {
        // Record LKI before zone change
        lki.record(ObjectSnapshot.of(event, state));

        // Dispatch to specific handler
        switch (event) {
            case DrawEvent e -> resolveDrawEvent(e, state);
            case DiscardEvent e -> resolveDiscardEvent(e, state);
            case DiesEvent e -> resolveDiesEvent(e, state);
            case EntersBattlefieldEvent e -> resolveEtbEvent(e, state);
            // ... etc
        }
    }
}
```

## Guice Integration

All modules are installed in `GameConfigurationModule` (per-game scope):

```java
@Override
protected void configure() {
    install(new SharedZonesModule());
    install(new GameStateModule());
    install(new EventModule());
    install(new EventModule());
    install(new ReplacementModule());
    install(new TriggerModule());
    install(new ResolverModule());
}
```

### Module Bindings

**EventModule**:
```java
@Provides @Singleton
GameEventProcessor provideGameEventProcessor(
    ReplacementEffectRegistry replacements,
    TriggerDetector triggerDetector,
    TriggerQueue triggerQueue,
    Map<Class<? extends GameEvent>, EventResolver<?>> resolvers,
    EventBus eventBus,
    GameState gameState
) {
    return new DefaultGameEventProcessor(
        replacements, triggerDetector, triggerQueue, resolvers, eventBus, gameState);
}
```

**ReplacementModule**:
```java
@Provides @Singleton
ReplacementEffectRegistry provideReplacementEffectRegistry(GameState gameState) {
    return new DefaultReplacementEffectRegistry(gameState);
}
```

**TriggerModule**:
```java
@Provides @Singleton
TriggerDetector provideTriggerDetector() {
    return new DefaultTriggerDetector();
}

@Provides @Singleton
TriggerQueue provideTriggerQueue() {
    return new DefaultTriggerQueue();
}
```

**ResolverModule**:
```java
@Provides @Singleton
Map<Class<? extends GameEvent>, EventResolver<?>> provideResolvers(LastKnownInformation lki) {
    return Map.of(
        ZoneChangeEvent.class, new ZoneChangeResolver(lki),
        DamageEvent.class, new DamageResolver(),
        LifeChangeEvent.class, new LifeChangeResolver(),
        CounterEvent.class, new CounterResolver(),
        TapEvent.class, new TapResolver());
}
```

## Event Flow: Complete Example

Here's the full flow for "Opponent plays a land, you have Gather Specimens":

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ PlayLandAction.execute(opponent, swamp)                                      │
└─────────────────────────────────┬────────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Create Proposed Event                                                     │
│                                                                              │
│    EntersBattlefieldEvent(                                                   │
│        permanent = swampPermanent,                                           │
│        from = HAND,                                                          │
│        cause = EtbCause.LandPlayed()                                         │
│    )                                                                         │
└─────────────────────────────────┬────────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. GameEventProcessor.process(proposedEvent)                                │
└─────────────────────────────────┬────────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ PHASE 1: REPLACEMENT                                                         │
│                                                                              │
│ replacements.findApplicable(event)                                           │
│     │                                                                        │
│     ▼                                                                        │
│ GatherSpecimensEffect.appliesTo(event, state)?                               │
│     - Is ETB event? YES                                                      │
│     - Is it an opponent's permanent? YES                                     │
│     → Returns TRUE                                                           │
│     │                                                                        │
│     ▼                                                                        │
│ GatherSpecimensEffect.replace(event, state)                                  │
│     - Returns Modified(event with controller = you)                          │
│     │                                                                        │
│     ▼                                                                        │
│ Loop again: findApplicable(modifiedEvent)                                    │
│     - No other replacements apply                                            │
│     → Exit loop                                                              │
└─────────────────────────────────┬────────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ PHASE 2: RESOLUTION                                                          │
│                                                                              │
│ ZoneChangeResolver.resolve(finalEvent, state)                                │
│     - Record LKI                                                             │
│     - Remove card from opponent's hand                                       │
│     - Enter battlefield under YOUR control                                   │
└─────────────────────────────────┬────────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ PHASE 3: TRIGGER DETECTION                                                   │
│                                                                              │
│ triggerDetector.detect(finalEvent, state)                                    │
│     │                                                                        │
│     ▼                                                                        │
│ YourLandfallAbility.condition().matches(finalEvent, state)?                  │
│     - Is land entering battlefield? YES                                      │
│     - Under your control? YES                                                │
│     → TRIGGERS                                                               │
│                                                                              │
│ triggerQueue.addAll(triggers)                                                │
└─────────────────────────────────┬────────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ PHASE 4: NOTIFICATION                                                        │
│                                                                              │
│ eventBus.post(finalEvent)                                                    │
│     │                                                                        │
│     ├──▶ UIObserver: "Show land entering under your control"                 │
│     ├──▶ HistoryLogger: "Record zone change"                                 │
│     └──▶ EventTracker: "Track for 'this turn' queries"                       │
│                                                                              │
│ (These are notifications only - no game logic here)                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

## Who Calls the GameEventProcessor?

Every system that changes game state goes through the `GameEventProcessor`:

| Caller | Action Type | Example |
|--------|------------|---------|
| `GameLoop` | Turn-based actions | Untap, draw for turn |
| `SpellCastingProcess` | Spell resolution | Lightning Bolt resolving |
| `AbilityResolver` | Ability resolution | ETB ability resolving |
| `SBAEngine` | State-based actions | Creature dies from damage |
| `CombatManager` | Combat events | Damage assignment |
| `PrioritySystem` | Player actions | Playing a land |

```java
// Everything goes through the processor
class SpellCastingProcess {
    private final GameEventProcessor processor;

    void resolveSpell(Spell spell, GameState state) {
        // Execute spell effects through processor
        for (var effect : spell.effects()) {
            var event = effect.createEvent(spell, state);
            processor.process(event);  // Replacement → Resolution → Triggers
        }
    }
}

class SBAEngine {
    private final GameEventProcessor processor;

    void checkAndApply(GameState state) {
        var events = new ArrayList<GameEvent>();
        for (var creature : state.battlefield().creatures()) {
            if (creature.hasLethalDamage()) {
                events.add(new DiesEvent(creature, new DiesEvent.DeathCause.StateBasedAction()));
            }
        }
        processor.processBatch(events);  // Replacement → Resolution → Triggers
    }
}
```

## Integration with Game Loop

The GameLoop uses the GameEventProcessor for all state changes:

```java
class GameLoop {
    private final GameEventProcessor actionProcessor;
    private final TriggerQueue triggerQueue;
    private final Stack stack;

    void runPriorityRound() {
        while (true) {
            // SBA loop
            while (sbaEngine.check(state, actionProcessor)) {
                // SBAs use actionProcessor for state changes
            }

            // Flush triggers to stack
            triggerQueue.flushToStack(stack, state);

            // ... rest of priority logic
        }
    }
}
```

## Summary

| Component | Responsibility |
|-----------|---------------|
| **GameEventProcessor** | Orchestrates replacement → resolution → triggers → notification |
| **ReplacementEffectRegistry** | Stores and queries replacement effects (GameState injected) |
| **TriggerDetector** | Finds triggered abilities matching events |
| **TriggerQueue** | Holds triggers until they go on stack |
| **EventResolver** | Type-specific state mutation logic |
| **EventBus** | Simple pub/sub for post-resolution notifications |

The key insight: **game logic** (replacement, resolution, triggers) is separate from **event routing** (pub/sub notification).

## Related Systems

- [Event System](event-system.md) - Event types and the EventBus
- [Turn Tracker](turn-tracker.md) - How actions flow through the game
- [State-Based Actions](state-based-actions.md) - SBAs use the action processor
- [Ability System](ability-system.md) - Triggered abilities and replacement effects
