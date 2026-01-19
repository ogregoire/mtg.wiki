# Game Loop and Turn Structure

The game loop manages turns, phases, steps, and priority - the fundamental flow of an MTG game.

## Relevant Rules

- **Rule 500**: Turn Structure
- **Rule 501**: Beginning Phase
- **Rule 502**: Untap Step
- **Rule 503**: Upkeep Step
- **Rule 504**: Draw Step
- **Rule 505**: Main Phase
- **Rule 506-511**: Combat Phase
- **Rule 512**: Ending Phase
- **Rule 513**: End Step
- **Rule 514**: Cleanup Step
- **Rule 117**: Timing and Priority

## Turn Structure

```
┌───────────────────────────────────────────────────────────────┐
│                           TURN                                │
├───────────────────────────────────────────────────────────────┤
│  BEGINNING PHASE                                              │
│  ├── Untap Step (no priority)                                 │
│  ├── Upkeep Step                                              │
│  └── Draw Step                                                │
├───────────────────────────────────────────────────────────────┤
│  FIRST MAIN PHASE (pre-combat)                                │
├───────────────────────────────────────────────────────────────┤
│  COMBAT PHASE                                                 │
│  ├── Beginning of Combat Step                                 │
│  ├── Declare Attackers Step                                   │
│  ├── Declare Blockers Step                                    │
│  ├── Combat Damage Step (first strike creates extra)          │
│  └── End of Combat Step                                       │
├───────────────────────────────────────────────────────────────┤
│  SECOND MAIN PHASE (post-combat)                              │
├───────────────────────────────────────────────────────────────┤
│  ENDING PHASE                                                 │
│  ├── End Step                                                 │
│  └── Cleanup Step (normally no priority)                      │
└───────────────────────────────────────────────────────────────┘
```

## Who Is Responsible?

```
┌───────────────────────────────────────────────────────────────┐
│                  GAME LOOP ORCHESTRATION                      │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                      GameLoop                           │  │
│  │       (Main orchestrator - runs turns/phases/steps)     │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│        ┌─────────────────────┼─────────────────────────────┐  │
│        ▼                     ▼                             ▼  │
│  ┌───────────┐        ┌────────────┐        ┌───────────┐    │
│  │TurnManager│        │PrioritySys.│        │ SBAEngine │    │
│  └───────────┘        └────────────┘        └───────────┘    │
│                              │                                │
│                              ▼                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                  PlayerInputHandler                     │  │
│  │         (Waits for player actions/passes)               │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│                              ▼                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                 GameActionProcessor                     │  │
│  │              (Executes all state changes)               │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

### How Does a Step Execute?

```
┌───────────────────────────────────────────────────────────────┐
│              HOW DOES A STEP EXECUTE?                         │
│                                                               │
│  1. GameLoop starts step                                      │
│     │                                                         │
│     ▼                                                         │
│  2. EventBus.post(StepStartedEvent)                           │
│     │                                                         │
│     ▼                                                         │
│  3. Step performs turn-based actions                          │
│     (e.g., untap, draw, add lore counters)                    │
│     │                                                         │
│     ▼                                                         │
│  4. If step.hasPriority(): enter priority round               │
│     │   ┌──────────────────────────────────────────────────┐  │
│     │   │ a. SBAEngine.checkAndApply() until none          │  │
│     │   │ b. TriggerQueue.flushToStack()                   │  │
│     │   │ c. PrioritySystem gives priority to AP           │  │
│     │   │ d. Wait for player action or pass                │  │
│     │   │ e. If action → execute via GameActionProcessor   │  │
│     │   │ f. If all pass and stack empty → exit loop       │  │
│     │   │ g. If all pass and stack not empty → resolve top │  │
│     │   │ h. Repeat from (a)                               │  │
│     │   └──────────────────────────────────────────────────┘  │
│     │                                                         │
│     ▼                                                         │
│  5. Step.performEndActions()                                  │
│     │                                                         │
│     ▼                                                         │
│  6. "Until end of step" effects expire                        │
│     │                                                         │
│     ▼                                                         │
│  7. EventBus.post(StepEndedEvent)                             │
└───────────────────────────────────────────────────────────────┘
```

### Key Classes

```java
/** Main game loop orchestrator */
class GameLoop {
    private final TurnManager turnManager;
    private final PrioritySystem prioritySystem;
    private final SBAEngine sbaEngine;
    private final TriggerQueue triggerQueue;
    private final StackManager stackManager;
    private final PlayerInputHandler inputHandler;
    private final EventBus eventBus;

