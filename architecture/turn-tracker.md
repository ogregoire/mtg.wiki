# Turn Tracker and Turn Structure

The `TurnTracker` manages turns, phases, steps, priority, and game flow - the fundamental structure of an MTG game.

## Relevant Rules

### Turn Structure
- **Rule 500**: General Turn Structure
- **Rule 501**: Beginning Phase
- **Rule 502**: Untap Step
- **Rule 503**: Upkeep Step
- **Rule 504**: Draw Step
- **Rule 505**: Main Phase
- **Rule 506-511**: Combat Phase
- **Rule 512**: Ending Phase
- **Rule 513**: End Step
- **Rule 514**: Cleanup Step

### Timing and Priority
- **Rule 117**: Timing and Priority
- **Rule 116**: Special Actions

### Turn-Based and State-Based Actions
- **Rule 703**: Turn-Based Actions
- **Rule 704**: State-Based Actions

### Game Start and End
- **Rule 103**: Starting the Game
- **Rule 104**: Ending the Game

### Special Mechanics
- **Rule 723**: Ending Turns and Phases
- **Rule 724**: The Monarch
- **Rule 725**: The Initiative
- **Rule 730**: Day and Night

### Multiplayer
- **Rule 101.4**: APNAP Order
- **Rule 800**: Multiplayer Rules
- **Rule 801**: Limited Range of Influence
- **Rule 802**: Attack Multiple Players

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
│  ├── Declare Blockers Step (skipped if no attackers)          │
│  ├── Combat Damage Step (first strike creates extra)          │
│  └── End of Combat Step                                       │
├───────────────────────────────────────────────────────────────┤
│  SECOND MAIN PHASE (post-combat)                              │
├───────────────────────────────────────────────────────────────┤
│  ENDING PHASE                                                 │
│  ├── End Step                                                 │
│  └── Cleanup Step (normally no priority, may loop)            │
└───────────────────────────────────────────────────────────────┘
```

## System Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                    TURN TRACKER SYSTEM                        │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                     TurnTracker                         │  │
│  │    (Main orchestrator - runs turns/phases/steps)        │  │
│  │    Package: be.imgn.mtg.engine.turn                     │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│        ┌─────────────────────┼─────────────────────────────┐  │
│        ▼                     ▼                             ▼  │
│  ┌───────────┐        ┌────────────┐        ┌───────────┐    │
│  │TurnState  │        │PrioritySys.│        │ SBAEngine │    │
│  └───────────┘        └────────────┘        └───────────┘    │
│        │                     │                                │
│        ▼                     ▼                                │
│  ┌───────────┐        ┌────────────────────────────────────┐  │
│  │ExtraTurns │        │         PlayerInputHandler         │  │
│  │Queue      │        │    (Waits for player actions)      │  │
│  └───────────┘        └────────────────────────────────────┘  │
│                              │                                │
│                              ▼                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                 GameEventProcessor                      │  │
│  │              (Executes all state changes)               │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

### Key Classes

```java
/**
 * Main turn tracker - orchestrates game flow.
 *
 * @mtg.rule 500 Turn Structure
 * @mtg.rule 117 Timing and Priority
 */
class TurnTracker {
    private final TurnState turnState;
    private final PrioritySystem prioritySystem;
    private final SBAEngine sbaEngine;
    private final TriggerQueue triggerQueue;
    private final StackManager stackManager;
    private final PlayerInputHandler inputHandler;
    private final DurationTracker durationTracker;
    private final DesignationTracker designationTracker;
    private final EventBus eventBus;

    /** Run a complete game from initialization to end */
    public GameResult run(GameState state) {
        initialize(state);

        while (!state.isGameOver()) {
            runTurn(turnState.nextTurn(), state);
        }
        return state.getResult();
    }
}
```

### Integration with Other Systems

| System              | Role in Turn Tracking                               |
|---------------------|-----------------------------------------------------|
| TurnTracker         | Main orchestrator for turns/phases/steps            |
| TurnState           | Tracks active player, turn number, extra turns      |
| PrioritySystem      | Tracks who has priority and pass state              |
| SBAEngine           | Called before each priority window                  |
| TriggerQueue        | Collects triggers, flushes to stack in APNAP order  |
| StackManager        | Resolves top of stack when all pass                 |
| DurationTracker     | Tracks "until end of" effect expiration             |
| DesignationTracker  | Tracks Monarch, Initiative, Day/Night               |
| PlayerInputHandler  | Async interface for player decisions                |
| GameEventProcessor  | Executes all player actions and state changes       |
| EventBus            | Notifies of turn/phase/step start/end               |

---

## Game Initialization (Rule 103)

Before the first turn, the game must be initialized:

```
┌───────────────────────────────────────────────────────────────┐
│                   GAME INITIALIZATION                         │
│                                                               │
│  1. Determine starting player (103.1)                         │
│     • First game: mutual agreement                            │
│     • Subsequent games: previous loser chooses                │
│     │                                                         │
│     ▼                                                         │
│  2. Setup steps in order (103.2)                              │
│     a. Set aside sideboards                                   │
│     b. Reveal companion (if any)                              │
│     c. Commander to command zone                              │
│     d. Choose sticker sheets                                  │
│     e. Conspiracies to command zone                           │
│     │                                                         │
│     ▼                                                         │
│  3. Shuffle decks → become libraries (103.3)                  │
│     │                                                         │
│     ▼                                                         │
│  4. Set starting life totals (103.4)                          │
│     • Default: 20                                             │
│     • Commander: 40                                           │
│     • Two-Headed Giant: 30 (shared)                           │
│     │                                                         │
│     ▼                                                         │
│  5. Draw starting hands + mulligans (103.5)                   │
│     • APNAP order for mulligan decisions                      │
│     • Vancouver mulligan: draw 7, put N on bottom             │
│     • Multiplayer/Brawl: first mulligan is free               │
│     │                                                         │
│     ▼                                                         │
│  6. Opening hand actions (103.6)                              │
│     • Leylines, etc. - starting player first                  │
│     │                                                         │
│     ▼                                                         │
│  7. First turn begins (103.8)                                 │
│     • Two-player: first player skips draw step                │
│     • Multiplayer: no one skips draw step                     │
└───────────────────────────────────────────────────────────────┘
```

```java
/**
 * Game initialization before first turn.
 *
 * @mtg.rule 103 Starting the Game
 */
