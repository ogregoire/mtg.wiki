# Event System

The event system defines the **event types** used throughout the engine and the **EventBus** for pub/sub notification. For how events are processed (replacement, resolution, triggers), see [Action Processing](action-processing.md).

## Overview

Events are immutable records representing things that happen in the game. They serve two purposes:

1. **Communication**: Notify observers (UI, logging, history) of state changes
2. **Trigger matching**: Triggered abilities check events to determine if they trigger

```
┌───────────────────────────────────────────────────────────────┐
│                       EVENT SYSTEM                            │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                     Event Types                         │  │
│  │   (Immutable records describing game occurrences)       │  │
│  └─────────────────────────────────────────────────────────┘  │
│                            │                                  │
│                            ▼                                  │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                       EventBus                          │  │
│  │               (Simple pub/sub routing)                  │  │
│  │                                                         │  │
│  │  • Receives finalized events from GameActionProcessor   │  │
│  │  • Routes to all interested subscribers                 │  │
│  │  • NO game logic - just message delivery                │  │
│  └─────────────────────────────────────────────────────────┘  │
│                            │                                  │
│              ┌─────────────┼─────────────┐                    │
│              ▼             ▼             ▼                    │
│         ┌────────┐   ┌──────────┐   ┌─────────┐               │
│         │   UI   │   │  History │   │ Logging │               │
│         └────────┘   └──────────┘   └─────────┘               │
└───────────────────────────────────────────────────────────────┘
```

**Note**: The EventBus does NOT handle replacement effects, resolution, or trigger detection. Those responsibilities belong to the [GameActionProcessor](action-processing.md).

## Who Is Responsible?

```
┌───────────────────────────────────────────────────────────────┐
│                    EVENT ORCHESTRATION                        │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │               GameActionProcessor                       │  │
│  │         (Creates and posts events to bus)               │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│                              ▼                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                      EventBus                           │  │
│  │               (Routes to subscribers)                   │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│        ┌─────────────────────┼─────────────────────┐          │
│        ▼                     ▼                     ▼          │
│  ┌───────────┐        ┌────────────┐        ┌───────────┐     │
│  │ UIObserver│        │HistoryRec. │        │EventLogger│     │
│  └───────────┘        └────────────┘        └───────────┘     │
│                                                               │
│  Publishers:                                                  │
│  • GameActionProcessor  - All state change events             │
│  • SBAEngine            - Posts via GameActionProcessor       │
│  • CombatManager        - Posts via GameActionProcessor       │
│  • Resolver             - Posts via GameActionProcessor       │
│                                                               │
│  Subscribers:                                                 │
│  • UIObserver           - Updates visual display              │
│  • HistoryRecorder      - Records for replay/undo             │
│  • EventLogger          - Debug/audit logging                 │
│  • TriggerWatcher       - Detects triggered abilities         │
└───────────────────────────────────────────────────────────────┘
```

### Event Publishing Flow

```
┌───────────────────────────────────────────────────────────────┐
│              HOW DOES AN EVENT GET PUBLISHED?                 │
│                                                               │
│  1. Component requests state change                           │
│     │                                                         │
│     ▼                                                         │
│  2. GameActionProcessor receives request                      │
│     │                                                         │
│     ▼                                                         │
│  3. Replacement effects applied (may modify event)            │
│     │                                                         │
│     ▼                                                         │
│  4. State mutation executed                                   │
│     │                                                         │
│     ▼                                                         │
│  5. Event created with final values                           │
│     │                                                         │
│     ▼                                                         │
│  6. eventBus.post(event)                                      │
│     │                                                         │
│     ▼                                                         │
│  7. All subscribers receive notification                      │
└───────────────────────────────────────────────────────────────┘
```

### Key Classes

