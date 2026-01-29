# State-Based Actions

State-based actions (SBAs) are automatic game actions checked whenever a player would receive priority.

## Relevant Rules

- **Rule 704**: State-Based Actions
- **Rule 117.5**: SBA timing with priority

## Overview

State-based actions ensure the game state remains consistent:

```
┌───────────────────────────────────────────────────────────────┐
│                  STATE-BASED ACTION CYCLE                     │
│                                                               │
│  Whenever a player would receive priority:                    │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ 1. Check all SBAs                                       │  │
│  │ 2. Apply ALL applicable SBAs simultaneously             │  │
│  │ 3. If any applied → Repeat from step 1                  │  │
│  │ 4. No SBAs applied → Continue to triggers/priority      │  │
│  └─────────────────────────────────────────────────────────┘  │
│                                                               │
│  SBAs don't trigger during spell/ability resolution (704.4)   │
└───────────────────────────────────────────────────────────────┘
```

## Who Is Responsible?

```
┌───────────────────────────────────────────────────────────────┐
│                    SBA ORCHESTRATION                          │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                     GameLoop                            │  │
│  │        (Calls SBA check before granting priority)       │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│                              ▼                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                    SBAEngine                            │  │
│  │        (Collects applicable SBAs, applies them)         │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│                              ▼                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                GameEventProcessor                       │  │
│  │     (Executes state changes with replacement effects)   │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│                              ▼                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                     EventBus                            │  │
│  │               (Notifies of results)                     │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

### How SBAs Are Checked

```
┌───────────────────────────────────────────────────────────────┐
│              HOW ARE SBAs CHECKED AND APPLIED?                │
│                                                               │
│  1. GameLoop calls sbaEngine.checkAndApply()                  │
│     │                                                         │
│     ▼                                                         │
│  2. SBAEngine iterates through registered SBA checkers        │
│     │                                                         │
│     ▼                                                         │
│  3. Each checker examines GameState for violations            │
│     (uses LayerSystem for calculated characteristics)         │
│     │                                                         │
│     ▼                                                         │
│  4. All applicable SBAs collected (not applied yet)           │
│     │                                                         │
│     ▼                                                         │
│  5. SBAEngine calls GameEventProcessor for each action       │
│     (destroy, putInGraveyard, exile, etc.)                    │
│     │                                                         │
│     ▼                                                         │
│  6. GameEventProcessor applies replacement effects           │
│     ("If ~ would die, exile it instead")                      │
│     │                                                         │
│     ▼                                                         │
│  7. GameEventProcessor posts events → triggers detected      │
│     │                                                         │
│     ▼                                                         │
│  8. If any SBAs applied → repeat from step 1                  │
│     │                                                         │
│     ▼                                                         │
│  9. No SBAs applied → return to GameLoop                      │
└───────────────────────────────────────────────────────────────┘
```

### Key Classes

```java
/// Called by GameLoop before granting priority.
class SBAEngine {
    private final List<SBAChecker> checkers;
    private final GameEventProcessor actionProcessor;
    private final LayerSystem layerSystem;

    /// Run SBA loop until no more apply.
    public void checkAndApply(GameState state) {
        boolean anyApplied;
        do {
            anyApplied = runSingleCheck(state);
        } while (anyApplied);
    }

    private boolean runSingleCheck(GameState state) {
        var applications = new ArrayList<SBAApplication>();

        // Collect all applicable SBAs
        for (var checker : checkers) {
            applications.addAll(checker.findApplications(state, layerSystem));
        }

        if (applications.isEmpty()) {
            return false;
        }

        // Apply all simultaneously via GameEventProcessor.
        // Each SBA creates a GameEvent that goes through the full pipeline:
        // replacement effects → resolution → trigger detection → notification
        var events = applications.stream()
            .map(SBAApplication::createEvent)
            .toList();
        actionProcessor.processBatch(events);

        return true;
    }
}

/// Each SBA type has a checker.
interface SBAChecker {
    List<SBAApplication> findApplications(GameState state, LayerSystem layers);
}