class GameInitializer {

    public void initialize(GameState state, GameConfig config) {
        // 103.1: Determine starting player
        var startingPlayer = determineStartingPlayer(state, config);
        state.setActivePlayer(startingPlayer);

        // 103.2: Setup steps
        for (var player : state.players()) {
            setupPlayer(player, config);
        }

        // 103.3: Shuffle libraries
        for (var player : state.players()) {
            state.library(player).shuffle();
        }

        // 103.4: Set life totals
        int startingLife = config.format().startingLife();
        for (var player : state.players()) {
            state.setLife(player, startingLife);
        }

        // 103.5: Draw hands and mulligans
        drawStartingHands(state, config);
        processMulligans(state, config);

        // 103.6: Opening hand actions (Leylines, etc.)
        processOpeningHandActions(state);

        // 103.8: Mark first turn draw step skip (two-player only)
        if (state.players().size() == 2) {
            state.setSkipDrawStep(startingPlayer, true);
        }
    }
}
```

---

## Step Execution Flow

### Standard Step Flow (Rule 500)

```
┌───────────────────────────────────────────────────────────────┐
│                   STEP EXECUTION FLOW                         │
│                                                               │
│  1. TurnTracker starts step                                   │
│     │                                                         │
│     ▼                                                         │
│  2. "Until [this step]" effects expire (500.4)                │
│     │                                                         │
│     ▼                                                         │
│  3. EventBus.post(StepStartedEvent)                           │
│     │                                                         │
│     ▼                                                         │
│  4. Step performs turn-based actions (703.3)                  │
│     (e.g., untap, draw, add lore counters)                    │
│     ALWAYS FIRST - before SBAs, triggers, priority            │
│     │                                                         │
│     ▼                                                         │
│  5. If step.hasPriority(): enter priority round               │
│     │   ┌──────────────────────────────────────────────────┐  │
│     │   │ Priority Distribution Algorithm (117.5):         │  │
│     │   │ a. Perform all SBAs as single event              │  │
│     │   │ b. Repeat (a) until no SBAs performed            │  │
│     │   │ c. Put all triggered abilities on stack (APNAP)  │  │
│     │   │ d. Repeat from (a) until no SBAs and no triggers │  │
│     │   │ e. Active player receives priority               │  │
│     │   │ f. Wait for player action or pass                │  │
│     │   │ g. If action → execute, reset to (a)             │  │
│     │   │ h. If all pass and stack empty → exit            │  │
│     │   │ i. If all pass and stack not empty → resolve top │  │
│     │   │ j. Reset to (a)                                  │  │
│     │   └──────────────────────────────────────────────────┘  │
│     │                                                         │
│     ▼                                                         │
│  6. Step.performEndActions()                                  │
│     │                                                         │
│     ▼                                                         │
│  7. "Until end of [step]" effects expire (500.5)              │
│     │                                                         │
│     ▼                                                         │
│  8. Mana pools empty (703.4q)                                 │
│     │                                                         │
│     ▼                                                         │
│  9. EventBus.post(StepEndedEvent)                             │
│     │                                                         │
│     ▼                                                         │
│  10. NO GAME EVENTS between steps (500.12)                    │
└───────────────────────────────────────────────────────────────┘
```

### Step Interface

```java
/**
 * A step within a phase.
 *
 * @mtg.rule 500.1 Turn Structure
 */
interface Step {
    /** The type of this step */
    StepType type();

    /** Turn-based actions at start of step (703.3) */
    void performTurnBasedActions(GameState state);

    /** Whether players receive priority in this step */
    boolean hasPriority();

    /** Turn-based actions at end of step (before leaving) */
    default void performEndActions(GameState state) {}
}

enum StepType {
    UNTAP,
    UPKEEP,
    DRAW,
    BEGINNING_OF_COMBAT,
    DECLARE_ATTACKERS,
    DECLARE_BLOCKERS,
    COMBAT_DAMAGE,
    END_OF_COMBAT,
    END,
    CLEANUP
}
```

### Special Steps

#### Untap Step (Rule 502) - No Priority

```java
/**
 * Untap step - no player receives priority.
 *
 * @mtg.rule 502 Untap Step
 */