```java
/** Creates events after state changes - only GameActionProcessor posts */
class GameActionProcessor {
    private final EventBus eventBus;
    private final EventFactory eventFactory;

    public void moveToZone(ObjectId objectId, Zone destination, Cause cause) {
        // ... replacement effects, state mutation ...

        // Create appropriate event based on zones involved
        Event event = eventFactory.createZoneChangeEvent(
            objectId, fromZone, destination, cause
        );

        // Post to all subscribers
        eventBus.post(event);
    }
}

/** Creates the right event type based on context */
class EventFactory {
    public ZoneChangeEvent createZoneChangeEvent(
            ObjectId id, Zone from, Zone to, Cause cause) {
        return switch (to) {
            case BATTLEFIELD -> new EntersBattlefieldEvent(id, from, controller, cause);
            case GRAVEYARD when from == BATTLEFIELD ->
                new DiesEvent(id, controller, cause);
            case GRAVEYARD when from == HAND ->
                new DiscardEvent(controller, id, cause);
            case EXILE -> new ExiledEvent(id, from, controller, cause, false);
            default -> new GenericZoneChangeEvent(id, from, to, controller, cause);
        };
    }
}
```

### Subscriber Registration

```java
/** Subscribers register at game start */
class Game {
    private final EventBus eventBus;

    public Game(EventBus eventBus, GameConfig config) {
        this.eventBus = eventBus;

        // Core subscribers
        eventBus.subscribe(new HistoryRecorder());
        eventBus.subscribe(new TriggerWatcher(triggerRegistry));

        // Optional subscribers based on config
        if (config.hasUI()) {
            eventBus.subscribe(new UIObserver(config.ui()));
        }
        if (config.isDebugMode()) {
            eventBus.subscribe(new EventLogger());
        }
    }
}
```

### Integration with Other Systems

| System                | Role with Events                                    |
|-----------------------|-----------------------------------------------------|
| GameActionProcessor   | Only component that posts events to the bus         |
| TriggerWatcher        | Subscribes to detect which triggered abilities fire |
| TriggerRegistry       | Stores active triggers; TriggerWatcher queries it   |
| UIObserver            | Subscribes to update visual representation          |
| HistoryRecorder       | Subscribes to build game log for replay/undo        |
| LastKnownInfo         | Updated before zone changes for trigger reference   |

## EventBus

The EventBus is a simple pub/sub mechanism for event notification:

```java
interface EventBus {
    /** Subscribe to receive events */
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
```

### Simple Implementation

```java
class SimpleEventBus implements EventBus {
    private final List<EventSubscriber> subscribers = new CopyOnWriteArrayList<>();

    @Override
    public void subscribe(EventSubscriber subscriber) {
        subscribers.add(subscriber);
    }

    @Override
    public void unsubscribe(EventSubscriber subscriber) {
        subscribers.remove(subscriber);
    }

    @Override
    public void post(Event event) {
        subscribers.stream()
            .filter(s -> s.isInterestedIn(event))
            .forEach(s -> s.onEvent(event));
    }
}
```

### Common Subscribers

```java
// UI updates
class UIObserver implements EventSubscriber {
    @Override
    public void onEvent(Event event) {
        switch (event) {
            case ZoneChangeEvent zce -> updateZoneDisplay(zce);
            case DamageEvent de -> showDamageAnimation(de);
            case LifeChangeEvent lce -> updateLifeTotal(lce);
            // ...
        }
    }
}

// Game history for replay/undo
class HistoryRecorder implements EventSubscriber {
    private final List<Event> history = new ArrayList<>();

    @Override
    public void onEvent(Event event) {
        history.add(event);
    }
}

// Debug logging
class EventLogger implements EventSubscriber {
    @Override
    public void onEvent(Event event) {
        log.debug("Event: {}", event);
    }
}
```

## Event Types

All events implement the marker interface:

```java
sealed interface Event permits
    ZoneChangeEvent,
    DamageEvent,
    LifeChangeEvent,
    CounterEvent,
    TurnEvent,
    CombatEvent,
    SpellEvent,
    AbilityEvent {}
```

### Zone Change Events