/// Example: Zero toughness checker (Rule 704.5f).
class ZeroToughnessChecker implements SBAChecker {
    @Override
    public List<SBAApplication> findApplications(GameState state, LayerSystem layers) {
        return state.battlefield().creatures().stream()
            .filter(c -> layers.getToughness(c.id(), state) <= 0)
            .map(c -> new SBAApplication(
                SBAType.ZERO_TOUGHNESS,
                // Creates DiesEvent with StateBasedAction cause
                () -> new DiesEvent(c, new DiesEvent.DeathCause.StateBasedAction())
            ))
            .toList();
    }
}
```

### Integration with Other Systems

| System                | Role with SBAs                                      |
|-----------------------|-----------------------------------------------------|
| GameLoop              | Calls SBAEngine.checkAndApply() before priority     |
| SBAEngine             | Coordinates SBA checking loop                       |
| LayerSystem           | Provides calculated P/T, types for SBA checks       |
| GameEventProcessor   | Executes the actual state changes (with replacement)|
| ReplacementEffectReg. | Modifies SBA results ("dies" → "exile instead")     |
| TriggerRegistry       | Detects triggers from SBA results                   |
| LastKnownInfo         | Captured before SBAs for trigger references         |

## SBA Categories

### Player SBAs (Rule 704.5a-c)

| Rule | Condition | Action |
|------|-----------|--------|
| 704.5a | Life ≤ 0 | Player loses |
| 704.5b | Drew from empty library since last SBA check | Player loses |
| 704.5c | Poison counters ≥ 10 | Player loses |

```java
interface PlayerSBA {
    /** Check life total */
    record ZeroLife() implements PlayerSBA {
        boolean applies(Player player, GameState state) {
            return player.lifeTotal() <= 0;
        }
        void apply(Player player, GameState state) {
            state.playerLoses(player.id(), LossReason.ZERO_LIFE);
        }
    }

    /** Check for draw from empty library */
    record DrewFromEmpty() implements PlayerSBA {
        boolean applies(Player player, GameState state) {
            return state.drewFromEmptyLibrary(player.id());
        }
        void apply(Player player, GameState state) {
            state.playerLoses(player.id(), LossReason.DREW_FROM_EMPTY_LIBRARY);
        }
    }

    /** Check poison counters */
    record PoisonDeath() implements PlayerSBA {
        boolean applies(Player player, GameState state) {
            return player.poisonCounters() >= 10;
        }
        void apply(Player player, GameState state) {
            state.playerLoses(player.id(), LossReason.TEN_POISON_COUNTERS);
        }
    }
}
```

### Creature SBAs (Rule 704.5d-h)

| Rule | Condition | Action |
|------|-----------|--------|
| 704.5d | Token not on battlefield | Ceases to exist |
| 704.5e | Copy not on stack/battlefield | Ceases to exist |
| 704.5f | Creature with toughness ≤ 0 | Put in graveyard |
| 704.5g | Creature with lethal damage | Destroyed |
| 704.5h | Creature with deathtouch damage | Destroyed |

```java
interface CreatureSBA {
    /** Creature with zero or less toughness */
    record ZeroToughness() implements CreatureSBA {
        boolean applies(Permanent creature, GameState state) {
            return creature.isCreature()
                && creature.toughness(state).value() <= 0;
        }
        void apply(Permanent creature, GameState state) {
            state.putInGraveyard(creature.id(), Cause.StateBasedAction.ZERO_TOUGHNESS);
        }
    }

    /** Creature with lethal damage */
    record LethalDamage() implements CreatureSBA {
        boolean applies(Permanent creature, GameState state) {
            if (!creature.isCreature()) return false;
            int toughness = creature.toughness(state).value();
            int damage = creature.markedDamage();
            return damage >= toughness && toughness > 0;
        }
        void apply(Permanent creature, GameState state) {
            state.destroy(creature.id(), Cause.StateBasedAction.LETHAL_DAMAGE);
        }
    }

    /** Creature dealt damage by deathtouch source */
    record DeathtouchDamage() implements CreatureSBA {
        boolean applies(Permanent creature, GameState state) {
            return creature.isCreature()
                && creature.hasBeenDealtDeathtouchDamage();
        }
        void apply(Permanent creature, GameState state) {
            state.destroy(creature.id(), Cause.StateBasedAction.DEATHTOUCH);
        }
    }
}
```

### Planeswalker/Battle SBAs (Rule 704.5i-j, 704.5v-x)

| Rule | Condition | Action |
|------|-----------|--------|
| 704.5i | Planeswalker with loyalty ≤ 0 | Put in graveyard |
| 704.5j | Multiple planeswalkers same type, same controller | Controller chooses one, others to graveyard |
| 704.5v | Battle with defense ≤ 0 | Put in graveyard |
| 704.5w | Siege with no opponent as protector | Controller chooses new protector |
| 704.5x | Siege defeated by its controller | Exile, then cast for free |

```java
interface PlaneswalkerSBA {
    record ZeroLoyalty() implements PlaneswalkerSBA {
        boolean applies(Permanent pw, GameState state) {
            return pw.isPlaneswalker() && pw.loyalty() <= 0;
        }
        void apply(Permanent pw, GameState state) {
            state.putInGraveyard(pw.id(), Cause.StateBasedAction.ZERO_LOYALTY);
        }
    }
}
```

### Legend Rule (Rule 704.5j)

```java
record LegendRule() implements SBA {
    boolean applies(GameState state) {
        return state.battlefield().permanents().stream()
            .filter(Permanent::isLegendary)
            .collect(groupingBy(p -> Pair.of(p.controller(), p.name())))
            .values().stream()
            .anyMatch(list -> list.size() > 1);
    }