class UntapStep implements Step {
    @Override
    public void performTurnBasedActions(GameState state) {
        // 502.1: Phasing (simultaneous, turn-based action)
        state.performPhasing();

        // 502.2: Day/Night check (turn-based action)
        state.checkDayNight();

        // 502.3: Active player untaps permanents (simultaneous)
        var toUntap = state.battlefield()
            .controlledBy(state.activePlayer())
            .filter(p -> p.isTapped() && p.untapsDuringUntap())
            .toList();
        toUntap.forEach(state::untap);
    }

    @Override
    public boolean hasPriority() {
        return false; // 502.4: No priority in untap step
    }
}
```

#### Cleanup Step (Rule 514) - May Loop

The cleanup step normally has no priority, but if SBAs or triggers occur, it repeats:

```java
/**
 * Cleanup step - may loop if SBAs or triggers occur.
 *
 * @mtg.rule 514 Cleanup Step
 */
class CleanupStep implements Step {
    @Override
    public void performTurnBasedActions(GameState state) {
        // 514.1: Discard to hand size (turn-based action)
        var active = state.activePlayer();
        int handSize = state.hand(active).size();
        int maxHandSize = state.getMaxHandSize(active);
        if (handSize > maxHandSize) {
            state.chooseAndDiscard(active, handSize - maxHandSize);
        }

        // 514.2: Remove damage and end "until end of turn" (simultaneous)
        state.battlefield().forEach(Permanent::removeDamage);
        state.durationTracker().endUntilEndOfTurnEffects();
    }

    @Override
    public boolean hasPriority() {
        return false; // 514.3: Normally no priority
    }

    /**
     * 514.3a: If SBAs would be performed or triggers are waiting,
     * those are processed and ANOTHER CLEANUP STEP begins.
     */
    public boolean requiresAnotherCleanup(GameState state, SBAEngine sbaEngine, TriggerQueue triggers) {
        return sbaEngine.wouldPerformActions(state) || triggers.hasWaitingTriggers();
    }
}
```

```java
// In TurnTracker - cleanup step loop handling
private void runCleanupStep(CleanupStep step, GameState state) {
    while (true) {
        eventBus.post(new StepStartedEvent(step));
        step.performTurnBasedActions(state);

        // 514.3a: Check if SBAs or triggers require priority
        if (step.requiresAnotherCleanup(state, sbaEngine, triggerQueue)) {
            // Give priority, then start another cleanup step
            runPriorityRound(state);
            // Loop continues with new cleanup step
        } else {
            // Normal exit - no priority given
            break;
        }

        eventBus.post(new StepEndedEvent(step));
    }

    // Final cleanup step ends
    durationTracker.expireUntilEndOfStep(step);
    emptyManaPools(state);
    eventBus.post(new StepEndedEvent(step));
}
```

#### End Step Special Rule (Rule 513.2)

```java
/**
 * End step - "at beginning of end step" triggers created during
 * this step don't trigger until next turn's end step.
 *
 * @mtg.rule 513.2
 */
class EndStep implements Step {
    @Override
    public void performTurnBasedActions(GameState state) {
        // No turn-based actions, but mark that we're in end step
        // so triggers created now wait until next turn
        state.setInEndStep(true);
    }

    @Override
    public boolean hasPriority() {
        return true;
    }

    @Override
    public void performEndActions(GameState state) {
        state.setInEndStep(false);
    }
}
```

---

## Priority System (Rule 117)

### Priority Distribution Algorithm (Rule 117.5)

```
┌───────────────────────────────────────────────────────────────┐
│              PRIORITY DISTRIBUTION (117.5)                    │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  1. Perform all state-based actions as single event     │  │
│  │  2. Repeat step 1 until no SBAs performed               │  │
│  │  3. Put all triggered abilities on stack (APNAP order)  │  │
│  │  4. Repeat from step 1 until no SBAs AND no triggers    │  │
│  │  5. Appropriate player receives priority                │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                               │
│  Note: This happens BEFORE any player gets priority AND       │
│        AFTER every spell/ability resolution                   │
└───────────────────────────────────────────────────────────────┘
```

```java
/**
 * Priority round implementation.
 *
 * @mtg.rule 117 Timing and Priority
 * @mtg.rule 117.5 Priority Distribution Algorithm
 */
private void runPriorityRound(GameState state) {
    while (true) {
        // 117.5: Priority distribution algorithm
        stabilizeGameState(state);

        // Check end condition: stack empty and all passed
        if (stackManager.isEmpty() && prioritySystem.allPassed()) {
            break;
        }

        // If all passed but stack not empty, resolve top
        if (prioritySystem.allPassed()) {
            stackManager.resolveTop(state);
            prioritySystem.reset();
            continue; // Back to SBA/trigger check
        }

        // Wait for player action
        var action = inputHandler.waitForAction(prioritySystem.currentPriorityHolder());

        if (action.isPass()) {
            prioritySystem.pass(action.player());
        } else {
            action.execute(state);
            // 117.3c: Player who took action receives priority
            prioritySystem.reset();
        }
    }
}

/**
 * Stabilize game state: SBAs and triggers until stable.
 *
 * @mtg.rule 117.5
 */