```java
sealed interface ZoneChangeEvent extends Event {
    ObjectId objectId();
    Zone from();
    Zone to();
    PlayerId intendedController();
    Cause cause();
}

record EntersBattlefieldEvent(
    ObjectId objectId,
    Zone from,
    PlayerId intendedController,
    Cause cause
) implements ZoneChangeEvent {
    @Override public Zone to() { return Zone.BATTLEFIELD; }
}

record LeavesBattlefieldEvent(
    ObjectId objectId,
    Zone to,
    PlayerId previousController,
    Cause cause
) implements ZoneChangeEvent {
    @Override public Zone from() { return Zone.BATTLEFIELD; }
}

record DiesEvent(
    ObjectId objectId,
    PlayerId previousController,
    Cause cause
) implements ZoneChangeEvent {
    @Override public Zone from() { return Zone.BATTLEFIELD; }
    @Override public Zone to() { return Zone.GRAVEYARD; }
}

record DrawEvent(
    PlayerId player,
    ObjectId cardId
) implements ZoneChangeEvent {
    @Override public Zone from() { return Zone.LIBRARY; }
    @Override public Zone to() { return Zone.HAND; }
}

record DiscardEvent(
    PlayerId player,
    ObjectId cardId,
    Cause cause
) implements ZoneChangeEvent {
    @Override public Zone from() { return Zone.HAND; }
    @Override public Zone to() { return Zone.GRAVEYARD; }
}

record ExiledEvent(
    ObjectId objectId,
    Zone from,
    PlayerId controller,
    Cause cause,
    boolean faceDown
) implements ZoneChangeEvent {
    @Override public Zone to() { return Zone.EXILE; }
}
```

### Damage Events

```java
sealed interface DamageEvent extends Event {
    ObjectId source();
    int amount();
    boolean isCombatDamage();
    boolean isDeathtouch();
}

record DamageToPlayerEvent(
    ObjectId source,
    PlayerId target,
    int amount,
    boolean isCombatDamage,
    boolean isDeathtouch
) implements DamageEvent {}

record DamageToCreatureEvent(
    ObjectId source,
    ObjectId target,
    int amount,
    boolean isCombatDamage,
    boolean isDeathtouch
) implements DamageEvent {}

record DamageToPlaneswalkerEvent(
    ObjectId source,
    ObjectId target,
    int amount
) implements DamageEvent {
    @Override public boolean isCombatDamage() { return false; }
    @Override public boolean isDeathtouch() { return false; }
}

record DamageToBattleEvent(
    ObjectId source,
    ObjectId target,
    int amount,
    boolean isCombatDamage
) implements DamageEvent {
    @Override public boolean isDeathtouch() { return false; }
}
```

### Life Events

```java
sealed interface LifeChangeEvent extends Event {
    PlayerId player();
    int amount();
    int newTotal();
}

record LifeGainEvent(
    PlayerId player,
    int amount,
    int newTotal,
    Cause cause
) implements LifeChangeEvent {}

record LifeLossEvent(
    PlayerId player,
    int amount,
    int newTotal,
    Cause cause
) implements LifeChangeEvent {}

record LifeSetEvent(
    PlayerId player,
    int previousTotal,
    int newTotal
) implements LifeChangeEvent {
    @Override public int amount() { return newTotal - previousTotal; }
}
```

### Counter Events

```java
sealed interface CounterEvent extends Event {
    ObjectOrPlayer target();
    CounterType type();
    int count();
}

record CounterAddedEvent(
    ObjectOrPlayer target,
    CounterType type,
    int count,
    Cause cause
) implements CounterEvent {}

record CounterRemovedEvent(
    ObjectOrPlayer target,
    CounterType type,
    int count,
    Cause cause
) implements CounterEvent {}

record CounterMovedEvent(
    ObjectOrPlayer from,
    ObjectOrPlayer to,
    CounterType type,
    int count
) implements CounterEvent {
    @Override public ObjectOrPlayer target() { return to; }
}

sealed interface ObjectOrPlayer {
    record Object(ObjectId id) implements ObjectOrPlayer {}
    record Player(PlayerId id) implements ObjectOrPlayer {}
}
```

### Turn/Phase Events

```java
sealed interface TurnEvent extends Event {}

record TurnStartedEvent(
    PlayerId activePlayer,
    int turnNumber
) implements TurnEvent {}

record TurnEndedEvent(
    PlayerId activePlayer,
    int turnNumber
) implements TurnEvent {}

record PhaseStartedEvent(Phase phase) implements TurnEvent {}
record PhaseEndedEvent(Phase phase) implements TurnEvent {}
record StepStartedEvent(Step step) implements TurnEvent {}
record StepEndedEvent(Step step) implements TurnEvent {}
```

