# Combat System

The combat system manages the combat phase, including attack/block declarations, damage assignment, and combat-related triggers.

## Orchestration

### Who Is Responsible?

```
┌───────────────────────────────────────────────────────────────┐
│                 COMBAT SYSTEM COMPONENTS                      │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  CombatManager                                          │  │
│  │  • Orchestrates entire combat phase                     │  │
│  │  • Owns CombatState (attackers, blockers)               │  │
│  │  • Coordinates with GameLoop for step transitions       │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│       ┌───────────────────┼───────────────────┐               │
│       ▼                   ▼                   ▼               │
│  ┌─────────────┐  ┌─────────────────┐  ┌─────────────────┐    │
│  │  Attacker   │  │    Blocker      │  │    Damage       │    │
│  │ Declaration │  │  Declaration    │  │  Calculator     │    │
│  │  Handler    │  │   Handler       │  │                 │    │
│  │             │  │                 │  │ Computes &      │    │
│  │ Validates   │  │ Validates       │  │ assigns combat  │    │
│  │ attackers   │  │ blockers        │  │ damage          │    │
│  └─────────────┘  └─────────────────┘  └─────────────────┘    │
│                                               │               │
│                                               ▼               │
│                                       ┌─────────────────┐     │
│                                       │ GameEvent       │     │
│                                       │ Processor       │     │
│                                       │                 │     │
│                                       │ Processes       │     │
│                                       │ damage events   │     │
│                                       └─────────────────┘     │
└───────────────────────────────────────────────────────────────┘
```

| Component | Responsibility | Called By |
|-----------|---------------|-----------|
| `CombatManager` | Owns combat state, orchestrates steps | GameLoop during combat |
| `AttackerDeclarationHandler` | Validates attack legality, restrictions | CombatManager |
| `BlockerDeclarationHandler` | Validates block legality, restrictions | CombatManager |
| `DamageCalculator` | Computes damage assignment, handles trample | CombatManager |
| `RestrictionRegistry` | Tracks attack/block restrictions from effects | Declaration handlers |

### How Is Combat State Managed?

```java
class CombatManager {
    private final CombatState state = new CombatState();
    private final AttackerDeclarationHandler attackHandler;
    private final BlockerDeclarationHandler blockHandler;
    private final DamageCalculator damageCalculator;
    private final GameEventProcessor processor;

    /** Called at start of combat phase */
    void beginCombat(GameState gameState) {
        state.reset();
        // Beginning of combat triggers handled by GameLoop
    }

    /** Called during Declare Attackers step */
    AttackDeclarationResult declareAttackers(
            PlayerId attacker,
            List<AttackerDeclaration> declarations,
            GameState gameState) {

        // Validate each attacker
        for (var decl : declarations) {
            var result = attackHandler.validate(decl, gameState);
            if (!result.isLegal()) {
                return AttackDeclarationResult.illegal(result.reason());
            }
        }

        // Check restrictions are satisfied
        var restrictionCheck = attackHandler.checkRestrictions(declarations, gameState);
        if (!restrictionCheck.isSatisfied()) {
            return AttackDeclarationResult.illegal(restrictionCheck.reason());
        }

        // Apply declarations
        for (var decl : declarations) {
            state.addAttacker(decl.creatureId(), decl.target());

            // Tap unless vigilance (through processor for replacement effects)
            if (!gameState.hasAbility(decl.creatureId(), Vigilance.class)) {
                processor.process(new TapEvent(decl.creatureId(), Cause.ATTACK));
            }

            // Fire "attacks" trigger
            processor.process(new AttackerDeclaredEvent(decl.creatureId(), decl.target()));
        }

        return AttackDeclarationResult.success();
    }

    /** Called during Combat Damage step */
    void assignAndDealDamage(GameState gameState) {
        // Compute damage assignments
        var assignments = damageCalculator.compute(state, gameState);

        // Deal all damage simultaneously through processor
        for (var assignment : assignments) {
            processor.process(new DamageEvent(
                assignment.source(),
                assignment.target(),
                assignment.amount(),
                true  // isCombatDamage
            ));
        }
    }
}
```

### Where Do Attack/Block Restrictions Come From?

Restrictions come from **static abilities** and are tracked in registries:

```
┌───────────────────────────────────────────────────────────────┐
│          RESTRICTION REGISTRATION                             │
│                                                               │
│  Permanent enters with restriction ability                    │
│  (e.g., "Creatures can't attack you unless their              │
│         controller pays {2}")                                 │
│           │                                                   │
│           ▼                                                   │
│  StaticAbilityScanner.scanAndRegister(permanent)              │
│           │                                                   │
│           ├── AttackRestriction? → AttackRestrictionRegistry  │
│           │                                                   │
│           ├── BlockRestriction? → BlockRestrictionRegistry    │
│           │                                                   │
│           └── AttackCost? → AttackCostRegistry                │
│                                                               │
│  ─────────────────────────────────────────────────────────    │
│                                                               │
│  When declaring attackers:                                    │
│           │                                                   │
│           ▼                                                   │
│  AttackerDeclarationHandler.validate(creature, target)        │
│           │                                                   │
│           ▼                                                   │
│  For each AttackRestriction in registry:                      │
│           │                                                   │
│           └── restriction.canAttack(creature, target)?        │
│               NO → Attack is illegal                          │
└───────────────────────────────────────────────────────────────┘
```

```java
class AttackRestrictionRegistry {
    private final List<RegisteredRestriction> restrictions = new ArrayList<>();

    /** Check if creature can legally attack target */
    boolean canAttack(ObjectId creature, AttackTarget target, GameState state) {
        return restrictions.stream()
            .filter(r -> state.exists(r.source()))  // Source still on battlefield
            .allMatch(r -> r.restriction().canAttack(creature, target, state));
    }
}
```

### Integration with Other Systems

| System | Integration Point | Description |
|--------|------------------|-------------|
| **Game Loop** | Phase transitions | GameLoop calls CombatManager for each step |
| **Action Processing** | Damage events | All damage goes through GameEventProcessor |
| **Layer System** | P/T queries | DamageCalculator uses calculated P/T |
| **Ability System** | Keyword checks | Vigilance, flying, trample affect combat |
| **State-Based Actions** | Lethal damage | SBAs check damage after combat damage step |

## Relevant Rules

- **Rule 506**: Combat Phase
- **Rule 507**: Beginning of Combat Step
- **Rule 508**: Declare Attackers Step
- **Rule 509**: Declare Blockers Step
- **Rule 510**: Combat Damage Step
- **Rule 511**: End of Combat Step
- **Rule 702**: Keyword abilities (many combat-related)

## Combat Phase Overview

```
┌───────────────────────────────────────────────────────────────┐
│                       COMBAT PHASE                            │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ BEGINNING OF COMBAT STEP                                │  │
│  │ • "At beginning of combat" triggers                     │  │
│  │ • Priority round                                        │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           ↓                                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ DECLARE ATTACKERS STEP                                  │  │
│  │ • Active player declares attackers                      │  │
│  │ • Pay attack costs (if any)                             │  │
│  │ • Attackers become tapped (unless vigilance)            │  │
│  │ • "Whenever ~ attacks" triggers                         │  │
│  │ • Priority round                                        │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           ↓                                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ DECLARE BLOCKERS STEP                                   │  │
│  │ • Defending player declares blockers                    │  │
│  │ • Check blocking restrictions/requirements              │  │
│  │ • Attacker orders blockers (for damage assignment)      │  │
│  │ • "Whenever ~ blocks" triggers                          │  │
│  │ • Priority round                                        │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           ↓                                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ COMBAT DAMAGE STEP                                      │  │
│  │ • Assign damage (blocked/blocking creatures)            │  │
│  │ • All damage dealt simultaneously                       │  │
│  │ • (First strike: two damage steps)                      │  │
│  │ • Priority round                                        │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           ↓                                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │ END OF COMBAT STEP                                      │  │
│  │ • "At end of combat" triggers                           │  │
│  │ • Remove creatures from combat                          │  │
│  │ • Priority round                                        │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

## Combat State

```java
interface CombatState {
    /** All declared attackers */
    List<Attacker> attackers();

    /** All declared blockers */
    List<Blocker> blockers();

    /** Get attacker for a creature */
    Optional<Attacker> getAttacker(ObjectId creatureId);

    /** Get blocker for a creature */
    Optional<Blocker> getBlocker(ObjectId creatureId);