private void stabilizeGameState(GameState state) {
    while (true) {
        // Steps 1-2: SBA loop
        boolean sbasPerformed;
        do {
            sbasPerformed = sbaEngine.checkAndApply(state);
        } while (sbasPerformed);

        // Step 3: Queue triggers to stack (APNAP order)
        boolean triggersQueued = triggerQueue.flushToStack(stackManager, state);

        // Step 4: If no SBAs and no triggers, we're stable
        if (!triggersQueued) {
            break;
        }
        // Otherwise loop back to check SBAs again
    }
}
```

### APNAP Order (Rule 101.4)

```java
/**
 * APNAP (Active Player, Non-Active Player) order.
 * Used for simultaneous choices and actions.
 *
 * @mtg.rule 101.4
 */
interface APNAPOrder {
    /** Get players in APNAP order starting from active player */
    List<PlayerId> getOrder(GameState state);

    /** Get players in APNAP order for a specific context */
    List<PlayerId> getOrder(GameState state, PlayerId activePlayer);
}

class APNAPOrderImpl implements APNAPOrder {
    @Override
    public List<PlayerId> getOrder(GameState state) {
        var result = new ArrayList<PlayerId>();
        var active = state.activePlayer();
        result.add(active);

        // Add remaining players in turn order
        var current = state.nextPlayerInTurnOrder(active);
        while (!current.equals(active)) {
            result.add(current);
            current = state.nextPlayerInTurnOrder(current);
        }
        return result;
    }
}
```

### What Requires Priority (Rule 117.1)

| Action | Requires Priority | Uses Stack | Timing Restriction |
|--------|------------------|------------|-------------------|
| Cast instant/flash | Yes | Yes | Any time with priority |
| Cast other spell | Yes | Yes | Main phase, empty stack |
| Activate ability | Yes | Yes | Any time with priority |
| Activate mana ability | No | No | During mana payment too |
| Play a land | Yes (special) | No | Main phase, empty stack, once/turn |
| Turn face-up (morph) | No (special) | No | Any time with priority |
| Suspend a card | No (special) | No | When you could cast it |
| Foretell a card | No (special) | No | During your turn |
| Pay companion cost | No (special) | No | Any time with priority, once/game |

```java
/**
 * Special actions that don't use the stack.
 *
 * @mtg.rule 116 Special Actions
 */
enum SpecialActionType {
    PLAY_LAND,           // 116.2a: Main phase, empty stack, once per turn
    TURN_FACE_UP,        // 116.2b: Morph/manifest
    SUSPEND,             // 116.2f: From hand when you could cast it
    FORETELL,            // 116.2h: During your turn
    COMPANION,           // 116.2g: Pay {3} once per game
    PLOT                 // 116.2k: During your turn
}
```

---

## Turn-Based Actions (Rule 703)

Turn-based actions happen automatically and don't use the stack. They are **always processed first** when a step/phase begins (703.3).

### Complete List (Rule 703.4)

| Rule | When | Action |
|------|------|--------|
| 703.4a | Untap step begins | Phasing (phase in/out) |
| 703.4b | Untap step begins | Day/Night check |
| 703.4c | Untap step begins | Active player untaps permanents |
| 703.4d | Draw step begins | Active player draws a card |
| 703.4e | Precombat main begins | Archenemy sets scheme in motion |
| 703.4f | Precombat main begins | Place lore counter on Sagas |
| 703.4g | Precombat main begins | Roll to visit Attractions |
| 703.4h | Beginning of combat | Multiplayer: choose defending player |
| 703.4i | Declare attackers begins | Active player declares attackers |
| 703.4j | Declare blockers begins | Defending player declares blockers |
| 703.4k | Combat damage step | Announce damage assignment (APNAP) |
| 703.4m | Combat damage step | Deal combat damage simultaneously |
| 703.4n | Cleanup step begins | Discard to maximum hand size |
| 703.4p | Cleanup step begins | Remove damage, end "until end of turn" |
| 703.4q | Each step/phase ends | Empty mana pools |

```java
/**
 * Turn-based action registry.
 *
 * @mtg.rule 703 Turn-Based Actions
 */
interface TurnBasedActionRegistry {
    /** Get actions for a specific timing */
    List<TurnBasedAction> getActions(TurnBasedTiming timing);

    /** Execute all actions for a timing */
    void executeActions(TurnBasedTiming timing, GameState state);
}

enum TurnBasedTiming {
    UNTAP_STEP_PHASING,
    UNTAP_STEP_DAY_NIGHT,
    UNTAP_STEP_UNTAP,
    DRAW_STEP_DRAW,
    PRECOMBAT_MAIN_SCHEME,
    PRECOMBAT_MAIN_SAGA,
    PRECOMBAT_MAIN_ATTRACTIONS,
    BEGINNING_OF_COMBAT_CHOOSE_DEFENDER,
    DECLARE_ATTACKERS,
    DECLARE_BLOCKERS,
    COMBAT_DAMAGE_ASSIGN,
    COMBAT_DAMAGE_DEAL,
    CLEANUP_DISCARD,
    CLEANUP_REMOVE_DAMAGE,
    STEP_END_EMPTY_MANA
}
```

---

## Extra Turns, Phases, Steps (Rules 500.7-500.10)

### Extra Turns (Rule 500.7)

```java
/**
 * Extra turn queue with APNAP ordering.
 *
 * @mtg.rule 500.7 Extra Turns
 */
