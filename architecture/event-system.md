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
│  │  • Receives finalized events from GameEventProcessor   │  │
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

**Note**: The EventBus does NOT handle replacement effects, resolution, or trigger detection. Those responsibilities belong to the [GameEventProcessor](action-processing.md).

## Who Is Responsible?

```
┌───────────────────────────────────────────────────────────────┐
│                    EVENT ORCHESTRATION                        │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                GameEventProcessor                       │  │
│  │          (Creates and posts events to bus)              │  │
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
│  • GameEventProcessor  - All state change events             │
│  • SBAEngine            - Posts via GameEventProcessor       │
│  • CombatManager        - Posts via GameEventProcessor       │
│  • Resolver             - Posts via GameEventProcessor       │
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
│  2. GameEventProcessor receives request                      │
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
/** Creates events after state changes - only GameEventProcessor posts */
class GameEventProcessor {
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
| GameEventProcessor   | Only component that posts events to the bus         |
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

All game events implement the base interface with sealed permits for type safety:

```java
/// Base interface for all game events.
/// GameEvent extends the base Event marker and adds game-specific methods.
public sealed interface GameEvent extends Event
    permits ZoneChangeEvent, DamageEvent, LifeChangeEvent, CounterEvent, TapEvent {

    /// The player affected by this event (for replacement effect choice).
    Player affectedPlayer();
}
```

### Zone Change Events

Zone change events are a sealed hierarchy with specific subtypes for different zone transitions:

```java
/// Base interface for all zone change events.
/// This allows subscribing to either specific events (DrawEvent) or all zone changes.
public sealed interface ZoneChangeEvent extends GameEvent
    permits DrawEvent, DiscardEvent, MillEvent, DiesEvent, ExileEvent,
            EntersBattlefieldEvent, LeavesBattlefieldEvent, ReturnToHandEvent,
            CastEvent, CounterEvent, PutIntoGraveyardEvent, ShuffleIntoLibraryEvent {

    ZoneType from();
    ZoneType to();
}

/// Draw event - single Card (Rule 121.2: cards are drawn one at a time)
public record DrawEvent(Card card, Player player) implements ZoneChangeEvent {
    @Override public ZoneType from() { return ZoneType.LIBRARY; }
    @Override public ZoneType to() { return ZoneType.HAND; }
    @Override public Player affectedPlayer() { return player; }
}

/// Mill event - List<Card> (Rule 701.13: cards are milled together as one action)
public record MillEvent(List<Card> cards, Player player) implements ZoneChangeEvent {
    @Override public ZoneType from() { return ZoneType.LIBRARY; }
    @Override public ZoneType to() { return ZoneType.GRAVEYARD; }
    @Override public Player affectedPlayer() { return player; }
}

/// Discard event - Card from hand
public record DiscardEvent(Card card, Player player, Cause cause) implements ZoneChangeEvent {
    @Override public ZoneType from() { return ZoneType.HAND; }
    @Override public ZoneType to() { return ZoneType.GRAVEYARD; }
    @Override public Player affectedPlayer() { return player; }
}

/// Enters battlefield event - Permanent with cause tracking
public record EntersBattlefieldEvent(
    Permanent permanent, ZoneType from, EtbCause cause
) implements ZoneChangeEvent {
    @Override public ZoneType to() { return ZoneType.BATTLEFIELD; }
    @Override public Player affectedPlayer() { return permanent.controller(); }

    public sealed interface EtbCause {
        record LandPlayed() implements EtbCause {}
        record SpellResolved(ObjectId spellId) implements EtbCause {}
        record AbilityResolved(ObjectId abilityId) implements EtbCause {}
        record Put() implements EtbCause {}
    }
}

/// Leaves battlefield event - Permanent leaving to any zone
public record LeavesBattlefieldEvent(
    Permanent permanent, ZoneType to, Cause cause
) implements ZoneChangeEvent {
    @Override public ZoneType from() { return ZoneType.BATTLEFIELD; }
    @Override public Player affectedPlayer() { return permanent.controller(); }
}

/// Dies event - Permanent going from battlefield to graveyard
public record DiesEvent(Permanent permanent, DeathCause cause) implements ZoneChangeEvent {
    @Override public ZoneType from() { return ZoneType.BATTLEFIELD; }
    @Override public ZoneType to() { return ZoneType.GRAVEYARD; }
    @Override public Player affectedPlayer() { return permanent.controller(); }

    public sealed interface DeathCause {
        record Destroyed() implements DeathCause {}
        record Sacrificed(Player player) implements DeathCause {}
        record StateBasedAction() implements DeathCause {}
    }
}