### Combat Events

```java
sealed interface CombatEvent extends Event {}

record AttackerDeclaredEvent(
    ObjectId attacker,
    AttackTarget target
) implements CombatEvent {}

record BlockerDeclaredEvent(
    ObjectId blocker,
    ObjectId attacker
) implements CombatEvent {}

record CreatureBlockedEvent(
    ObjectId attacker,
    List<ObjectId> blockers
) implements CombatEvent {}

record RemovedFromCombatEvent(
    ObjectId creature
) implements CombatEvent {}

record CombatDamageDealtEvent(
    List<DamageEvent> damageEvents
) implements CombatEvent {}
```

### Spell/Ability Events

```java
sealed interface SpellEvent extends Event {}

record SpellCastEvent(
    ObjectId spell,
    PlayerId controller,
    Cause cause  // Normal cast, flashback, etc.
) implements SpellEvent {}

record SpellResolvedEvent(
    ObjectId spell
) implements SpellEvent {}

record SpellCounteredEvent(
    ObjectId spell,
    Cause cause
) implements SpellEvent {}

sealed interface AbilityEvent extends Event {}

record AbilityActivatedEvent(
    ObjectId source,
    Ability ability,
    PlayerId controller
) implements AbilityEvent {}

record AbilityTriggeredEvent(
    ObjectId source,
    TriggeredAbility ability,
    Event triggeringEvent
) implements AbilityEvent {}

record AbilityResolvedEvent(
    ObjectId abilityOnStack
) implements AbilityEvent {}
```

## Cause Tracking

Events track their cause for:
- Determining if damage is combat damage
- Knowing what caused a creature to die
- Replacement effect eligibility
- Trigger conditions ("when you cast", "when you sacrifice")

```java
sealed interface Cause {
    /** Caused by a spell's effect */
    record SpellEffect(ObjectId spell) implements Cause {}

    /** Caused by an ability's effect */
    record AbilityEffect(ObjectId source, Ability ability) implements Cause {}

    /** Combat damage */
    record CombatDamage(ObjectId attacker) implements Cause {}

    /** State-based action */
    record StateBasedAction(SBAType type) implements Cause {}

    /** Cost payment */
    record CostPayment(ObjectId payer, Cost cost) implements Cause {}

    /** Turn-based action */
    record TurnBasedAction(TurnBasedActionType type) implements Cause {}

    /** Special action (playing a land, morphing, etc.) */
    record SpecialAction(SpecialActionType type, PlayerId player) implements Cause {}

    /** Rule-mandated (cleanup discard, etc.) */
    record GameRule(String rule) implements Cause {}
}
```

## Event Immutability

All events are immutable records. When a replacement effect modifies an event, it creates a new event:

```java
record EntersBattlefieldEvent(
    ObjectId objectId,
    Zone from,
    PlayerId intendedController,
    Cause cause
) implements ZoneChangeEvent {

    /** Create modified copy with different controller */
    public EntersBattlefieldEvent withController(PlayerId newController) {
        return new EntersBattlefieldEvent(objectId, from, newController, cause);
    }

    /** Create modified copy with different cause */
    public EntersBattlefieldEvent withCause(Cause newCause) {
        return new EntersBattlefieldEvent(objectId, from, intendedController, newCause);
    }
}
```

## Last Known Information

Events capture enough information for triggers to use "last known information":

```java
interface LastKnownInformation {
    /** Store LKI when an object changes zones */
    void store(ObjectId id, ObjectSnapshot snapshot);

    /** Get LKI for an object (may have moved/died) */
    ObjectSnapshot get(ObjectId id);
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

## Related Systems

- [Action Processing](action-processing.md) - How events are processed (replacement, resolution, triggers)
- [Ability System](ability-system.md) - Triggered abilities that respond to events
- [State-Based Actions](state-based-actions.md) - Generate events for game state changes
- [Zone System](zone-system.md) - Zone change events