class ExtraTurnQueue {
    private final Deque<ExtraTurn> queue = new ArrayDeque<>();

    /**
     * Add an extra turn. Multiple extra turns are taken in reverse order
     * of creation. If multiple players get extra turns simultaneously,
     * they're added in APNAP order, most recent first.
     */
    public void addExtraTurn(PlayerId player, ExtraTurnPosition position) {
        // Most recently created turn happens first
        queue.addFirst(new ExtraTurn(player, position));
    }

    /**
     * Add extra turns for multiple players simultaneously (APNAP order).
     * Most recently created (last in APNAP) happens first.
     */
    public void addExtraTurns(List<PlayerId> players, APNAPOrder apnap, GameState state) {
        var ordered = apnap.getOrder(state);
        // Reverse so most recent (last in APNAP) is first in queue
        for (int i = ordered.size() - 1; i >= 0; i--) {
            if (players.contains(ordered.get(i))) {
                queue.addFirst(new ExtraTurn(ordered.get(i), ExtraTurnPosition.NEXT));
            }
        }
    }

    public Optional<ExtraTurn> pollNext() {
        return Optional.ofNullable(queue.pollFirst());
    }
}

record ExtraTurn(PlayerId player, ExtraTurnPosition position) {}

enum ExtraTurnPosition {
    NEXT,           // After current turn
    AFTER_SPECIFIED // After a specific turn
}
```

### Extra Phases (Rule 500.8)

```java
/**
 * Extra phase inserted into turn.
 *
 * @mtg.rule 500.8 Extra Phases
 */
class ExtraPhaseQueue {
    private final Map<Phase, Deque<Phase>> extraPhases = new HashMap<>();

    /**
     * Add an extra phase after a specified phase.
     * Most recently created occurs first.
     */
    public void addExtraPhase(Phase extraPhase, Phase afterPhase) {
        extraPhases.computeIfAbsent(afterPhase, k -> new ArrayDeque<>())
            .addFirst(extraPhase);
    }

    public List<Phase> getExtraPhasesAfter(Phase phase) {
        var extras = extraPhases.get(phase);
        return extras != null ? new ArrayList<>(extras) : List.of();
    }
}
```

### Extra Steps (Rule 500.9)

```java
/**
 * Extra step inserted into phase.
 *
 * @mtg.rule 500.9 Extra Steps
 * @mtg.rule 500.10 Extra Steps Creating Phases
 */
class ExtraStepQueue {
    private final Map<Step, Deque<Step>> extraStepsAfter = new HashMap<>();
    private final Map<Step, Deque<Step>> extraStepsBefore = new HashMap<>();

    /**
     * Add an extra step after a specified step.
     */
    public void addExtraStepAfter(Step extraStep, Step afterStep) {
        extraStepsAfter.computeIfAbsent(afterStep, k -> new ArrayDeque<>())
            .addFirst(extraStep);
    }

    /**
     * Add an extra step before a specified step.
     */
    public void addExtraStepBefore(Step extraStep, Step beforeStep) {
        extraStepsBefore.computeIfAbsent(beforeStep, k -> new ArrayDeque<>())
            .addFirst(extraStep);
    }
}
```

### Skipping (Rule 500.11)

```java
/**
 * Skipping phases, steps, or turns.
 *
 * @mtg.rule 500.11 Skipping
 */
class SkipTracker {
    private final Set<Phase> skippedPhases = new HashSet<>();
    private final Set<Step> skippedSteps = new HashSet<>();
    private boolean skipNextTurn = false;

    /**
     * When something is skipped:
     * - Turn-based actions don't happen
     * - No priority is given
     * - "At beginning of X" triggers don't trigger
     * - "Until end of X" effects still end (614.10)
     */
    public boolean isSkipped(Phase phase) {
        return skippedPhases.contains(phase);
    }

    public boolean isSkipped(Step step) {
        return skippedSteps.contains(step);
    }
}
```

---

## Ending the Turn Early (Rule 723)

Effects like Sundial of the Infinite can end the turn prematurely:

```
┌───────────────────────────────────────────────────────────────┐
│                END THE TURN (Rule 723.1)                      │
│                                                               │
│  1. Exile every object on the stack (spells, abilities)       │
│     │                                                         │
│     ▼                                                         │
│  2. Cease all pending triggered abilities                     │
│     │                                                         │
│     ▼                                                         │
│  3. Check state-based actions (NO PRIORITY GIVEN)             │
│     │                                                         │
│     ▼                                                         │
│  4. Skip directly to cleanup step                             │
│     │                                                         │
│     ▼                                                         │
│  5. "At beginning of end step" triggers don't trigger         │
│     │                                                         │
│     ▼                                                         │
│  6. If SBAs or triggers during cleanup, another cleanup       │
└───────────────────────────────────────────────────────────────┘
```

```java
/**
 * End the turn effect implementation.
 *
 * @mtg.rule 723 Ending Turns and Phases
 */
class EndTurnEffect {