    /** Check if a creature is attacking */
    boolean isAttacking(ObjectId creatureId);

    /** Check if a creature is blocking */
    boolean isBlocking(ObjectId creatureId);

    /** Creatures removed from combat this turn */
    Set<ObjectId> removedFromCombat();
}

record Attacker(
    ObjectId creatureId,
    AttackTarget target,
    /** Blockers in damage assignment order */
    List<ObjectId> blockers,
    /** Whether blocked (stays true even if blockers removed) */
    boolean blocked
) {}

record Blocker(
    ObjectId creatureId,
    /** Attackers this creature is blocking */
    List<ObjectId> blocking
) {}

sealed interface AttackTarget {
    record Player(PlayerId playerId) implements AttackTarget {}
    record Planeswalker(ObjectId planeswalker) implements AttackTarget {}
    record Battle(ObjectId battle) implements AttackTarget {}
}
```

## Declare Attackers Step (Rule 508)

### Attack Declaration

```java
interface AttackerDeclaration {
    /** Begin attack declaration */
    AttackDeclarationProcess begin(PlayerId attackingPlayer, GameState state);
}

interface AttackDeclarationProcess {
    /** Creatures that can legally attack */
    List<Permanent> legalAttackers();

    /** Valid targets for each attacker */
    List<AttackTarget> legalTargetsFor(ObjectId creatureId);

    /** Declare an attacker */
    void declareAttacker(ObjectId creatureId, AttackTarget target);

    /** Check attack restrictions */
    AttackValidation validate();

    /** Finalize attack declaration */
    void finalize();
}
```

### Attack Restrictions (Rule 508.1c)

```java
interface AttackRestriction {
    /** Check if creature can attack */
    boolean canAttack(Permanent creature, AttackTarget target, GameState state);

    /** Error message if can't attack */
    String restrictionMessage();
}

// Common restrictions
class SummoningSickness implements AttackRestriction {
    @Override
    public boolean canAttack(Permanent creature, AttackTarget target, GameState state) {
        return !creature.hasSummoningSickness()
            || creature.hasAbility(Haste.class);
    }
}

class DefenderRestriction implements AttackRestriction {
    @Override
    public boolean canAttack(Permanent creature, AttackTarget target, GameState state) {
        return !creature.hasAbility(Defender.class);
    }
}

class TappedRestriction implements AttackRestriction {
    @Override
    public boolean canAttack(Permanent creature, AttackTarget target, GameState state) {
        return !creature.isTapped();
    }
}
```

### Attack Requirements (Rule 508.1d)

```java
interface AttackRequirement {
    /** Check if creature must attack */
    boolean mustAttack(Permanent creature, GameState state);

    /** Specific target creature must attack (if any) */
    Optional<AttackTarget> requiredTarget(Permanent creature, GameState state);
}

// Example: "attacks each combat if able"
class MustAttackEachCombat implements AttackRequirement {
    @Override
    public boolean mustAttack(Permanent creature, GameState state) {
        return true;
    }
}
```

### Attack Costs

```java
interface AttackCost {
    /** Cost to attack with this creature */
    Cost cost(Permanent creature, AttackTarget target, GameState state);
}

// Example: Propaganda - pay {2} to attack
class PropagandaCost implements AttackCost {
    @Override
    public Cost cost(Permanent creature, AttackTarget target, GameState state) {
        if (target instanceof AttackTarget.Player p && p.playerId().equals(controller)) {
            return ManaCost.of("{2}");
        }
        return Cost.NONE;
    }
}
```

## Declare Blockers Step (Rule 509)

### Block Declaration

```java
interface BlockerDeclaration {
    /** Begin block declaration for defending player */
    BlockDeclarationProcess begin(PlayerId defendingPlayer, GameState state);
}

interface BlockDeclarationProcess {
    /** Creatures that can legally block */
    List<Permanent> legalBlockers();

    /** Attackers a creature can legally block */
    List<Attacker> canBlock(ObjectId creatureId);

    /** Declare a blocker */
    void declareBlocker(ObjectId blockerId, ObjectId attackerId);

    /** Check blocking restrictions */
    BlockValidation validate();

