# Action System

The action system defines the different types of actions in MTG and how they are executed. This document clarifies the distinction between **player actions**, **turn-based actions**, **special actions**, and **game events**.

## Terminology Clarification

The MTG rules and this codebase use "action" in several different contexts:

| Term | What It Means | Example |
|------|---------------|---------|
| **Player Action** | Something a player actively chooses to do | Cast a spell, activate an ability |
| **Turn-Based Action** | Automatic action at a specific point in the turn | Untap, draw for turn |
| **Special Action** | Action that doesn't use the stack | Play a land, turn morph face-up |
| **State-Based Action** | Game rules enforcement (not player-initiated) | Creature with 0 toughness dies |
| **GameEvent** | Data describing a state change | `DiesEvent`, `DrawEvent` |

## Relevant Rules

- **Rule 116**: Special Actions
- **Rule 117**: Timing and Priority
- **Rule 703**: Turn-Based Actions
- **Rule 704**: State-Based Actions

## Architecture Overview

```
┌───────────────────────────────────────────────────────────────┐
│                    ACTION SYSTEM OVERVIEW                     │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                 Player Has Priority                     │  │
│  │                        │                                │  │
│  │    ┌──────────────────┬┴──────────────────┐             │  │
│  │    ▼                  ▼                   ▼             │  │
│  │ ┌────────┐      ┌──────────┐      ┌─────────────┐       │  │
│  │ │ Player │      │ Special  │      │    Pass     │       │  │
│  │ │ Action │      │ Action   │      │  Priority   │       │  │
│  │ │        │      │          │      │             │       │  │
│  │ │• Cast  │      │• Land    │      │ No stack    │       │  │
│  │ │• Activ.│      │• Morph   │      │ change      │       │  │
│  │ └───┬────┘      │• Suspend │      └─────────────┘       │  │
│  │     │           └────┬─────┘                            │  │
│  │     │                │                                  │  │
│  │     ▼                ▼                                  │  │
│  │ ┌────────────────────────────────────────────────────┐  │  │
│  │ │              ActionExecutor                        │  │  │
│  │ │  • Validates action legality                       │  │  │
│  │ │  • Creates GameEvent(s)                            │  │  │
│  │ │  • Sends to GameEventProcessor                     │  │  │
│  │ └────────────────────────────────────────────────────┘  │  │
│  │                        │                                │  │
│  └────────────────────────┼────────────────────────────────┘  │
│                           ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │              GameEventProcessor                         │  │
│  │                                                         │  │
│  │  1. Apply replacement effects                           │  │
│  │  2. Resolve event (mutate state)                        │  │
│  │  3. Detect triggered abilities                          │  │
│  │  4. Post to EventBus                                    │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

## Who Is Responsible?

```
┌───────────────────────────────────────────────────────────────┐
│                 ACTION SYSTEM COMPONENTS                      │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  PlayerInputHandler                                     │  │
│  │  • Receives player input (from UI/AI/network)           │  │
│  │  • Returns PlayerAction for execution                   │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│                           ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  ActionValidator                                        │  │
│  │  • Checks timing (has priority?)                        │  │
│  │  • Checks legality (can cast at instant speed?)         │  │
│  │  • Checks restrictions (can't cast creatures?)          │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│                           ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  ActionExecutor                                         │  │
│  │  • Dispatches to appropriate handler                    │  │
│  │  • SpellCastingProcess, AbilityActivationProcess, etc.  │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│                           ▼                                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  GameEventProcessor (processes events, not actions)     │  │
│  │  • Receives GameEvent from executor                     │  │
│  │  • Applies replacement → resolution → triggers          │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

| Component | Responsibility |
|-----------|---------------|
| `PlayerInputHandler` | Async interface to receive player decisions |
| `ActionValidator` | Checks if an action is legal given current game state |
| `ActionExecutor` | Dispatches actions to appropriate handlers |
| `SpellCastingProcess` | Handles Rule 601 spell casting steps |
| `AbilityActivationProcess` | Handles Rule 602 ability activation steps |
| `SpecialActionHandler` | Handles Rule 116 special actions |
| `GameEventProcessor` | Processes GameEvents (replacement, resolution, triggers) |

## Player Actions (Rule 117)

Player actions are things a player actively chooses to do when they have priority.

### PlayerAction Interface

```java
/// A player action that can be taken when the player has priority.
/// Actions are validated before execution and may be rejected if illegal.
public sealed interface PlayerAction {

    /// The player attempting to take this action.
    Player player();

    /// Whether this action uses the stack.
    boolean usesStack();

    /// Whether this action requires priority.
    default boolean requiresPriority() {
        return true;
    }
}
```

### Action Types

The actual implementation uses inner records within the sealed interface:

```java
/// Sealed interface for player actions.
/// Located in be.imgn.mtg.engine.turn package.
public sealed interface PlayerAction {

    /// The player taking the action.
    Player player();

    /// Pass priority to the next player.
    record Pass(Player player) implements PlayerAction {}

    /// Cast a spell from hand (or other zone with permission).
    record CastSpell(Player player, ObjectId cardId) implements PlayerAction {}

    /// Activate an activated ability.
    record ActivateAbility(Player player, ObjectId sourceId, int abilityIndex)
        implements PlayerAction {}

    /// Play a land (special action, doesn't use stack).
    record PlayLand(Player player, ObjectId cardId) implements PlayerAction {}

    /// Take a special action (morph face-up, suspend, etc.).
    record SpecialAction(Player player, SpecialActionType type, ObjectId targetId)
        implements PlayerAction {}
}
```

### Action Validation

```java
/// Validates whether an action is legal in the current game state.
public interface ActionValidator {

    /// Check if the action can be taken.
    ValidationResult validate(PlayerAction action, GameState state);
}

public sealed interface ValidationResult {
    record Legal() implements ValidationResult {}
    record Illegal(String reason, IllegalActionType type) implements ValidationResult {}
}

public enum IllegalActionType {
    NO_PRIORITY,           // Player doesn't have priority
    WRONG_TIMING,          // Can't cast sorcery now
    ILLEGAL_TARGET,        // Target is invalid
    CANNOT_PAY_COST,       // Can't afford the cost
    RESTRICTION_VIOLATED,  // Effect prevents this action
    LAND_ALREADY_PLAYED,   // Already played land this turn
    NOT_IN_ZONE,           // Card not in expected zone
    SPLIT_SECOND           // Split second spell on stack
}
```

### Action Execution

```java
/// Executes validated player actions.
public interface ActionExecutor {

    /// Execute an action after validation.
    /// Returns a result indicating success or failure.
    ExecutionResult execute(PlayerAction action, GameState state);
}

public sealed interface ExecutionResult {
    /// Action completed successfully.
    record Success(List<GameEvent> events) implements ExecutionResult {}

    /// Action was aborted (e.g., player backed out during targeting).
    record Aborted(String reason) implements ExecutionResult {}

    /// Action became illegal during execution.
    record Illegal(String reason) implements ExecutionResult {}
}

class DefaultActionExecutor implements ActionExecutor {
    private final PrioritySystem prioritySystem;
    private final SpecialActionHandler specialActions;

    @Override
    public ExecutionResult execute(PlayerAction action, GameState state) {
        var result = switch (action) {
            case PlayerAction.Pass pass -> {
                prioritySystem.pass(pass.player());
                yield new ExecutionResult.Success(List.of());
            }
            case PlayerAction.PlayLand playLand -> specialActions.playLand(playLand, state);
            case PlayerAction.SpecialAction special -> specialActions.execute(special, state);
            case PlayerAction.CastSpell cast ->
                throw new UnsupportedOperationException("CastSpell not yet implemented");
            case PlayerAction.ActivateAbility activate ->
                throw new UnsupportedOperationException("ActivateAbility not yet implemented");
        };
        // Reset priority on any non-Pass action that succeeds
        if (!(action instanceof PlayerAction.Pass) && result instanceof ExecutionResult.Success) {
            prioritySystem.reset();
        }
        return result;
    }
}
```

## Special Actions (Rule 116)

Special actions don't use the stack and some don't even require priority.

### Special Action Types

```java
public enum SpecialActionType {
    /// Play a land (116.2a) - requires priority, once per turn
    PLAY_LAND(true),

    /// Turn face-down creature face up (116.2b) - doesn't require priority
    TURN_FACE_UP(false),

    /// Suspend a card from hand (116.2c) - requires priority
    SUSPEND(true),

    /// Put a companion into hand (116.2d) - requires priority, once per game
    COMPANION(true),

    /// Roll a die for planar die (116.2e) - requires priority
    ROLL_PLANAR_DIE(true),

    /// Take a dungeon venture (custom) - requires priority
    VENTURE_INTO_DUNGEON(true),

    /// Complete a day/night cycle action
    DAY_NIGHT_CHANGE(false);

    private final boolean requiresPriority;

    public boolean requiresPriority() {
        return requiresPriority;
    }
}
```

### Special Action Handler

```java
public interface SpecialActionHandler {

    /// Play a land (Rule 116.2a).
    ExecutionResult playLand(PlayerAction.PlayLand action, GameState state);

    /// Execute a special action.
    ExecutionResult execute(PlayerAction.SpecialAction action, GameState state);
}

class DefaultSpecialActionHandler implements SpecialActionHandler {
    // Injected dependencies

    @Override
    public ExecutionResult playLand(PlayerAction.PlayLand action, GameState state) {
        // Validate: player has land drop remaining (full validation in DefaultActionValidator)
        // Move card from hand to battlefield
        // Track land drop used
        // Note: Detailed implementation omitted - see actual code
        return new ExecutionResult.Success(List.of());
    }

    @Override
    public ExecutionResult execute(PlayerAction.SpecialAction action, GameState state) {
        return switch (action.type()) {
            case TURN_FACE_UP -> turnFaceUp(action, state);
            case SUSPEND -> suspend(action, state);
            case COMPANION -> companion(action, state);
            case FORETELL -> foretell(action, state);
            default -> throw new UnsupportedOperationException(
                "Special action not yet implemented: " + action.type());
        };
    }

    // Individual special action handlers...
}
```

## Turn-Based Actions (Rule 703)

Turn-based actions happen automatically at specific points during a turn. They are not player decisions.

### Turn-Based Action Interface

```java
/// An action that happens automatically at a specific point in the turn.
/// Turn-based actions don't use the stack and don't involve player choice.
public interface TurnBasedAction {

    /// When this action occurs.
    TurnBasedTiming timing();

    /// Execute the action.
    void execute(GameState state, GameEventProcessor processor);
}

public enum TurnBasedTiming {
    // Untap step (502)
    UNTAP_STEP_PHASING,    // 502.1 - Phasing happens first
    UNTAP_STEP_UNTAP,      // 502.2 - Then untap

    // Draw step (504)
    DRAW_STEP_DRAW,        // 504.1 - Draw a card

    // First main phase
    MAIN_PHASE_SAGA,       // Add lore counter to Sagas

    // Combat (various)
    COMBAT_DAMAGE_DEALT,   // 510.2 - Deal combat damage

    // Cleanup step (514)
    CLEANUP_DISCARD,       // 514.1 - Discard to hand size
    CLEANUP_REMOVE_DAMAGE, // 514.2 - Remove damage, end "until EOT"
}
```

### Turn-Based Action Registry

```java
/// Registry of all turn-based actions.
public interface TurnBasedActionRegistry {

    /// Get actions for a specific timing.
    List<TurnBasedAction> getActionsFor(TurnBasedTiming timing);

    /// Execute all actions for a timing.
    void executeAll(TurnBasedTiming timing, GameState state, GameEventProcessor processor);
}

class DefaultTurnBasedActionRegistry implements TurnBasedActionRegistry {
    private final Map<TurnBasedTiming, List<TurnBasedAction>> actionsByTiming;

    public DefaultTurnBasedActionRegistry(List<TurnBasedAction> actions) {
        // Group actions by timing using EnumMap for efficiency
        this.actionsByTiming = new EnumMap<>(TurnBasedTiming.class);
        for (var action : actions) {
            actionsByTiming.computeIfAbsent(action.timing(), k -> new ArrayList<>())
                .add(action);
        }
    }

    @Override
    public List<TurnBasedAction> getActionsFor(TurnBasedTiming timing) {
        return List.copyOf(actionsByTiming.getOrDefault(timing, List.of()));
    }

    @Override
    public void executeAll(TurnBasedTiming timing, GameState state, GameEventProcessor processor) {
        for (var action : getActionsFor(timing)) {
            action.execute(state, processor);
        }
    }
}
```

### Example Turn-Based Actions

```java
/// Draw for turn (Rule 504.1).
class DrawForTurnAction implements TurnBasedAction {
    @Override
    public TurnBasedTiming timing() {
        return DRAW_STEP_DRAW;
    }

    @Override
    public void execute(GameState state, GameEventProcessor processor) {
        var activePlayer = state.activePlayer();

        // Skip if library is empty (will be caught by SBAs)
        if (state.library(activePlayer).isEmpty()) {
            state.recordDrawFromEmptyLibrary(activePlayer);
            return;
        }

        var card = state.library(activePlayer).drawTop();
        var event = new DrawEvent(card, activePlayer);
        processor.process(event);
    }
}

/// Untap permanents (Rule 502.2).
class UntapAction implements TurnBasedAction {
    @Override
    public TurnBasedTiming timing() {
        return UNTAP_STEP_UNTAP;
    }

    @Override
    public void execute(GameState state, GameEventProcessor processor) {
        var activePlayer = state.activePlayer();

        // Find all tapped permanents controlled by active player
        // that untap during the untap step
        var toUntap = state.battlefield().permanents().stream()
            .filter(p -> p.controller().equals(activePlayer))
            .filter(Permanent::isTapped)
            .filter(Permanent::untapsDuringUntapStep)
            .toList();

        // Untap all simultaneously
        var events = toUntap.stream()
            .map(p -> new TapEvent(p, false, new Cause.TurnBasedAction(UNTAP_STEP_UNTAP)))
            .toList();

        processor.processBatch(events);
    }
}

/// Discard to hand size (Rule 514.1).
class DiscardToHandSizeAction implements TurnBasedAction {
    @Override
    public TurnBasedTiming timing() {
        return CLEANUP_DISCARD;
    }

    @Override
    public void execute(GameState state, GameEventProcessor processor) {
        var activePlayer = state.activePlayer();
        var handSize = state.hand(activePlayer).size();
        var maxHandSize = state.maxHandSize(activePlayer);

        if (handSize > maxHandSize) {
            var toDiscard = handSize - maxHandSize;
            // Player chooses which cards to discard
            var chosen = state.playerChoosesCards(
                activePlayer,
                state.hand(activePlayer).cards(),
                toDiscard,
                "Choose cards to discard"
            );

            var events = chosen.stream()
                .map(card -> new DiscardEvent(card, activePlayer, new Cause.GameRule("514.1")))
                .toList();

            processor.processBatch(events);
        }
    }
}
```

## Integration with Game Loop

The game loop uses the action system at key points:

```java
class GameLoop {
    private final ActionValidator validator;
    private final ActionExecutor executor;
    private final TurnBasedActionRegistry turnBasedActions;
    private final PrioritySystem priority;
    private final PlayerInputHandler input;

    void runStep(Step step, GameState state) {
        // 1. Turn-based actions for this step
        for (var timing : step.turnBasedTimings()) {
            turnBasedActions.executeAll(timing, state, processor);
        }

        // 2. Priority round (if step has priority)
        if (step.hasPriority()) {
            runPriorityRound(state);
        }

        // 3. End-of-step turn-based actions
        for (var timing : step.endTimings()) {
            turnBasedActions.executeAll(timing, state, processor);
        }
    }

    void runPriorityRound(GameState state) {
        while (true) {
            // SBAs and triggers...

            if (priority.allPassed() && stack.isEmpty()) {
                break;
            }

            if (priority.allPassed()) {
                stack.resolveTop(state);
                priority.reset();
                continue;
            }

            // Wait for player action
            var action = input.waitForAction(priority.currentHolder());

            // Validate
            var validation = validator.validate(action, state);
            if (validation instanceof ValidationResult.Illegal illegal) {
                input.reportIllegalAction(illegal);
                continue;
            }

            // Execute
            var result = executor.execute(action, state);
            if (result instanceof ExecutionResult.Success) {
                if (action.usesStack()) {
                    priority.reset();  // Back to active player
                }
            }
        }
    }
}
```

## Naming Conventions

The codebase distinguishes clearly between:

- **PlayerAction**: What players do (cast, activate, pass) - located in `action/` package
- **GameEvent**: What happens to game state (draw, die, damage) - located in `event/` package
- **GameEventProcessor**: Processes GameEvents through replacement/resolution/triggers - located in `event/` package

This naming convention ensures clear separation:
- Actions are player choices that may or may not create events
- Events are state change descriptors that flow through the processor
- The processor handles MTG-specific logic (replacement effects, trigger detection)

## Package Structure

Current package organization:

```
be.imgn.mtg.engine/
├── action/                            # Action system (Rule 116, 703)
│   ├── ActionExecutor.java            # Interface: Executes validated actions
│   ├── ActionValidator.java           # Interface: Validates action legality
│   ├── ExecutionResult.java           # Sealed result of execution
│   ├── IllegalActionType.java         # Enum: Reasons an action is illegal
│   ├── SpecialActionHandler.java      # Interface: Handles Rule 116 special actions
│   ├── SpecialActionType.java         # Enum: Special action types (Rule 116)
│   ├── TurnBasedAction.java           # Interface for turn-based actions
│   ├── TurnBasedActionRegistry.java   # Interface: Registry of turn-based actions
│   ├── TurnBasedTiming.java           # Enum: When turn-based actions occur
│   ├── ValidationResult.java          # Sealed result of validation
│   └── internal/
│       ├── ActionModule.java          # Guice bindings
│       ├── DefaultActionExecutor.java # Dispatches actions to handlers
│       ├── DefaultActionValidator.java# Validates timing and priority
│       ├── DefaultSpecialActionHandler.java
│       ├── DefaultTurnBasedActionRegistry.java
│       └── turnbased/                 # Turn-based action implementations
│           ├── DayNightAction.java    # Rule 502.2
│           ├── DiscardToHandSizeAction.java  # Rule 514.1
│           ├── DrawForTurnAction.java # Rule 504.1
│           ├── EndDurationEffectsAction.java # Rule 514.2
│           ├── PhasingAction.java     # Rule 502.1, 702.26
│           ├── RemoveDamageAction.java# Rule 514.2
│           └── UntapAction.java       # Rule 502.3
├── turn/
│   ├── PlayerAction.java              # Sealed interface for player actions
│   │   ├── Pass                       # Pass priority
│   │   ├── PlayLand                   # Play a land (special action)
│   │   ├── CastSpell                  # Cast a spell
│   │   ├── ActivateAbility            # Activate an ability
│   │   └── SpecialAction              # Other special actions
│   └── ...
├── event/
│   ├── GameEvent.java                 # Sealed interface for game events
│   ├── GameEventProcessor.java        # Central event processing orchestrator
│   └── ...
└── ...
```

## Summary

| Concept | Interface | Uses Stack | Requires Priority | Handler |
|---------|-----------|------------|-------------------|---------|
| Cast Spell | `CastSpellAction` | Yes | Yes | `SpellCastingProcess` |
| Activate Ability | `ActivateAbilityAction` | Usually | Yes | `AbilityActivationProcess` |
| Mana Ability | `ActivateAbilityAction` | No | No | `ManaAbilityHandler` |
| Play Land | `PlayLandAction` | No | Yes | `SpecialActionHandler` |
| Special Action | `TakeSpecialAction` | No | Varies | `SpecialActionHandler` |
| Pass Priority | `PassPriorityAction` | No | Yes | (inline) |
| Turn-Based | `TurnBasedAction` | No | No | `TurnBasedActionRegistry` |
| State-Based | N/A | No | No | `SBAEngine` |

## Related Systems

- [Turn Tracker](turn-tracker.md) - When actions are taken and turn-based actions execute
- [Stack System](stack-system.md) - Spells and abilities placed by actions
- [Ability System](ability-system.md) - Activated abilities as actions
- [Action Processing](action-processing.md) - How GameEvents are processed
- [State-Based Actions](state-based-actions.md) - Automatic game rule enforcement