    public void execute(GameState state, TurnTracker turnTracker) {
        // 723.1a: Exile everything on the stack
        while (!state.stack().isEmpty()) {
            var object = state.stack().pop();
            state.exile(object);
        }

        // 723.1b: Cease all pending triggers
        state.triggerQueue().clear();

        // 723.1c: Check SBAs (no priority given)
        state.sbaEngine().checkAndApply(state);

        // 723.1d-e: Skip to cleanup (end step triggers don't fire)
        turnTracker.skipToCleanup();
    }
}
```

---

## Duration Tracking (Rules 500.4, 500.5, 514.2)

Effects have different durations that must be tracked:

```java
/**
 * Tracks effect durations and handles expiration.
 *
 * @mtg.rule 500.4 "Until [step/phase]" effects
 * @mtg.rule 500.5 "Until end of [step/phase]" effects
 * @mtg.rule 514.2 "Until end of turn" effects
 */
class DurationTracker {
    private final Multimap<DurationEnd, ContinuousEffect> effects = HashMultimap.create();

    /**
     * 500.4: "Until [step/phase]" effects expire AS that step/phase BEGINS.
     */
    public void expireUntilStep(Step step) {
        var key = DurationEnd.untilStep(step.type());
        removeAndEnd(key);
    }

    /**
     * 500.5: "Until end of [step/phase]" effects expire WHEN step/phase ENDS.
     */
    public void expireUntilEndOfStep(Step step) {
        var key = DurationEnd.untilEndOfStep(step.type());
        removeAndEnd(key);
    }

    /**
     * 500.5a: "Until end of combat" effects expire at end of combat PHASE,
     * NOT at beginning of end of combat step.
     */
    public void expireUntilEndOfCombat() {
        removeAndEnd(DurationEnd.UNTIL_END_OF_COMBAT);
    }

    /**
     * 514.2: "Until end of turn" and "this turn" effects expire
     * during cleanup step (simultaneously with damage removal).
     */
    public void expireUntilEndOfTurn() {
        removeAndEnd(DurationEnd.UNTIL_END_OF_TURN);
        removeAndEnd(DurationEnd.THIS_TURN);
    }
}

enum DurationEnd {
    UNTIL_END_OF_TURN,
    THIS_TURN,
    UNTIL_END_OF_COMBAT,
    UNTIL_YOUR_NEXT_TURN,
    // ... step/phase specific
}
```

---

## Special Designations

### Monarch (Rule 724)

```java
/**
 * The Monarch designation.
 *
 * @mtg.rule 724 The Monarch
 */
class MonarchTracker {
    private PlayerId monarch;

    /**
     * Inherent triggered abilities:
     * - "At beginning of monarch's end step, draw a card"
     * - "Whenever a creature deals combat damage to monarch,
     *    its controller becomes the monarch"
     */
    public void setMonarch(PlayerId player, TriggerQueue triggers) {
        this.monarch = player;
        // Register inherent triggers
    }

    public Optional<PlayerId> getMonarch() {
        return Optional.ofNullable(monarch);
    }
}
```

### Initiative (Rule 725)

```java
/**
 * The Initiative designation.
 *
 * @mtg.rule 725 The Initiative
 */
class InitiativeTracker {
    private PlayerId hasInitiative;

    /**
     * Inherent triggered abilities:
     * - "At beginning of upkeep, if you have the initiative, venture into Undercity"
     * - "Whenever creature deals combat damage to player with initiative,
     *    its controller takes the initiative"
     * - "Whenever a player takes the initiative, venture into Undercity"
     */
    public void takeInitiative(PlayerId player, TriggerQueue triggers) {
        this.hasInitiative = player;
        // Trigger "takes the initiative" ability
    }
}
```

### Day/Night (Rule 730)

```java
/**
 * Day/Night global designation.
 *
 * @mtg.rule 730 Day and Night
 * @mtg.rule 502.2 Day/Night check during untap
 */
class DayNightTracker {
    private DayNight current = null; // null = neither day nor night yet

    /**
     * 502.2: During untap step, after phasing:
     * - If it's day and previous turn's active player cast no spells → becomes night
     * - If it's night and previous turn's active player cast 2+ spells → becomes day
     */
    public void checkDayNight(GameState state) {
        if (current == null) return; // Not yet initialized

        int spellsCast = state.getSpellsCastLastTurn(state.previousActivePlayer());
        if (current == DayNight.DAY && spellsCast == 0) {
            current = DayNight.NIGHT;
            state.transformDaybound();
        } else if (current == DayNight.NIGHT && spellsCast >= 2) {
            current = DayNight.DAY;
            state.transformNightbound();
        }
    }

    public void becomesDay(GameState state) {
        current = DayNight.DAY;
        state.transformNightbound();
    }

    public void becomesNight(GameState state) {
        current = DayNight.NIGHT;
        state.transformDaybound();
    }
}

enum DayNight { DAY, NIGHT }
```

---

## Game End Conditions (Rule 104)

### Win Conditions (Rule 104.2)

```java
/**
 * Win condition checking.
 *
 * @mtg.rule 104.2 Winning
 */
sealed interface WinCondition {
    /** 104.2a: All opponents have left the game */
    record LastPlayerStanding(PlayerId winner) implements WinCondition {}

    /** 104.2b: An effect states a player wins */
    record EffectWin(PlayerId winner, String effect) implements WinCondition {}

    /** 104.2c: Team with at least one player when all other teams gone (multiplayer) */
    record TeamWin(Team team) implements WinCondition {}
}
```

### Loss Conditions (Rule 104.3)

```java
/**
 * Loss reasons - most are state-based actions.
 *
 * @mtg.rule 104.3 Losing
 */
