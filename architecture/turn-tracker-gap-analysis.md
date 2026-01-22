Gap Analysis: Architecture Document vs Implementation

1. Game Initialization (Rule 103) — ENTIRELY MISSING

The document describes a GameInitializer class that handles:
- Determining starting player (103.1)
- Setup steps: sideboards, companions, commanders, sticker sheets (103.2)
- Shuffling libraries (103.3)
- Setting starting life totals (103.4)
- Drawing hands and mulligans (103.5)
- Opening hand actions / Leylines (103.6)
- First turn draw step skip for two-player (103.8)

Reality: DefaultTurnTracker.run() just calls turnState.initialize(players.getFirst()) and immediately starts the game loop. There is no GameInitializer, no mulligan process, no life total setup, no library shuffling.

  ---
2. Player Input / Action Handling — ENTIRELY MISSING

The document describes a PlayerInputHandler that:
- Waits for player actions during priority rounds
- Returns PlayerAction instances (cast spell, activate ability, play land, pass)
- Supports the full action table (Rule 117.1): cast instant/flash, cast spell, activate ability, play land, morph, suspend, foretell, companion

Reality: The priority round in DefaultTurnTracker.runPriorityRound() just auto-passes every player. There is no input mechanism. The PlayerAction sealed interface exists but is never used — priority holders are simply passed immediately.

  ---
3. Stack Resolution — STUBBED

The document describes a StackManager that:
- Resolves the top of the stack when all players pass (stackManager.resolveTop(state))
- Integrates with the priority round loop
- Supports exiling stack contents during "end the turn"

Reality: There is a Stack interface in the zone package and gameState.stack() is called, but only isEmpty() is checked. The actual resolution (resolveTop) is marked as a TODO comment. The "if all passed but stack not empty → resolve top"
branch exists but does nothing.

  ---
4. Trigger System — ENTIRELY MISSING

The document describes a TriggerQueue that:
- Collects triggered abilities as they trigger
- Flushes them to the stack in APNAP order (triggerQueue.flushToStack(stackManager, state))
- Integrates with stabilizeGameState() in the SBA/trigger loop
- Has hasWaitingTriggers() for cleanup loop detection
- Clears pending triggers during "end the turn"

Reality: There is a TODO comment in stabilizeGameState() that says // TODO: Process triggers. The trigger system does not exist. The cleanup loop's SBA/trigger detection only checks wouldSBAsApply(), not triggers. The "step started" and "step
ended" events fire, but nothing listens for triggered abilities.

  ---
5. Duration Tracker — ALL METHODS STUBBED

The document describes tracking effects with different durations:
- "Until [step/phase]" effects expire as that step begins
- "Until end of [step/phase]" effects expire when step ends
- "Until end of combat" expires at end of combat phase
- "Until end of turn" expires during cleanup
- "Until your next turn" expires at start of your turn
- Uses a Multimap<DurationEnd, ContinuousEffect> for storage
- Supports DurationEnd enum with various timing values

Reality: DefaultDurationTracker exists but every method is a no-op stub with a comment: "Will be expanded when the continuous effects system is implemented." The DurationEnd enum exists in the public API but is unused. The DefaultTurnTracker
correctly calls all duration methods at the right times, but they do nothing.

  ---
6. Turn-Based Action Implementations — STUBBED

The document lists 15+ turn-based actions (703.4a through 703.4q) with implementations for:
- Phasing (502.1)
- Day/Night check (502.2)
- Untapping permanents (502.3)
- Drawing a card (504.1)
- Saga lore counters (714.3)
- Attraction roll (702.160a)
- Combat steps: declare attackers, declare blockers, assign/deal damage
- Cleanup: discard to hand size, remove damage

Reality: The TurnBasedActionRegistry interface exists and is called by DefaultTurnTracker.executeTurnBasedActionsForStep() with appropriate timing enums. But the actual registry implementation and individual actions are not present in the turn
package. The step classes (UntapStep, DrawStep, DeclareAttackersStep, etc.) all have TODO comments in their performTurnBasedActions() methods.

  ---
7. SBA Implementations — MOSTLY STUBBED

The document describes an SBA engine that performs all state-based actions.

Reality: The SBA checking loop (checkAndApplySBAs()) is correctly implemented. However:
- 22 SBA classes exist in internal/sba/
- Only 3 are registered in TurnModule: ZeroLifeSBA, LethalDamageSBA, ZeroToughnessSBA
- Even these 3 contain only TODO comments — they return false from appliesTo() and do nothing in apply()
- 19 other SBAs exist as empty stubs (always return false)
- No SBA actually checks or modifies game state

  ---
8. Special Designations — ENTIRELY MISSING

The document describes:
- Monarch (Rule 724): MonarchTracker with triggered abilities (draw at end step, combat damage steals monarch)
- Initiative (Rule 725): InitiativeTracker with triggered abilities (venture at upkeep, combat damage steals)
- Day/Night (Rule 730): DayNightTracker with untap step checks, daybound/nightbound transformation