    /** Run a complete game */
    public GameResult run(GameState state) {
        while (!state.isGameOver()) {
            runTurn(turnManager.nextTurn(), state);
        }
        return state.getResult();
    }

    /** Priority round - core of the game loop */
    private void runPriorityRound(GameState state) {
        while (true) {
            // SBAs and triggers before priority
            sbaEngine.checkAndApply(state);
            triggerQueue.flushToStack(stackManager, state);

            // Check end condition
            if (stackManager.isEmpty() && prioritySystem.allPassed()) {
                break;
            }

            // Resolve or wait for action
            if (prioritySystem.allPassed()) {
                stackManager.resolveTop(state);
                prioritySystem.reset();
            } else {
                var action = inputHandler.waitForAction(prioritySystem.current());
                action.execute(state);
            }
        }
    }
}

/** Manages whose turn it is and extra turns */
class TurnManager {
    private final Deque<Turn> extraTurns = new ArrayDeque<>();
    private PlayerId activePlayer;
    private int turnNumber;

    public Turn nextTurn() {
        if (!extraTurns.isEmpty()) {
            return extraTurns.pollFirst();
        }
        activePlayer = nextInTurnOrder(activePlayer);
        return new Turn(activePlayer, ++turnNumber);
    }

    public void addExtraTurn(PlayerId player, TurnPosition position) {
        extraTurns.addFirst(new Turn(player, turnNumber));
    }
}

/** Tracks who has priority and pass state */
class PrioritySystem {
    private PlayerId currentHolder;
    private final Set<PlayerId> passedPlayers = new HashSet<>();

    public void pass(PlayerId player) {
        passedPlayers.add(player);
        currentHolder = nextInAPNAP(player);
    }

    public void reset() {
        passedPlayers.clear();
        currentHolder = activePlayer;
    }

    public boolean allPassed() {
        return passedPlayers.containsAll(allPlayers);
    }
}
```

### Integration with Other Systems

| System                | Role in Game Loop                                   |
|-----------------------|-----------------------------------------------------|
| GameLoop              | Main orchestrator for turns/phases/steps            |
| TurnManager           | Tracks active player, manages extra turns           |
| PrioritySystem        | Tracks who has priority and pass state              |
| SBAEngine             | Called before each priority window                  |
| TriggerQueue          | Collects triggers, flushes to stack in APNAP order  |
| StackManager          | Resolves top of stack when all pass                 |
| PlayerInputHandler    | Async interface for player decisions                |
| GameActionProcessor   | Executes all player actions and state changes       |
| EventBus              | Notifies of turn/phase/step start/end               |

## Phase/Step Processing

Each step follows this pattern:

```java
interface Step {
    /** Turn-based actions at start of step */
    void performTurnBasedActions(GameState state);

    /** Whether players receive priority in this step */
    boolean hasPriority();

    /** Turn-based actions at end of step (before leaving) */
    void performEndActions(GameState state);
}
```

### Standard Step Flow

```
1. Step begins
2. Turn-based actions (if any)
3. State-based actions checked (loop until none)
4. Triggered abilities queued → stack (APNAP order)
5. Active player receives priority
6. Priority cycle (see below)
7. When stack empty and all pass → step ends
8. Step end actions (if any)
9. "Until end of step" effects expire
```

### Special Steps

**Untap Step (Rule 502)**: No player receives priority

```java
class UntapStep implements Step {
    @Override
    public void performTurnBasedActions(GameState state) {
        // 1. Phasing (502.1)
        state.performPhasing();

        // 2. Untap (502.2)
        for (var permanent : state.battlefield().controlledBy(state.activePlayer())) {
            if (permanent.isTapped() && permanent.untapsDuringUntap()) {
                state.untap(permanent);
            }
        }
    }