enum LossReason {
    /** 104.3a: Player concedes */
    CONCESSION,

    /** 104.3b: Life total is 0 or less (SBA 704.5a) */
    ZERO_LIFE,

    /** 104.3c: Drew from empty library (SBA 704.5b) */
    EMPTY_LIBRARY_DRAW,

    /** 104.3d: 10+ poison counters (SBA 704.5c) */
    POISON,

    /** 104.3e: Effect states player loses */
    EFFECT,

    /** 104.3j: 21+ commander damage from same commander (SBA 704.6c) */
    COMMANDER_DAMAGE,

    /** 104.3f: Would win and lose simultaneously */
    WIN_AND_LOSE_SIMULTANEOUS
}
```

### Draw Conditions (Rule 104.4)

```java
/**
 * Draw condition checking.
 *
 * @mtg.rule 104.4 Drawing
 */
sealed interface DrawCondition {
    /** 104.4a: All remaining players lose simultaneously */
    record SimultaneousLoss() implements DrawCondition {}

    /** 104.4b: Mandatory infinite loop with no way to break */
    record InfiniteLoop() implements DrawCondition {}

    /** 104.4c: Effect states the game is a draw */
    record EffectDraw(String effect) implements DrawCondition {}
}
```

### Game Result

```java
/**
 * Final game result.
 *
 * @mtg.rule 104 Ending the Game
 */
sealed interface GameResult {
    record Winner(PlayerId player, WinCondition reason) implements GameResult {}
    record Winners(Set<PlayerId> players, WinCondition reason) implements GameResult {}
    record Draw(DrawCondition reason) implements GameResult {}
    record Restart() implements GameResult {} // Karn Liberated (Rule 726)
}
```

---

## Multiplayer Specifics

### Player Leaving (Rule 800.4)

```java
/**
 * Handle player leaving the game.
 *
 * @mtg.rule 800.4 Player Leaving
 */
class PlayerLeavingHandler {

    public void handlePlayerLeaving(PlayerId player, GameState state) {
        // 800.4a: All objects owned by player leave the game
        state.allZones().stream()
            .flatMap(Zone::objects)
            .filter(o -> o.owner().equals(player))
            .forEach(state::removeFromGame);

        // 800.4a: Control effects end
        state.endControlEffects(player);

        // 800.4a: Remaining controlled objects are exiled
        state.battlefield().controlledBy(player)
            .forEach(state::exile);

        // 800.4j: If leaving during their turn, turn continues
        // but with no active player for priority purposes
        if (state.activePlayer().equals(player)) {
            state.setActivePlayerLeft(true);
        }

        // 800.4k: Player's future turns don't happen
        state.turnState().removePlayer(player);
    }
}
```

### Range of Influence (Rule 801)

```java
/**
 * Limited range of influence for large multiplayer games.
 *
 * @mtg.rule 801 Limited Range of Influence
 */
class RangeOfInfluence {
    private final int range; // Usually 1 or 2

    /**
     * Get players within range of a player.
     */
    public Set<PlayerId> getPlayersInRange(PlayerId player, GameState state) {
        var result = new HashSet<PlayerId>();
        result.add(player);

        var current = player;
        for (int i = 0; i < range; i++) {
            current = state.nextPlayerInTurnOrder(current);
            if (current.equals(player)) break;
            result.add(current);
        }

        current = player;
        for (int i = 0; i < range; i++) {
            current = state.previousPlayerInTurnOrder(current);
            if (current.equals(player)) break;
            result.add(current);
        }

        return result;
    }
}
```

---

## Full Implementation

```java
/**
 * Complete TurnTracker implementation.
 *
 * @mtg.rule 500-514 Turn Structure
 * @mtg.rule 117 Timing and Priority
 * @mtg.rule 703 Turn-Based Actions
 * @mtg.rule 704 State-Based Actions
 * @mtg.rule 103 Starting the Game
 * @mtg.rule 104 Ending the Game
 */
class TurnTracker {
    private final TurnState turnState;
    private final PrioritySystem prioritySystem;
    private final SBAEngine sbaEngine;
    private final TriggerQueue triggerQueue;
    private final StackManager stackManager;
    private final PlayerInputHandler inputHandler;
    private final DurationTracker durationTracker;
    private final DesignationTracker designationTracker;
    private final SkipTracker skipTracker;
    private final TurnBasedActionRegistry turnBasedActions;
    private final GameInitializer initializer;
    private final EventBus eventBus;

    public GameResult run(GameState state) {
        // Rule 103: Initialize game
        initializer.initialize(state);

        // Main game loop
        while (!state.isGameOver()) {
            var turn = turnState.nextTurn();

            // 800.4k: Skip turn if player left
            if (!state.hasPlayer(turn.activePlayer())) {
                continue;
            }

            runTurn(turn, state);
        }

        return state.getResult();
    }

    private void runTurn(Turn turn, GameState state) {
        eventBus.post(new TurnStartedEvent(turn));
        state.setActivePlayer(turn.activePlayer());

        for (var phase : turn.phases()) {
            if (skipTracker.isSkipped(phase)) {
                // 500.11: Skipped - but "until end of" effects still expire
                durationTracker.expireUntilEndOfPhase(phase);
                continue;
            }
            runPhase(phase, state);
        }

        eventBus.post(new TurnEndedEvent(turn));
    }