    /** Finalize block declaration */
    void finalize();
}
```

### Blocking Restrictions

```java
interface BlockingRestriction {
    /** Check if creature can block attacker */
    boolean canBlock(Permanent blocker, Permanent attacker, GameState state);
}

// Evasion abilities
class FlyingEvasion implements BlockingRestriction {
    @Override
    public boolean canBlock(Permanent blocker, Permanent attacker, GameState state) {
        if (!attacker.hasAbility(Flying.class)) return true;
        return blocker.hasAbility(Flying.class) || blocker.hasAbility(Reach.class);
    }
}

class MenaceRestriction implements BlockingRestriction {
    @Override
    public boolean canBlock(Permanent blocker, Permanent attacker, GameState state) {
        if (!attacker.hasAbility(Menace.class)) return true;
        // Must be blocked by 2+ creatures
        int blockerCount = state.combat().blockers().stream()
            .filter(b -> b.blocking().contains(attacker.id()))
            .count();
        return blockerCount >= 1; // This blocker would be second
    }
}

class UnblockableRestriction implements BlockingRestriction {
    private final Predicate<Permanent> condition;

    @Override
    public boolean canBlock(Permanent blocker, Permanent attacker, GameState state) {
        return !condition.test(attacker);
    }
}
```

### Block Requirements

```java
interface BlockingRequirement {
    /** Check if creature must block */
    boolean mustBlock(Permanent creature, GameState state);

    /** Specific attacker creature must block (if any) */
    Optional<ObjectId> mustBlockAttacker(Permanent creature, GameState state);
}

// Example: "must block if able"
class MustBlockIfAble implements BlockingRequirement {
    @Override
    public boolean mustBlock(Permanent creature, GameState state) {
        return state.combat().attackers().stream()
            .anyMatch(a -> canLegallyBlock(creature, a, state));
    }
}
```

### Blocker Ordering (Rule 509.2)

After blockers are declared, the attacking player orders them for damage assignment:

```java
interface BlockerOrdering {
    /** Order blockers for each attacker */
    void orderBlockers(ObjectId attackerId, List<ObjectId> blockerOrder);
}

// Damage must be assigned to first blocker before second, etc.
```

## Combat Damage Step (Rule 510)

### First Strike/Double Strike

If any creature has first strike or double strike, there are two damage steps:

```java
interface CombatDamageStep {
    /** Check if we need first strike damage step */
    boolean hasFirstStrikeDamage(GameState state);

    /** Get creatures that deal damage in first strike step */
    List<Permanent> firstStrikeDamagers(GameState state);

    /** Get creatures that deal damage in regular step */
    List<Permanent> regularDamagers(GameState state);
}
```

### Damage Assignment (Rule 510.1)

```java
interface DamageAssignment {
    /** Assign damage for all attackers and blockers */
    DamageAssignmentResult assignDamage(CombatState combat, GameState state);
}

record DamageAssignmentResult(
    List<DamageAssignment> assignments
) {}

record DamageAssignment(
    ObjectId source,
    DamageTarget target,
    int amount,
    boolean isCombatDamage
) {}

sealed interface DamageTarget {
    record Creature(ObjectId id) implements DamageTarget {}
    record Player(PlayerId id) implements DamageTarget {}
    record Planeswalker(ObjectId id) implements DamageTarget {}
    record Battle(ObjectId id) implements DamageTarget {}
}
```

### Damage Assignment Order

For blocked attackers:
1. Assign lethal damage to first blocker in order
2. Then may assign to second blocker
3. Continue until all blockers have lethal or damage exhausted

```java
interface DamageAssignmentValidator {
    /** Check if damage assignment is legal */
    boolean isLegal(ObjectId attacker, Map<ObjectId, Integer> damageToBlockers, GameState state);
}

