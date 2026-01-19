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
│  │                 GameActionProcessor                     │  │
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

## Who Calls the GameActionProcessor?

Every system that changes game state goes through the `GameActionProcessor`:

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
    private final GameActionProcessor processor;

    void resolveSpell(Spell spell, GameState state) {
        // Execute spell effects through processor
        for (var effect : spell.effects()) {
            var event = effect.createEvent(spell, state);
            processor.process(event);  // Replacement → Resolution → Triggers
        }
    }
}

class SBAEngine {
    private final GameActionProcessor processor;

    void checkAndApply(GameState state) {
        for (var creature : state.battlefield().creatures()) {
            if (creature.hasLethalDamage()) {
                var dieEvent = new DiesEvent(creature.id(), ...);
                processor.process(dieEvent);  // Replacement → Resolution → Triggers
            }
        }
    }
}
```

## Where Do Replacement Effects Come From?

Replacement effects are registered from **static abilities** (like continuous effects):

```
┌───────────────────────────────────────────────────────────────┐
│           REPLACEMENT EFFECT REGISTRATION                     │
│                                                               │
│  Permanent enters with replacement ability                    │
│  (e.g., "If a creature you control would die,                │
│         exile it instead")                                    │
│           │                                                   │
│           ▼                                                   │
│  StaticAbilityScanner.scanAndRegister(permanent)              │
│           │                                                   │
│           ▼                                                   │
│  Ability produces ReplacementEffect                           │
│           │                                                   │
│           ▼                                                   │
│  ReplacementEffectRegistry.register(effect, source)           │
│                                                               │
│  ─────────────────────────────────────────────────────────    │
│                                                               │
│  When an event is processed:                                  │
│           │                                                   │
│           ▼                                                   │
│  GameActionProcessor.process(event)                           │
│           │                                                   │
│           ▼                                                   │
│  ReplacementEffectRegistry.findApplicable(event)              │
│           │                                                   │
│           ├── Filter: effect.appliesTo(event)?                │
│           ├── Filter: source still valid?                     │
│           └── Filter: not already applied to this event?      │
│                                                               │
│  If multiple apply → affected player chooses (Rule 616.1)     │
└───────────────────────────────────────────────────────────────┘
```

```java
class ReplacementEffectRegistry {
    private final List<RegisteredReplacement> replacements = new ArrayList<>();

    record RegisteredReplacement(
        ReplacementEffect effect,
        ObjectId source,
        PlayerId controller
    ) {}

    /** Find replacements that apply to an event */
    List<ReplacementEffect> findApplicable(Event event, GameState state) {
        return replacements.stream()
            .filter(r -> state.exists(r.source()))  // Source still on battlefield
            .filter(r -> r.effect().appliesTo(event, state))
            .map(RegisteredReplacement::effect)
            .toList();
    }

    /** Register a replacement effect */
    void register(ReplacementEffect effect, ObjectId source, PlayerId controller) {
        replacements.add(new RegisteredReplacement(effect, source, controller));
    }

    /** Unregister when source leaves battlefield */
    void unregister(ObjectId source) {
        replacements.removeIf(r -> r.source().equals(source));
    }
}
```

## Why This Separation?

A traditional EventBus is a simple pub/sub mechanism:

```java
// Traditional EventBus - just routes messages
class EventBus {
    void post(Event event) {
        subscribers.forEach(s -> s.handle(event));
    }
}
```

But MTG requires complex orchestration **before** an event is finalized:

1. **Replacement effects** can modify, prevent, or split events
2. **Resolution** must apply the (possibly modified) event to game state
3. **Triggers** must be detected against the final event
4. **Only then** should observers be notified

This orchestration logic belongs in a **GameActionProcessor**, not an EventBus.

## GameActionProcessor

The GameActionProcessor is the central orchestrator for all game state changes:

```java
class GameActionProcessor {
    private final ReplacementEffectRegistry replacements;
    private final GameState state;
    private final TriggerDetector triggerDetector;
    private final TriggerQueue triggerQueue;
    private final EventBus eventBus;  // Simple pub/sub for notification

    /**
     * Process a proposed event through replacement, resolution, and triggers.
     */
    void process(Event proposedEvent) {
        // Phase 1: Replacement
        Event finalEvent = applyReplacements(proposedEvent);
        if (finalEvent == null) {
            return;  // Event was prevented
        }

        // Phase 2: Resolution
        resolve(finalEvent);

        // Phase 3: Trigger Detection
        var triggers = triggerDetector.detect(finalEvent, state);
        triggerQueue.queueAll(triggers);

        // Phase 4: Notification (via EventBus)
        eventBus.post(finalEvent);
    }

    private Event applyReplacements(Event event) {
        Event current = event;

        while (true) {
            var applicable = replacements.findApplicable(current, state);
            if (applicable.isEmpty()) {
                return current;
            }

            // If multiple, affected player chooses (Rule 616.1)
            var chosen = chooseReplacement(applicable, current);
            var result = chosen.replace(current, state);

            switch (result) {
                case ReplacementResult.Modified(var modified) -> current = modified;
                case ReplacementResult.Prevented() -> { return null; }
                case ReplacementResult.Multiple(var events) -> {
                    // Process each sub-event recursively
                    events.forEach(this::process);
                    return null;  // Original event replaced by multiple
                }
            }
        }
    }

    private void resolve(Event event) {
        // Delegate to appropriate resolver based on event type
        switch (event) {
            case ZoneChangeEvent zce -> zoneManager.executeZoneChange(zce);
            case DamageEvent de -> damageResolver.executeDamage(de);
            case LifeChangeEvent lce -> playerManager.executeLifeChange(lce);
            case CounterEvent ce -> counterManager.executeCounterChange(ce);
            // ... etc
        }
    }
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
│        objectId = swamp,                                                     │
│        from = HAND,                                                          │
│        intendedController = opponent,                                        │
│        cause = LandPlayed(opponent)                                          │
│    )                                                                         │
└─────────────────────────────────┬────────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. GameActionProcessor.process(proposedEvent)                                │
└─────────────────────────────────┬────────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ PHASE 1: REPLACEMENT                                                         │
│                                                                              │
│ replacements.findApplicable(event, state)                                    │
│     │                                                                        │
│     ▼                                                                        │
│ GatherSpecimensEffect.appliesTo(event, state)?                               │
│     - Is ETB event? YES                                                      │
│     - Is cause LandPlayed? YES                                               │
│     - Is player an opponent? YES                                             │
│     - Is it a land? YES                                                      │
│     → Returns TRUE                                                           │
│     │                                                                        │
│     ▼                                                                        │
│ GatherSpecimensEffect.replace(event, state)                                  │
│     - Marks itself as used                                                   │
│     - Returns Modified(event.withController(you))                            │
│     │                                                                        │
│     ▼                                                                        │
│ Loop again: findApplicable(modifiedEvent, state)                             │
│     - GatherSpecimens: used=true, returns FALSE                              │
│     - No other replacements apply                                            │
│     → Empty list, exit loop                                                  │
│                                                                              │
│ Final event:                                                                 │
│    EntersBattlefieldEvent(                                                   │
│        objectId = swamp,                                                     │
│        from = HAND,                                                          │
│        intendedController = YOU,  ← CHANGED                                  │
│        cause = LandPlayed(opponent)                                          │
│    )                                                                         │
└─────────────────────────────────┬────────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ PHASE 2: RESOLUTION                                                          │
│                                                                              │
│ zoneManager.executeZoneChange(finalEvent)                                    │
│     - Remove swamp from opponent's hand                                      │
│     - Create Permanent from swamp                                            │
│     - Set controller = YOU                                                   │
│     - Add to battlefield                                                     │
│     - Record timestamp                                                       │
│     - Store last known information                                           │
└─────────────────────────────────┬────────────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ PHASE 3: TRIGGER DETECTION                                                   │
│                                                                              │
│ triggerDetector.detect(finalEvent, state)                                    │
│     │                                                                        │
│     ▼                                                                        │
│ Check all registered triggered abilities:                                    │
│                                                                              │
│ YourLandfallAbility.matches(finalEvent)?                                     │
│     - Is land entering battlefield? YES                                      │
│     - Under your control? YES (intendedController = YOU                      │
│     → TRIGGERS                                                               │
│                                                                              │
│ OpponentLandfallAbility.matches(finalEvent)?                                 │
│     - Is land entering battlefield? YES                                      │
│     - Under opponent's control? NO (controller = YOU)                        │
│     → Does NOT trigger                                                       │
│                                                                              │
│ triggerQueue.queue(YourLandfallAbility, source, finalEvent)                  │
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
│     └──▶ AnimationSystem: "Animate card moving"                              │
│                                                                              │
│ (These are notifications only - no game logic here)                          │
└──────────────────────────────────────────────────────────────────────────────┘
```

## ReplacementEffectRegistry

Manages all active replacement effects:

```java
interface ReplacementEffectRegistry {
    /** Register a replacement effect */
    void register(ReplacementEffect effect, Duration duration);

    /** Remove a replacement effect */
    void remove(ReplacementEffect effect);

    /** Find all effects that could apply to an event */
    List<ReplacementEffect> findApplicable(Event event, GameState state);

    /** Clean up expired effects */
    void cleanup(GameState state);
}
```

### Replacement Effect Ordering (Rule 616)

When multiple replacement effects apply:

```java
List<ReplacementEffect> orderReplacements(
    List<ReplacementEffect> applicable,
    Event event,
    GameState state
) {
    // 1. Self-replacement effects first (Rule 614.15)
    var self = applicable.stream()
        .filter(ReplacementEffect::isSelfReplacement)
        .toList();

    // 2. Then control-changing effects for ETB
    var control = applicable.stream()
        .filter(e -> e.isControlChanging() && event instanceof EntersBattlefieldEvent)
        .toList();

    // 3. Then copy effects for ETB
    var copy = applicable.stream()
        .filter(e -> e.isCopyEffect() && event instanceof EntersBattlefieldEvent)
        .toList();

    // 4. Remaining: affected player/controller chooses
    var remaining = /* everything else */;

    // Apply in order, with player choice for remaining
    return concat(self, control, copy, remaining);
}
```

## TriggerDetector

Finds triggered abilities that match an event:

```java
interface TriggerDetector {
    /** Find all abilities triggered by this event */
    List<TriggeredAbilityInstance> detect(Event event, GameState state);
}

class TriggerDetectorImpl implements TriggerDetector {
    private final TriggerRegistry registry;

    @Override
    public List<TriggeredAbilityInstance> detect(Event event, GameState state) {
        return registry.allTriggers().stream()
            .filter(trigger -> trigger.condition().matches(event, state))
            .filter(trigger -> trigger.isActiveIn(state))  // Check zone, etc.
            .filter(trigger -> checkInterveningIf(trigger, state))
            .map(trigger -> createInstance(trigger, event, state))
            .toList();
    }

    private boolean checkInterveningIf(TriggeredAbility trigger, GameState state) {
        return trigger.interveningIf()
            .map(predicate -> predicate.test(state))
            .orElse(true);
    }
}
```

## EventBus (Simple Pub/Sub)

The EventBus is now just a simple notification mechanism:

```java
interface EventBus {
    /** Subscribe to events */
    void subscribe(EventSubscriber subscriber);

    /** Unsubscribe */
    void unsubscribe(EventSubscriber subscriber);

    /** Post an event to all subscribers */
    void post(Event event);
}

interface EventSubscriber {
    /** Handle an event notification */
    void onEvent(Event event);

    /** Optional: filter which events to receive */
    default boolean isInterestedIn(Event event) {
        return true;
    }
}

class SimpleEventBus implements EventBus {
    private final List<EventSubscriber> subscribers = new CopyOnWriteArrayList<>();

    @Override
    public void post(Event event) {
        subscribers.stream()
            .filter(s -> s.isInterestedIn(event))
            .forEach(s -> s.onEvent(event));
    }
}
```

## Batch Processing

Some game actions produce multiple events that should be processed together:

```java
interface BatchProcessor {
    /** Begin collecting events */
    void beginBatch();

    /** Add an event to the current batch */
    void add(Event event);

    /** Process all events in the batch */
    void endBatch();
}

class GameActionProcessor {
    private final BatchProcessor batchProcessor;

    void processBatch(List<Event> events) {
        // Store pre-batch state for last known information
        var preBatchState = state.snapshot();

        // Process all events
        var resolvedEvents = new ArrayList<Event>();
        for (var event : events) {
            var finalEvent = applyReplacements(event);
            if (finalEvent != null) {
                resolve(finalEvent);
                resolvedEvents.add(finalEvent);
            }
        }

        // Detect triggers for all events together
        var allTriggers = resolvedEvents.stream()
            .flatMap(e -> triggerDetector.detect(e, state).stream())
            .toList();
        triggerQueue.queueAll(allTriggers);

        // Notify for all events
        resolvedEvents.forEach(eventBus::post);
    }
}
```

## Integration with Game Loop

The GameLoop uses the GameActionProcessor for all state changes:

```java
class GameLoop {
    private final GameActionProcessor actionProcessor;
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
| **GameActionProcessor** | Orchestrates replacement → resolution → triggers |
| **ReplacementEffectRegistry** | Stores and queries replacement effects |
| **TriggerDetector** | Finds triggered abilities matching events |
| **TriggerQueue** | Holds triggers until they go on stack |
| **EventBus** | Simple pub/sub for post-resolution notifications |

The key insight: **game logic** (replacement, resolution, triggers) is separate from **event routing** (pub/sub notification).

## Related Systems

- [Event System](event-system.md) - Event types and the EventBus
- [Game Loop](game-loop.md) - How actions flow through the game
- [State-Based Actions](state-based-actions.md) - SBAs use the action processor
- [Ability System](ability-system.md) - Triggered abilities and replacement effects