    private void runPhase(Phase phase, GameState state) {
        // 500.4: "Until [phase]" effects expire
        durationTracker.expireUntilPhase(phase);

        eventBus.post(new PhaseStartedEvent(phase));

        for (var step : phase.steps()) {
            if (skipTracker.isSkipped(step)) {
                durationTracker.expireUntilEndOfStep(step);
                continue;
            }

            // Special handling for cleanup step loop
            if (step.type() == StepType.CLEANUP) {
                runCleanupStepLoop((CleanupStep) step, state);
            } else {
                runStep(step, state);
            }
        }

        // 500.5a: "Until end of combat" expires at end of combat PHASE
        if (phase.type() == PhaseType.COMBAT) {
            durationTracker.expireUntilEndOfCombat();
        }

        // 500.5: "Until end of [phase]" effects expire
        durationTracker.expireUntilEndOfPhase(phase);

        eventBus.post(new PhaseEndedEvent(phase));
    }

    private void runStep(Step step, GameState state) {
        // 500.4: "Until [step]" effects expire
        durationTracker.expireUntilStep(step);

        eventBus.post(new StepStartedEvent(step));

        // 703.3: Turn-based actions FIRST (before SBAs, triggers, priority)
        step.performTurnBasedActions(state);

        // Priority round (if this step has priority)
        if (step.hasPriority()) {
            runPriorityRound(state);
        }

        // End actions
        step.performEndActions(state);

        // 500.5: "Until end of [step]" effects expire
        durationTracker.expireUntilEndOfStep(step);

        // 703.4q: Empty mana pools
        state.emptyManaPools();

        eventBus.post(new StepEndedEvent(step));
    }

    private void runCleanupStepLoop(CleanupStep step, GameState state) {
        // 514.3a: Cleanup may loop if SBAs/triggers occur
        boolean firstIteration = true;

        while (true) {
            if (!firstIteration) {
                eventBus.post(new StepStartedEvent(step));
            }
            firstIteration = false;

            // 514.1, 514.2: Turn-based actions
            step.performTurnBasedActions(state);

            // 514.3a: Check if SBAs or triggers require priority
            boolean sbasNeeded = sbaEngine.wouldPerformActions(state);
            boolean triggersWaiting = triggerQueue.hasWaitingTriggers();

            if (sbasNeeded || triggersWaiting) {
                // Give priority, then loop to new cleanup step
                runPriorityRound(state);
                eventBus.post(new StepEndedEvent(step));
                continue;
            }

            // Normal exit
            break;
        }

        // 514.2: "Until end of turn" effects expire
        durationTracker.expireUntilEndOfTurn();
        state.emptyManaPools();
        eventBus.post(new StepEndedEvent(step));
    }

    private void runPriorityRound(GameState state) {
        while (true) {
            // 117.5: Stabilize game state
            stabilizeGameState(state);

            // Check for game end during SBAs
            if (state.isGameOver()) {
                return;
            }

            // Exit condition: stack empty and all passed
            if (stackManager.isEmpty() && prioritySystem.allPassed()) {
                break;
            }

            // Resolve top of stack if all passed
            if (prioritySystem.allPassed()) {
                stackManager.resolveTop(state);
                prioritySystem.reset();
                continue;
            }

            // Wait for player action
            var action = inputHandler.waitForAction(prioritySystem.currentPriorityHolder());

            if (action.isPass()) {
                // 117.3d: Announce mana in pool, pass to next
                prioritySystem.pass(action.player());
            } else {
                action.execute(state);
                // 117.3c: Actor receives priority
                prioritySystem.reset();
            }
        }
    }

    private void stabilizeGameState(GameState state) {
        while (true) {
            // SBA loop (117.5 steps 1-2)
            boolean sbasPerformed;
            do {
                sbasPerformed = sbaEngine.checkAndApply(state);

                // Check game end after each SBA round
                if (state.isGameOver()) return;
            } while (sbasPerformed);

            // Queue triggers (117.5 step 3)
            boolean triggersQueued = triggerQueue.flushToStack(stackManager, state);

            // Exit if stable (117.5 step 4)
            if (!triggersQueued) {
                break;
            }
        }
    }

    /**
     * End the turn early (Sundial of the Infinite, etc.)
     *
     * @mtg.rule 723 Ending Turns and Phases
     */
    public void endTurnEarly(GameState state) {
        // 723.1a: Exile stack
        while (!stackManager.isEmpty()) {
            state.exile(stackManager.pop());
        }

        // 723.1b: Clear pending triggers
        triggerQueue.clear();

        // 723.1c: SBAs (no priority)
        while (sbaEngine.checkAndApply(state)) {}

        // 723.1d: Skip to cleanup
        skipTracker.skipRemainingSteps();
    }
}
```

---

## Related Systems

- [Stack System](stack-system.md) - Spells and abilities resolve during priority
- [State-Based Actions](state-based-actions.md) - Checked before priority (Rule 704)
- [Combat System](combat-system.md) - Combat phase details (Rules 506-511)
- [Event System](event-system.md) - Turn/phase/step events
- [Action System](action-system.md) - Player actions during priority