    @Override
    public boolean hasPriority() {
        return false; // No priority in untap step
    }
}
```

**Cleanup Step (Rule 514)**: Normally no priority

```java
class CleanupStep implements Step {
    @Override
    public void performTurnBasedActions(GameState state) {
        // 1. Discard to hand size (514.1)
        var active = state.activePlayer();
        int handSize = state.hand(active).size();
        int maxHandSize = state.getMaxHandSize(active);
        if (handSize > maxHandSize) {
            state.chooseAndDiscard(active, handSize - maxHandSize);
        }

        // 2. Remove damage and end "until end of turn" (514.2)
        state.battlefield().forEach(p -> p.removeDamage());
        state.endUntilEndOfTurnEffects();
    }

    @Override
    public boolean hasPriority() {
        // Only if SBAs or triggers require it (514.3)
        return false; // Checked dynamically
    }
}
```

## Priority System (Rule 117)

Priority determines when players can take actions.

### APNAP Order

**A**ctive **P**layer, **N**on-**A**ctive **P**layer order:

- Active player acts/chooses first
- Then each other player in turn order
- In Two-Headed Giant: teammates choose together

```java
interface PrioritySystem {
    /** Get current priority holder */
    PlayerId currentPriorityHolder();

    /** Player passes priority */
    void pass(PlayerId player);

    /** Player takes an action (casts spell, activates ability) */
    void actionTaken(PlayerId player);

    /** Check if all players have passed in succession */
    boolean allPassed();

    /** Reset after stack resolution or action */
    void reset();
}
```

### Priority Flow

```
┌───────────────────────────────────────────────────────────────┐
│                      PRIORITY CYCLE                           │
│                                                               │
│  Active player receives priority                              │
│           ↓                                                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  Player with priority may:                              │  │
│  │  • Cast an instant or card with flash                   │  │
│  │  • Activate an activated ability                        │  │
│  │  • Take a special action (mana abilities, etc.)         │  │
│  │  • (Main phase, empty stack) Cast any spell, play land  │  │
│  │  • Pass priority                                        │  │
│  └─────────────────────────────────────────────────────────┘  │
│           ↓                                                   │
│  Action taken?                                                │
│  ├── YES → SBAs checked, triggers queued, back to AP          │
│  └── NO (passed) → Next player in APNAP order                 │
│           ↓                                                   │
│  All players passed in succession?                            │
│  ├── Stack empty → Phase/step ends                            │
│  └── Stack not empty → Top of stack resolves                  │
│           ↓                                                   │
│  After resolution → SBAs, triggers, AP gets priority          │
└───────────────────────────────────────────────────────────────┘
```

### What Requires Priority

| Action | Requires Priority | Uses Stack |
|--------|------------------|------------|
| Cast a spell | Yes | Yes |
| Activate ability | Yes | Yes |
| Activate mana ability | No | No |
| Play a land | Yes (special action) | No |
| Turn face-up (morph) | No (special action) | No |
| Suspend a card | No (special action) | No |

## Turn-Based Actions (Rule 703)

Actions that happen automatically at specific times:

| When | Action |
|------|--------|
| Untap step | Phase in/out, untap |
| Draw step | Draw a card |
| Main phase (first) | Add a lore counter to Sagas |
| Combat | Various (see combat system) |
| Cleanup step | Discard to hand size, remove damage |

```java
interface TurnBasedAction {
    /** When this action occurs */
    TurnBasedTiming timing();

    /** Perform the action */
    void perform(GameState state);
}