/// Exile event - Object going to exile from any zone
public record ExileEvent(
    Card card, ZoneType from, Player controller, Cause cause, boolean faceDown
) implements ZoneChangeEvent {
    @Override public ZoneType to() { return ZoneType.EXILE; }
    @Override public Player affectedPlayer() { return controller; }
}

/// Return to hand event
public record ReturnToHandEvent(Card card, ZoneType from, Player owner) implements ZoneChangeEvent {
    @Override public ZoneType to() { return ZoneType.HAND; }
    @Override public Player affectedPlayer() { return owner; }
}

/// Cast event - Card moving to stack
public record CastEvent(Card card, ZoneType from, Player controller) implements ZoneChangeEvent {
    @Override public ZoneType to() { return ZoneType.STACK; }
    @Override public Player affectedPlayer() { return controller; }
}

/// Counter event - Spell being countered (stack to graveyard)
public record CounterEvent(Card card, Cause cause) implements ZoneChangeEvent {
    @Override public ZoneType from() { return ZoneType.STACK; }
    @Override public ZoneType to() { return ZoneType.GRAVEYARD; }
    @Override public Player affectedPlayer() { return card.owner(); }
}

/// Put into graveyard event - Generic graveyard movement
public record PutIntoGraveyardEvent(Card card, ZoneType from, Cause cause) implements ZoneChangeEvent {
    @Override public ZoneType to() { return ZoneType.GRAVEYARD; }
    @Override public Player affectedPlayer() { return card.owner(); }
}

/// Shuffle into library event
public record ShuffleIntoLibraryEvent(List<Card> cards, Player owner) implements ZoneChangeEvent {
    @Override public ZoneType from() { return ZoneType.GRAVEYARD; }  // Most common case
    @Override public ZoneType to() { return ZoneType.LIBRARY; }
    @Override public Player affectedPlayer() { return owner; }
}
```

### Damage Events

Damage events track damage dealt to various targets:

```java
/// Damage event for damage dealt to any target.
/// Uses DamageTarget sealed interface to identify the target type.
public record DamageEvent(
    ObjectId source,
    DamageTarget target,
    int amount,
    boolean isCombatDamage,
    boolean isDeathtouch
) implements GameEvent {
    @Override
    public Player affectedPlayer() {
        return target.affectedPlayer();
    }
}

/// Sealed interface for damage targets.
public sealed interface DamageTarget {
    Player affectedPlayer();

    record PlayerTarget(Player player) implements DamageTarget {
        @Override public Player affectedPlayer() { return player; }
    }

    record CreatureTarget(Permanent creature) implements DamageTarget {
        @Override public Player affectedPlayer() { return creature.controller(); }
    }

    record PlaneswalkerTarget(Permanent planeswalker) implements DamageTarget {
        @Override public Player affectedPlayer() { return planeswalker.controller(); }
    }

    record BattleTarget(Permanent battle) implements DamageTarget {
        @Override public Player affectedPlayer() { return battle.controller(); }
    }
}
```

### Life Events

Life change events track modifications to player life totals:

```java
/// Life change event - tracks life total changes.
/// Located in game/ package since life is player state.
public record LifeChangeEvent(
    Player player,
    int amount,         // Positive for gain, negative for loss
    int previousTotal,
    int newTotal,
    Cause cause
) implements GameEvent {
    @Override
    public Player affectedPlayer() {
        return player;
    }

    public boolean isGain() {
        return amount > 0;
    }

    public boolean isLoss() {
        return amount < 0;
    }
}
```

### Counter Events (Characteristics)

Counter events track counters being added or removed from objects or players.
Located in `characteristics/` package since counters are object characteristics.

**Note**: This is distinct from `zone/CounterEvent` which represents a spell being countered.

```java
/// Counter event for counters being added/removed.
/// Located in characteristics/ package.
public record CounterEvent(
    ObjectOrPlayer target,
    CounterType type,
    int count,              // Positive for add, negative for remove
    Cause cause
) implements GameEvent {
    @Override
    public Player affectedPlayer() {
        return target.affectedPlayer();
    }

    public boolean isAddition() {
        return count > 0;
    }

    public boolean isRemoval() {
        return count < 0;
    }
}

/// Target of counter addition/removal.
public sealed interface ObjectOrPlayer {
    Player affectedPlayer();

    record Object(ObjectId id, Player controller) implements ObjectOrPlayer {
        @Override public Player affectedPlayer() { return controller; }
    }