class StandardDamageAssignmentValidator implements DamageAssignmentValidator {
    @Override
    public boolean isLegal(ObjectId attacker, Map<ObjectId, Integer> assignment, GameState state) {
        var blocker = state.combat().getAttacker(attacker).orElseThrow().blockers();

        var runningTotal = 0;
        for (int i = 0; i < blockers.size(); i++) {
            var blockerId = blockers.get(i);
            int assigned = assignment.getOrDefault(blockerId, 0);
            int lethal = lethalDamageFor(blockerId, attacker, state);

            // Can't assign to blocker i+1 until blocker i has lethal
            if (i < blockers.size() - 1 && assigned < lethal) {
                // Check no damage assigned to later blockers
                for (int j = i + 1; j < blockers.size(); j++) {
                    if (assignment.getOrDefault(blockers.get(j), 0) > 0) {
                        return false;
                    }
                }
            }
            runningTotal += assigned;
        }

        // Total assigned can't exceed power
        return runningTotal <= state.getPower(attacker);
    }
}
```

### Trample (Rule 702.19)

Trample allows excess damage to go to defending player:

```java
interface TrampleDamageAssignment {
    /**
     * With trample, only need to assign lethal damage to blockers,
     * rest can go to defending player.
     */
    int minimumDamageToBlockers(ObjectId attacker, GameState state);
}
```

### Deathtouch Interaction

With deathtouch, 1 damage is lethal (Rule 702.2):

```java
int lethalDamageFor(ObjectId blocker, ObjectId attacker, GameState state) {
    var attackerPermanent = state.getPermanent(attacker);
    if (attackerPermanent.hasAbility(Deathtouch.class)) {
        return 1; // Any damage from deathtouch is lethal
    }
    var blockerPermanent = state.getPermanent(blocker);
    return blockerPermanent.toughness() - blockerPermanent.markedDamage();
}
```

## Combat Triggers

```java
// "Whenever ~ attacks"
interface AttacksTrigger extends TriggerCondition {
    @Override
    default boolean matches(Event event, GameState state) {
        return event instanceof AttackerDeclaredEvent attack
            && appliesTo(attack.attacker(), attack.target(), state);
    }

    boolean appliesTo(ObjectId attacker, AttackTarget target, GameState state);
}

// "Whenever ~ blocks or becomes blocked"
interface BlocksTrigger extends TriggerCondition {
    @Override
    default boolean matches(Event event, GameState state) {
        return event instanceof BlockerDeclaredEvent block
            && appliesTo(block.blocker(), block.attacker(), state);
    }
}

// "Whenever ~ deals combat damage to a player"
interface CombatDamageToPlayerTrigger extends TriggerCondition {
    @Override
    default boolean matches(Event event, GameState state) {
        return event instanceof DamageToPlayerEvent damage
            && damage.isCombatDamage()
            && damage.source().equals(this.sourceId);
    }
}
```

## Removing from Combat (Rule 506.4)

```java
interface CombatRemoval {
    /** Remove creature from combat */
    void removeFromCombat(ObjectId creatureId);

    /** Creatures are removed from combat when:
     *  - They leave the battlefield
     *  - They stop being creatures
     *  - A spell/ability removes them
     *  - A regeneration shield is used
     */
}
```

Note: A creature that's "blocked" stays blocked even if all blockers are removed.

## Multiplayer Combat

In multiplayer, attackers can target different players/planeswalkers:

```java
interface MultiplayerCombat {
    /** Which player/planeswalker is being attacked */
    Map<ObjectId, AttackTarget> attackTargets();

    /** Who is the defending player for an attacker */
    PlayerId defendingPlayer(ObjectId attackerId);

    /** All defending players this combat */
    Set<PlayerId> allDefendingPlayers();
}
```

## Implementation Notes

### Combat Step Skipping

If no creatures attack, skip declare blockers and combat damage steps:

```java
boolean shouldSkipBlockersStep(CombatState combat) {
    return combat.attackers().isEmpty();
}
```

### Banding (Rule 702.22)

Banding changes damage assignment rules - the defending player assigns damage to attacking banded creatures:

```java
interface BandingSupport {
    /** Check if creatures are attacking as a band */
    boolean isBand(Set<ObjectId> attackers);

    /** Get band for an attacker */
    Optional<Set<ObjectId>> getBand(ObjectId attacker);

    /** With banding, defending player assigns damage */
    PlayerId whoAssignsDamage(Set<ObjectId> band);
}
```

## Related Systems

- [Turn Tracker](turn-tracker.md) - Combat phase timing
- [Event System](event-system.md) - Combat events and triggers
- [Layer System](layer-system.md) - P/T calculation for damage
- [State-Based Actions](state-based-actions.md) - Lethal damage, deathtouch