    void apply(GameState state) {
        var legendsByControllerAndName = state.battlefield().permanents().stream()
            .filter(Permanent::isLegendary)
            .collect(groupingBy(p -> Pair.of(p.controller(), p.name())));

        for (var entry : legendsByControllerAndName.entrySet()) {
            var legends = entry.getValue();
            if (legends.size() > 1) {
                var controller = entry.getKey().left();
                // Controller chooses one to keep
                var chosen = state.playerChooses(controller, legends, "Choose a legendary permanent to keep");
                legends.stream()
                    .filter(l -> !l.equals(chosen))
                    .forEach(l -> state.putInGraveyard(l.id(), Cause.StateBasedAction.LEGEND_RULE));
            }
        }
    }
}
```

### Attachment SBAs (Rule 704.5m-p)

| Rule | Condition | Action |
|------|-----------|--------|
| 704.5m | Aura attached to illegal permanent | Put in graveyard |
| 704.5n | Aura not attached and not on stack | Put in graveyard |
| 704.5o | Equipment attached to illegal permanent | Unattach |
| 704.5p | Fortification attached to illegal permanent | Unattach |

```java
interface AttachmentSBA {
    record IllegalAuraAttachment() implements AttachmentSBA {
        boolean applies(Permanent aura, GameState state) {
            if (!aura.isAura()) return false;
            var attached = aura.attachedTo();
            if (attached.isEmpty()) return true;  // 704.5n
            var target = state.findObject(attached.get());
            return target.isEmpty() || !aura.canEnchant(target.get(), state);
        }
        void apply(Permanent aura, GameState state) {
            state.putInGraveyard(aura.id(), Cause.StateBasedAction.ILLEGAL_ATTACHMENT);
        }
    }

    record IllegalEquipmentAttachment() implements AttachmentSBA {
        boolean applies(Permanent equipment, GameState state) {
            if (!equipment.isEquipment()) return false;
            var attached = equipment.attachedTo();
            if (attached.isEmpty()) return false;  // Unattached equipment is fine
            var target = state.findObject(attached.get());
            return target.isEmpty() || !equipment.canBeAttachedTo(target.get(), state);
        }
        void apply(Permanent equipment, GameState state) {
            state.unattach(equipment.id());
        }
    }
}
```

### Counter SBAs (Rule 704.5q-r)

| Rule | Condition | Action |
|------|-----------|--------|
| 704.5q | +1/+1 and -1/-1 counters on same permanent | Remove pairs |
| 704.5r | Permanent with 0 or less counters of required type | Effect-specific |

```java
record CounterCancellation() implements SBA {
    boolean applies(Permanent permanent, GameState state) {
        return permanent.counters().count(CounterType.PLUS_ONE_PLUS_ONE) > 0
            && permanent.counters().count(CounterType.MINUS_ONE_MINUS_ONE) > 0;
    }

    void apply(Permanent permanent, GameState state) {
        int plus = permanent.counters().count(CounterType.PLUS_ONE_PLUS_ONE);
        int minus = permanent.counters().count(CounterType.MINUS_ONE_MINUS_ONE);
        var toRemove = Math.min(plus, minus);
        state.removeCounters(permanent.id(), CounterType.PLUS_ONE_PLUS_ONE, toRemove);
        state.removeCounters(permanent.id(), CounterType.MINUS_ONE_MINUS_ONE, toRemove);
    }
}
```

### Saga SBAs (Rule 704.5s)

```java
record SagaCompletion() implements SBA {
    boolean applies(Permanent saga, GameState state) {
        if (!saga.isSaga()) return false;
        int loreCounters = saga.counters().count(CounterType.LORE);
        int finalChapter = saga.finalChapterNumber();
        // Check if final chapter ability has left the stack
        return loreCounters >= finalChapter
            && !state.hasFinalChapterAbilityOnStack(saga.id());
    }

    void apply(Permanent saga, GameState state) {
        state.sacrifice(saga.id(), Cause.StateBasedAction.SAGA_COMPLETED);
    }
}
```

## SBA Engine Implementation

```java
interface StateBasedActionEngine {
    /** Check and apply all SBAs, returns true if any applied */
    boolean check(GameState state);
}