Reality: None of these exist in the codebase. No MonarchTracker, no InitiativeTracker, no DayNightTracker. The turn-based action timings UNTAP_STEP_DAY_NIGHT exist as an enum value passed to the registry, but nothing handles it.

  ---
9. Game End Conditions (Rule 104) — ENTIRELY MISSING

The document describes:
- WinCondition sealed interface with LastPlayerStanding, EffectWin, TeamWin
- LossReason enum (concession, zero life, empty library, poison, effect, commander damage)
- DrawCondition sealed interface (simultaneous loss, infinite loop, effect draw)
- GameResult sealed interface (Winner, Winners, Draw, Restart)
- GameState.getResult() returning the game result

Reality: GameState.isGameOver() is called to check if the game loop should stop, but there is no GameResult, no WinCondition, no LossReason, no DrawCondition. The game just ends when isGameOver() returns true with no result tracking.

  ---
10. Multiplayer Specifics — PARTIALLY MISSING

The document describes:
- Player Leaving (Rule 800.4): PlayerLeavingHandler removing objects, ending control effects, exiling controlled permanents
- Range of Influence (Rule 801): RangeOfInfluence class calculating players within range

Reality:
- TurnState.removePlayer() exists and removes a player from the extra turns deque
- APNAP ordering works for multiplayer
- Turn order progression works
- But there is no PlayerLeavingHandler — no cleanup of owned/controlled objects when a player leaves
- No RangeOfInfluence implementation

  ---
11. Extra Phases and Extra Steps — MISSING

The document describes:
- ExtraPhaseQueue — inserting extra phases after specified phases
- ExtraStepQueue — inserting extra steps before/after specified steps

Reality: Extra turns are implemented (LIFO queue in DefaultTurnState). But there is no mechanism for extra phases or extra steps. The phase list in buildPhases() is fixed: beginning, main, combat, main, ending. No dynamic insertion is
possible.

  ---
12. Special Actions (Rule 116) — DEFINITION ONLY

The document describes:
- SpecialActionType enum: PLAY_LAND, TURN_FACE_UP, SUSPEND, FORETELL, COMPANION, PLOT
- Integration with the priority system

Reality: PlayerAction.SpecialAction record exists in the sealed interface, but there is no SpecialActionType enum and no mechanism to actually execute special actions. Since player input doesn't exist, special actions can never be triggered.

  ---
13. End Turn Implementation — PARTIALLY IMPLEMENTED

The document describes the full "end the turn" effect (Rule 723):
1. Exile everything on the stack
2. Cease all pending triggers
3. Check SBAs (no priority)
4. Skip to cleanup

Reality: endTurnEarly() just sets a boolean flag endTurnRequested = true. The runTurn() method checks this flag and calls runCleanupLoop(). However:
- Stack exiling is not implemented (just skips phases)
- Pending triggers are not cleared (trigger system doesn't exist)
- SBA checking before cleanup is not explicitly done (only done inside cleanup loop)

  ---
14. Mana Pool Emptying — CALLED BUT MAY NOT WORK

The document describes mana pools emptying at each step/phase end (703.4q).

Reality: DefaultTurnTracker calls gameEventProcessor.emptyManaPools(gameState) at the end of phases (not steps). Whether this actually does anything depends on the GameEventProcessor implementation, which is in a different package and mocked
in all tests.

  ---
15. End Step Special Rule (Rule 513.2) — MISSING

The document describes: triggers created during the end step that say "at beginning of end step" should wait until the next turn's end step.

Reality: EndStep.performTurnBasedActions() is empty. There is no mechanism to mark that we're in the end step or to defer triggers created during it.

  ---
Summary of Completeness
┌───────────────────────────────────────────┬──────────┬────────────────────────┐
│                 Component                 │ Document │     Implementation     │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Turn loop structure                       │ Yes      │ Working                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Phase/step orchestration                  │ Yes      │ Working                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Event firing                              │ Yes      │ Working                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ TurnState (turn/player/skips/occurrences) │ Yes      │ Working                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ PrioritySystem (passing/APNAP)            │ Yes      │ Working                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Priority round (auto-pass)                │ Yes      │ Working (no input)     │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ SBA check loop                            │ Yes      │ Working (no real SBAs) │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Game initialization                       │ Yes      │ Missing                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Player input                              │ Yes      │ Missing                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Stack resolution                          │ Yes      │ Stubbed                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Trigger system                            │ Yes      │ Missing                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Duration tracker                          │ Yes      │ Stubbed                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Turn-based actions                        │ Yes      │ Stubbed                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ SBA logic                                 │ Yes      │ Stubbed (22 shells)    │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Designations (monarch/init/day-night)     │ Yes      │ Missing                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Game end conditions                       │ Yes      │ Missing                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Player leaving                            │ Yes      │ Missing                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Range of influence                        │ Yes      │ Missing                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Extra phases/steps                        │ Yes      │ Missing                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ Special actions                           │ Yes      │ Missing                │
├───────────────────────────────────────────┼──────────┼────────────────────────┤
│ End turn effect (full)                    │ Yes      │ Partial                │
└───────────────────────────────────────────┴──────────┴────────────────────────┘