    record PlayerTarget(Player player) implements ObjectOrPlayer {
        @Override public Player affectedPlayer() { return player; }
    }
}
```

### Tap Events

Tap events track permanents being tapped or untapped:

```java
/// Tap event for tap/untap state changes.
/// Located in object/ package since tap status is object state.
public record TapEvent(
    Permanent permanent,
    boolean tapped,     // true = tapping, false = untapping
    Cause cause
) implements GameEvent {
    @Override
    public Player affectedPlayer() {
        return permanent.controller();
    }

    public boolean isTapping() {
        return tapped;
    }

    public boolean isUntapping() {
        return !tapped;
    }
}
```

## Other Event Types

The following events extend the base `Event` interface but are **not** part of `GameEvent`.
They are used for notification purposes (UI, logging) but don't go through the
GameEventProcessor's replacement/trigger detection system.

### Turn/Phase Events

Turn structure events for tracking game flow:

```java
sealed interface TurnEvent extends Event {}

record TurnStartedEvent(Player activePlayer, int turnNumber) implements TurnEvent {}
record TurnEndedEvent(Player activePlayer, int turnNumber) implements TurnEvent {}
record PhaseStartedEvent(Phase phase, Player activePlayer) implements TurnEvent {}
record PhaseEndedEvent(Phase phase, Player activePlayer) implements TurnEvent {}
record StepStartedEvent(Step step, Player activePlayer) implements TurnEvent {}
record StepEndedEvent(Step step, Player activePlayer) implements TurnEvent {}
```

### Combat Events

Combat structure events:

```java
sealed interface CombatEvent extends Event {}

record AttackerDeclaredEvent(Permanent attacker, AttackTarget target) implements CombatEvent {}
record BlockerDeclaredEvent(Permanent blocker, Permanent attacker) implements CombatEvent {}
record CreatureBlockedEvent(Permanent attacker, List<Permanent> blockers) implements CombatEvent {}
record RemovedFromCombatEvent(Permanent creature) implements CombatEvent {}
record CombatDamageDealtEvent(List<DamageEvent> damageEvents) implements CombatEvent {}
```

### Spell/Ability Events

Spell and ability lifecycle events:

```java
sealed interface SpellEvent extends Event {}

record SpellCastEvent(Card spell, Player controller, Cause cause) implements SpellEvent {}
record SpellResolvedEvent(Card spell) implements SpellEvent {}

sealed interface AbilityEvent extends Event {}

record AbilityActivatedEvent(ObjectId source, Ability ability, Player controller) implements AbilityEvent {}
record AbilityTriggeredEvent(ObjectId source, TriggeredAbility ability, GameEvent triggeringEvent) implements AbilityEvent {}
record AbilityResolvedEvent(ObjectId abilityOnStack) implements AbilityEvent {}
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
public record EntersBattlefieldEvent(
    Permanent permanent, ZoneType from, EtbCause cause
) implements ZoneChangeEvent {

    /// Create modified copy with different controller.
    /// Used by control-changing replacement effects like Gather Specimens.
    public EntersBattlefieldEvent withController(Player newController) {
        return new EntersBattlefieldEvent(
            permanent.withController(newController), from, cause);
    }

    /// Create modified copy with different cause.
    public EntersBattlefieldEvent withCause(EtbCause newCause) {
        return new EntersBattlefieldEvent(permanent, from, newCause);
    }
}
```

## Last Known Information

Events capture enough information for triggers to use "last known information".
LKI is recorded by the `ZoneChangeResolver` before zone changes occur:

```java
public interface LastKnownInformation {
    /// Record a snapshot of an object before it changes zones.
    void record(ObjectSnapshot snapshot);

    /// Get the last known info for an object (may have moved/died).
    Optional<ObjectSnapshot> get(ObjectId id);
}

public record ObjectSnapshot(
    ObjectId id,
    ZoneType zone,
    Player owner,
    Player controller,
    Characteristics characteristics,
    ObjectStatus status,
    Counters counters,
    int markedDamage
) {
    /// Create snapshot from an event and game state.
    public static ObjectSnapshot of(ZoneChangeEvent event, GameState state) {
        // Implementation captures current state before zone change
    }
}
```

## Related Systems

- [Trigger System](trigger-system.md) - Comprehensive taxonomy of all trigger conditions (Rule 603)
- [Action Processing](action-processing.md) - How events are processed (replacement, resolution, triggers)
- [Ability System](ability-system.md) - Triggered abilities that respond to events
- [State-Based Actions](state-based-actions.md) - Generate events for game state changes
- [Zone System](zone-system.md) - Zone change events