class StateBasedActionEngineImpl implements StateBasedActionEngine {
    private final List<SBA> allSBAs = List.of(
        // Player SBAs
        new ZeroLife(),
        new DrewFromEmpty(),
        new PoisonDeath(),
        // Creature SBAs
        new ZeroToughness(),
        new LethalDamage(),
        new DeathtouchDamage(),
        // Token/Copy SBAs
        new TokenNotOnBattlefield(),
        new CopyNotOnStackOrBattlefield(),
        // Planeswalker SBAs
        new ZeroLoyalty(),
        new PlaneswalkerUniqueness(),
        // Legend Rule
        new LegendRule(),
        // World Rule
        new WorldRule(),
        // Attachment SBAs
        new IllegalAuraAttachment(),
        new IllegalEquipmentAttachment(),
        // Counter SBAs
        new CounterCancellation(),
        // Saga/Class SBAs
        new SagaCompletion(),
        // Battle SBAs
        new ZeroDefense(),
        new SiegeNoProtector(),
        new SiegeDefeatedByController()
    );

    @Override
    public boolean check(GameState state) {
        // Collect all applicable SBAs
        var applicable = new ArrayList<SBAApplication>();

        for (var sba : allSBAs) {
            applicable.addAll(sba.findApplications(state));
        }

        if (applicable.isEmpty()) {
            return false;
        }

        // Apply all simultaneously
        try (var batch = state.eventBus().batch()) {
            for (var application : applicable) {
                application.apply(state);
            }
        }

        return true;
    }
}

interface SBA {
    /** Find all applications of this SBA in current state */
    List<SBAApplication> findApplications(GameState state);
}

record SBAApplication(
    SBA sba,
    Object subject,  // Player, Permanent, etc.
    Runnable action
) {
    void apply(GameState state) {
        action.run();
    }
}
```

## SBA Timing

SBAs are checked:

1. **Before priority** - After turn-based actions, before triggers go on stack
2. **After resolution** - After a spell/ability resolves
3. **After action** - After a player takes an action

SBAs are NOT checked:
- During spell/ability resolution (Rule 704.4)
- During cost payment
- During the untap step

## Multiplayer SBAs (Rule 704.6)

Additional SBAs for multiplayer:

| Condition | Action |
|-----------|--------|
| Player outside range of influence controls permanent owned by player in range | Permanent exiled |
| Player leaves game | Objects they own leave, effects they control end |

## Last Known Information (Rule 704.8)

When multiple SBAs cause creatures to die simultaneously, triggers use last known information from just before the SBAs:

```java
interface SBALastKnownInfo {
    /** Capture state before SBA batch */
    StateSnapshot capturePreSBAState(GameState state);

    /** Get LKI for triggers */
    ObjectSnapshot getLastKnownInfo(ObjectId id, StateSnapshot preSBA);
}
```

## Implementation Notes

### Simultaneity

All SBAs in a check are applied simultaneously (Rule 704.3):

```java
// Correct: Collect all, then apply all
var applicable = collectAllApplicableSBAs(state);
applyAllSimultaneously(applicable, state);

// Incorrect: Apply one by one
for (var sba : sbas) {
    if (sba.applies(state)) {
        sba.apply(state);  // Wrong! Other SBAs might have applied
    }
}
```

### Replacement Effects

SBA results go through GameEventProcessor and can be replaced:

```java
/// "If ~ would die, exile it instead"
class DiesReplacementEffect implements ReplacementEffect {
    private final ObjectId permanentId;

    @Override
    public boolean appliesTo(GameEvent event, GameState state) {
        return event instanceof DiesEvent dies
            && dies.permanent().id().equals(permanentId);
    }

    @Override
    public ReplacementResult replace(GameEvent event, GameState state) {
        var dies = (DiesEvent) event;
        return new ReplacementResult.Modified(
            new ExileEvent(
                dies.permanent().card(),
                ZoneType.BATTLEFIELD,
                dies.permanent().controller(),
                new Cause.StateBasedAction(SBAType.LETHAL_DAMAGE),
                false
            )
        );
    }
}
```

### Triggers from SBAs

SBAs generate `GameEvent`s that go through the GameEventProcessor's trigger detection:

- Creature dying → `DiesEvent` → "When ~ dies" triggers
- Zero toughness → `DiesEvent` → same triggers (creature dies, goes to graveyard)
- Planeswalker with 0 loyalty → `PutIntoGraveyardEvent` → "When ~ is put into a graveyard" triggers
- Player losing → Handled separately (ends game for that player)

These triggers are detected by `TriggerDetector`, added to the `TriggerQueue`, and put on the stack after the SBA loop completes (before priority is granted).

## Related Systems

- [Turn Tracker](turn-tracker.md) - When SBAs are checked
- [Event System](event-system.md) - Events from SBA results
- [Layer System](layer-system.md) - Characteristic calculation for SBA checks
- [Combat System](combat-system.md) - Lethal damage during combat