enum TurnBasedTiming {
    UNTAP_STEP_PHASING,
    UNTAP_STEP_UNTAP,
    DRAW_STEP_DRAW,
    FIRST_MAIN_PHASE_SAGA,
    CLEANUP_DISCARD,
    CLEANUP_REMOVE_DAMAGE,
    // ... etc
}
```

## Extra Turns, Phases, Steps

Effects can add extra turns, phases, or steps (Rules 500.7-500.10):

```java
interface TurnManager {
    /** The current turn structure */
    Turn currentTurn();

    /** Add an extra turn after another */
    void addExtraTurn(PlayerId player, Turn afterTurn);

    /** Add an extra phase to current turn */
    void addExtraPhase(Phase phase, Phase afterPhase);

    /** Add an extra step to current phase */
    void addExtraStep(Step step, Step afterStep);

    /** Skip a phase or step */
    void skip(Phase phase);
    void skip(Step step);
}
```

### Skipping (Rule 500.11)

When something is skipped:

- Turn-based actions don't happen
- No priority given
- Triggers for "at beginning of X" don't trigger
- "Until end of X" effects still end

## Game End Conditions

The game checks for these during SBA processing (Rule 104):

```java
interface GameEndChecker {
    /** Check if game should end */
    Optional<GameResult> checkGameEnd(GameState state);
}

sealed interface GameResult {
    record Winner(PlayerId player) implements GameResult {}
    record Winners(Set<PlayerId> players) implements GameResult {}
    record Draw() implements GameResult {}
    record Loss(PlayerId player, LossReason reason) implements GameResult {}
}

enum LossReason {
    ZERO_LIFE,
    DREW_FROM_EMPTY_LIBRARY,
    TEN_POISON_COUNTERS,
    EFFECT,
    CONCESSION
}
```

## Implementation: Game Loop

```java
class GameLoop {
    private final TurnManager turnManager;
    private final PrioritySystem priority;
    private final Stack stack;
    private final StateBasedActionEngine sbaEngine;
    private final TriggerQueue triggerQueue;

    void run(GameState state) {
        while (!state.isGameOver()) {
            var turn = turnManager.nextTurn();
            runTurn(turn, state);
        }
    }

    private void runTurn(Turn turn, GameState state) {
        eventBus.post(new TurnStartedEvent(turn.activePlayer(), turn.number()));

        for (var phase : turn.phases()) {
            runPhase(phase, state);
        }
    }

    private void runPhase(Phase phase, GameState state) {
        eventBus.post(new PhaseStartedEvent(phase));

        for (var step : phase.steps()) {
            runStep(step, state);
        }

        eventBus.post(new PhaseEndedEvent(phase));
    }

    private void runStep(Step step, GameState state) {
        eventBus.post(new StepStartedEvent(step));

        // Turn-based actions
        step.performTurnBasedActions(state);

        // Priority round (if this step has priority)
        if (step.hasPriority()) {
            runPriorityRound(state);
        }

        // End actions
        step.performEndActions(state);

        eventBus.post(new StepEndedEvent(step));
    }

    private void runPriorityRound(GameState state) {
        while (true) {
            // SBA loop
            while (sbaEngine.check(state)) {
                // Keep checking until no SBAs
            }

            // Queue triggers to stack
            triggerQueue.flushToStack(stack, state);

            // If stack empty and all passed, done
            if (stack.isEmpty() && priority.allPassed()) {
                break;
            }

            // If all passed but stack not empty, resolve top
            if (priority.allPassed()) {
                stack.resolveTop(state);
                priority.reset();
                continue;
            }

            // Wait for player action
            var action = waitForPlayerAction(priority.currentPriorityHolder());
            action.execute(state);

            if (action.requiresPriorityReset()) {
                priority.reset();
            }
        }
    }
}
```

## Related Systems

- [Stack System](stack-system.md) - Spells and abilities resolve during priority
- [State-Based Actions](state-based-actions.md) - Checked before priority
- [Combat System](combat-system.md) - Combat phase details
- [Event System](event-system.md) - Turn/phase/step events
