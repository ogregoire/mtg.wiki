# Cost System

The cost system handles all types of costs in MTG: mana costs, additional costs, alternative costs, and other payment mechanisms.

## Relevant Rules

- **Rule 117**: Timing and Priority (costs)
- **Rule 118**: Costs
- **Rule 202**: Mana Cost and Color
- **Rule 601.2f-h**: Determining and paying costs

## Cost Types

```
┌───────────────────────────────────────────────────────────────┐
│                           Cost                                │
│                    (sealed interface)                         │
├───────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                      ManaCost                           │  │
│  │  • {W}, {U}, {B}, {R}, {G} - colored mana               │  │
│  │  • {C} - colorless mana                                 │  │
│  │  • {1}, {2}, etc. - generic mana                        │  │
│  │  • {X} - variable mana                                  │  │
│  │  • {W/U}, {2/W} - hybrid mana                           │  │
│  │  • {W/P} - Phyrexian mana                               │  │
│  │  • {S} - snow mana                                      │  │
│  └─────────────────────────────────────────────────────────┘  │
├───────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                    Non-Mana Costs                       │  │
│  │  • Tap cost ({T})                                       │  │
│  │  • Untap cost ({Q})                                     │  │
│  │  • Life payment                                         │  │
│  │  • Sacrifice                                            │  │
│  │  • Discard                                              │  │
│  │  • Exile                                                │  │
│  │  • Remove counters                                      │  │
│  │  • Pay energy                                           │  │
│  └─────────────────────────────────────────────────────────┘  │
├───────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                   Additional Costs                      │  │
│  │  • Kicker costs                                         │  │
│  │  • Buyback                                              │  │
│  │  • Entwine                                              │  │
│  │  • Escalate                                             │  │
│  │  • Mandatory additional costs (sacrifice, etc.)         │  │
│  └─────────────────────────────────────────────────────────┘  │
├───────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                  Alternative Costs                      │  │
│  │  • Flashback                                            │  │
│  │  • Overload                                             │  │
│  │  • Emerge                                               │  │
│  │  • Evoke                                                │  │
│  │  • "Without paying its mana cost"                       │  │
│  │  • Morph ({3})                                          │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

## Mana Cost Structure

```java
sealed interface ManaCostSymbol {
    /** Mana value contribution */
    int manaValue();
}

record ColoredMana(Color color) implements ManaCostSymbol {
    @Override public int manaValue() { return 1; }
}

record GenericMana(int amount) implements ManaCostSymbol {
    @Override public int manaValue() { return amount; }
}

record ColorlessMana(int amount) implements ManaCostSymbol {
    @Override public int manaValue() { return amount; }
}

record HybridMana(ManaCostSymbol option1, ManaCostSymbol option2) implements ManaCostSymbol {
    @Override public int manaValue() { return Math.max(option1.manaValue(), option2.manaValue()); }
}

record PhyrexianMana(Color color) implements ManaCostSymbol {
    @Override public int manaValue() { return 1; }
    // Can be paid with mana OR 2 life
}

record SnowMana() implements ManaCostSymbol {
    @Override public int manaValue() { return 1; }
    // Must be paid with snow mana
}

record VariableMana(String variable) implements ManaCostSymbol {
    @Override public int manaValue() { return 0; }  // X = 0 unless cast
}
```

### Mana Cost Representation

```java
interface ManaCost extends Cost {
    /** All symbols in this cost */
    List<ManaCostSymbol> symbols();

    /** Calculated mana value */
    int manaValue();

    /** Colors in this cost (for color identity) */
    Colors colors();

    /** Parse from string like "{2}{W}{W}" */
    static ManaCost parse(String cost);
}

class ManaCostImpl implements ManaCost {
    private final List<ManaCostSymbol> symbols;

    @Override
    public int manaValue() {
        return symbols.stream().mapToInt(ManaCostSymbol::manaValue).sum();
    }

    @Override
    public Colors colors() {
        var colors = EnumSet.noneOf(Color.class);
        for (var symbol : symbols) {
            extractColors(symbol, colors);
        }
        return Colors.of(colors);
    }

    private void extractColors(ManaCostSymbol symbol, Set<Color> colors) {
        switch (symbol) {
            case ColoredMana(var c) -> colors.add(c);
            case PhyrexianMana(var c) -> colors.add(c);
            case HybridMana(var a, var b) -> {
                extractColors(a, colors);
                extractColors(b, colors);
            }
            default -> {}
        }
    }
}
```

## Orchestration

### Who Is Responsible?

```
┌───────────────────────────────────────────────────────────────┐
│                   COST SYSTEM COMPONENTS                      │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  SpellCastingProcess (from Stack System)                │  │
│  │  • Orchestrates entire casting sequence (Rule 601.2)    │  │
│  │  • Calls CostCalculator at step 601.2f                  │  │
│  │  • Calls CostPayment at step 601.2h                     │  │
│  └────────────────────────┬────────────────────────────────┘  │
│                           │                                   │
│           ┌───────────────┼───────────────┐                   │
│           ▼               ▼               ▼                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐    │
│  │    Cost     │  │    Cost     │  │  CostModifier       │    │
│  │ Calculator  │  │   Payment   │  │    Registry         │    │
│  │             │  │             │  │                     │    │
│  │ Computes    │  │ Executes    │  │ Tracks active       │    │
│  │ final cost  │  │ payment     │  │ cost modifiers      │    │
│  └─────────────┘  └─────────────┘  └─────────────────────┘    │
└───────────────────────────────────────────────────────────────┘
```

| Component | Responsibility | Injected Into |
|-----------|---------------|---------------|
| `SpellCastingProcess` | Orchestrates casting steps 601.2a-h | Stack system |
| `CostCalculator` | Computes final cost from base + modifiers | `SpellCastingProcess` |
| `CostModifierRegistry` | Tracks all active cost-modifying effects | `CostCalculator` |
| `CostPayment` | Executes mana and non-mana payments | `SpellCastingProcess` |
| `ManaPool` | Tracks mana available for payment | Player state |

### How Are Cost Modifiers Found?

Cost modifiers come from **static abilities** on permanents. They are NOT part of the layer system because they don't modify characteristics - they modify costs.

```
┌───────────────────────────────────────────────────────────────┐
│              COST MODIFIER DISCOVERY                          │
│                                                               │
│  Permanent enters battlefield with cost-modifying ability     │
│           │                                                   │
│           ▼                                                   │
│  StaticAbilityTracker detects the ability                     │
│           │                                                   │
│           ├── Is it a ContinuousEffect? → LayerSystem         │
│           │                                                   │
│           └── Is it a CostModifier? → CostModifierRegistry    │
│                      │                                        │
│                      ▼                                        │
│  CostModifierRegistry.register(modifier, source, controller)  │
│                                                               │
│  ─────────────────────────────────────────────────────────    │
│                                                               │
│  When calculating cost (601.2f):                              │
│           │                                                   │
│           ▼                                                   │
│  CostCalculator.calculate(spell, player, state)               │
│           │                                                   │
│           ▼                                                   │
│  registry.findApplicable(spell, player)                       │
│           │                                                   │
│           ├── Filter by appliesTo(spell)                      │
│           ├── Sort: INCREASE → REDUCTION → MINIMUM            │
│           └── Apply in order                                  │
└───────────────────────────────────────────────────────────────┘
```

```java
class CostModifierRegistry {
    private final List<RegisteredModifier> modifiers = new ArrayList<>();

    /** Called when a permanent with a cost-modifying ability enters */
    void register(CostModifier modifier, ObjectId source, PlayerId controller) {
        modifiers.add(new RegisteredModifier(modifier, source, controller));
    }

    /** Called when the source leaves the battlefield */
    void unregister(ObjectId source) {
        modifiers.removeIf(m -> m.source().equals(source));
    }

    /** Find all modifiers that apply to a spell being cast */
    List<CostModifier> findApplicable(Spell spell, PlayerId caster, GameState state) {
        var context = new CostContext(spell, caster, state);
        return modifiers.stream()
            .filter(m -> m.modifier().appliesTo(spell.cost(), context))
            .map(RegisteredModifier::modifier)
            .sorted(comparing(CostModifier::type))  // INCREASE, REDUCTION, MINIMUM
            .toList();
    }
}
```

### Where Do Additional Costs Come From?

Additional costs come from **two sources**:

1. **The card itself**: Kicker, buyback, mandatory "sacrifice a creature" costs
2. **Other permanents**: Effects like "spells cost an additional {1} to cast"

```java
class CostCalculator {
    private final CostModifierRegistry registry;

    TotalCost calculate(Card card, PlayerId player,
                        Optional<AlternativeCost> altCost,
                        List<AdditionalCost> chosenAdditional,
                        GameState state) {

        // 1. Base cost (mana cost or alternative)
        ManaCost base = altCost
            .map(AlternativeCost::cost)
            .filter(ManaCost.class::isInstance)
            .map(ManaCost.class::cast)
            .orElse(card.manaCost());

        // 2. Add additional costs from the card (mandatory ones)
        var additionalCosts = new ArrayList<Cost>();
        card.additionalCosts().stream()
            .filter(AdditionalCost::isMandatory)
            .forEach(additionalCosts::add);

        // 3. Add player-chosen additional costs (kicker, etc.)
        additionalCosts.addAll(chosenAdditional);

        // 4. Find external cost modifiers
        var context = new CostContext(card, player, state);
        var modifiers = registry.findApplicable(card, player, state);

        // 5. Apply increases
        ManaCost current = base;
        for (var mod : modifiers) {
            if (mod.type() == CostModifierType.INCREASE) {
                current = current.plus(mod.additionalCost(current, context));
            }
        }

        // 6. Apply reductions
        for (var mod : modifiers) {
            if (mod.type() == CostModifierType.REDUCTION) {
                current = current.minus(mod.reduction(current, context));
            }
        }

        // 7. Apply minimums (Trinisphere)
        for (var mod : modifiers) {
            if (mod.type() == CostModifierType.MINIMUM) {
                current = mod.applyMinimum(current, context);
            }
        }

        return new TotalCost(current, additionalCosts, xValue);
    }
}
```

### Integration with Other Systems

| System | Integration Point | Description |
|--------|------------------|-------------|
| **Stack System** | `SpellCastingProcess` | Stack owns casting; calls CostCalculator at 601.2f |
| **Ability System** | `ActivatedAbility.activationCost()` | Abilities have costs too; same calculation applies |
| **Layer System** | None | Cost modifiers are NOT characteristics; separate registry |
| **Action Processing** | Payment events | Sacrificing/discarding as cost goes through processor |
| **Game Loop** | Mana ability window | Player can activate mana abilities during payment |

**Important**: Cost modifiers are tracked separately from the layer system because:
- Layers apply to **characteristics** (P/T, color, types, abilities)
- Cost modifiers apply to **costs** (mana costs, activation costs)
- They have different timing (costs are calculated once; characteristics are continuous)

## Cost Calculation (Rule 601.2f)

Costs are calculated in this order:

```
┌───────────────────────────────────────────────────────────────┐
│                     COST CALCULATION                          │
│                                                               │
│  1. Start with base cost (mana cost or alternative cost)      │
│                          ↓                                    │
│  2. Add additional costs (kicker, buyback, mandatory costs)   │
│                          ↓                                    │
│  3. Apply cost increases                                      │
│                          ↓                                    │
│  4. Apply cost reductions                                     │
│                          ↓                                    │
│  5. Apply Trinisphere-like effects (minimum costs)            │
│                          ↓                                    │
│  FINAL COST (locked in, won't change)                         │
└───────────────────────────────────────────────────────────────┘
```

```java
interface CostCalculator {
    /** Calculate total cost to cast a spell */
    TotalCost calculate(
        Card card,
        PlayerId player,
        Optional<AlternativeCost> alternativeCost,
        List<AdditionalCost> additionalCosts,
        GameState state
    );
}

record TotalCost(
    ManaCost manaCost,
    List<Cost> otherCosts,
    int xValue  // For X spells
) {
    /** Total mana value of the spell */
    int manaValue() {
        return manaCost.manaValue() + xValue;
    }
}
```

### Cost Modifiers

```java
interface CostModifier {
    /** Which costs this modifier affects */
    boolean appliesTo(Cost cost, CostContext context);

    /** Priority (increases before reductions) */
    CostModifierType type();
}

enum CostModifierType {
    INCREASE,   // Applied first
    REDUCTION,  // Applied after increases
    MINIMUM     // Applied last (Trinisphere)
}

// Cost increase
interface CostIncrease extends CostModifier {
    @Override default CostModifierType type() { return CostModifierType.INCREASE; }
    Cost additionalCost(Cost baseCost, CostContext context);
}

// Cost reduction
interface CostReduction extends CostModifier {
    @Override default CostModifierType type() { return CostModifierType.REDUCTION; }
    Cost reduction(Cost currentCost, CostContext context);
}

// Examples
class ThaliaCostIncrease implements CostIncrease {
    @Override
    public boolean appliesTo(Cost cost, CostContext context) {
        return context.spell().isNoncreature();
    }

    @Override
    public Cost additionalCost(Cost baseCost, CostContext context) {
        return ManaCost.parse("{1}");
    }
}

class AffinityReduction implements CostReduction {
    private final Type forType;

    @Override
    public Cost reduction(Cost currentCost, CostContext context) {
        int count = context.state().battlefield()
            .controlledBy(context.player())
            .filter(p -> p.hasType(forType))
            .count();
        return ManaCost.generic(count);
    }
}
```

## Cost Payment

```java
interface CostPayment {
    /** Pay a cost */
    PaymentResult pay(Cost cost, PaymentContext context);
}

sealed interface PaymentResult {
    record Success() implements PaymentResult {}
    record Failed(String reason) implements PaymentResult {}
    record Partial(Cost remaining) implements PaymentResult {}
}

interface PaymentContext {
    PlayerId player();
    GameState state();
    ObjectId source();

    /** Mana in player's mana pool */
    ManaPool manaPool();

    /** Mark payment events (for "when you pay...") */
    void recordPayment(Cost paid);
}
```

### Mana Payment

```java
interface ManaPayment {
    /** Pay mana cost from mana pool */
    PaymentResult pay(ManaCost cost, ManaPool pool, GameState state);

    /** Check if player can pay mana cost */
    boolean canPay(ManaCost cost, PlayerId player, GameState state);
}

interface ManaPool {
    /** Current mana in pool */
    List<Mana> mana();

    /** Add mana */
    void add(Mana mana);

    /** Remove mana for payment */
    void remove(Mana mana);

    /** Check if pool contains specific mana */
    boolean contains(ManaCostSymbol symbol);

    /** Empty pool (at end of step/phase) */
    void empty();
}

record Mana(
    ManaType type,
    Optional<ObjectId> source,
    Set<Restriction> restrictions
) {}

enum ManaType {
    WHITE, BLUE, BLACK, RED, GREEN, COLORLESS
}

sealed interface Restriction {
    record SpendOnlyFor(Predicate<Spell> condition) implements Restriction {}
    record Snow() implements Restriction {}
}
```

### Non-Mana Payments

```java
sealed interface NonManaCost extends Cost {
    /** Check if this cost can be paid */
    boolean canPay(PaymentContext context);

    /** Pay the cost */
    void pay(PaymentContext context);
}

record TapCost() implements NonManaCost {
    @Override
    public boolean canPay(PaymentContext context) {
        return !context.state().getPermanent(context.source()).isTapped();
    }

    @Override
    public void pay(PaymentContext context) {
        context.state().tap(context.source());
    }
}

record LifePayment(int amount) implements NonManaCost {
    @Override
    public boolean canPay(PaymentContext context) {
        // Can always pay life (even to 0 or below)
        return true;
    }

    @Override
    public void pay(PaymentContext context) {
        context.state().loseLife(context.player(), amount, Cause.Cost);
    }
}

record SacrificeCost(Predicate<Permanent> filter, int count) implements NonManaCost {
    @Override
    public boolean canPay(PaymentContext context) {
        return context.state().battlefield()
            .controlledBy(context.player())
            .filter(filter)
            .count() >= count;
    }
}

record DiscardCost(int count) implements NonManaCost {
    @Override
    public boolean canPay(PaymentContext context) {
        return context.state().hand(context.player()).size() >= count;
    }
}

record ExileFromGraveyardCost(Predicate<Card> filter, int count) implements NonManaCost {
    @Override
    public boolean canPay(PaymentContext context) {
        return context.state().graveyard(context.player())
            .cards().stream()
            .filter(filter)
            .count() >= count;
    }
}
```

## Alternative Costs (Rule 118.9)

Alternative costs replace the mana cost entirely:

```java
interface AlternativeCost extends Cost {
    /** Description (for UI) */
    String description();

    /** Check if this alternative can be used now */
    boolean isAvailable(Card card, PlayerId player, GameState state);

    /** The alternative cost to pay */
    Cost cost();
}

// Examples
record FlashbackCost(ManaCost cost) implements AlternativeCost {
    @Override
    public boolean isAvailable(Card card, PlayerId player, GameState state) {
        return state.zone(card.id()) == Zone.GRAVEYARD;
    }
}

record MorphCost() implements AlternativeCost {
    @Override
    public Cost cost() {
        return ManaCost.parse("{3}");
    }
}

record WithoutPayingManaCost() implements AlternativeCost {
    @Override
    public Cost cost() {
        return Cost.NONE;
    }

    // Note: Can't choose X - X is 0
    // Can still pay additional costs
}

record EmergeFrom(Predicate<Permanent> sacrificeFilter) implements AlternativeCost {
    // Sacrifice creature, reduce cost by its mana value
}
```

## Additional Costs (Rule 118.8)

Additional costs add to the base cost:

```java
interface AdditionalCost extends Cost {
    /** Is this cost mandatory or optional? */
    boolean isMandatory();

    /** Description */
    String description();

    /** Keyword if applicable */
    Optional<String> keyword();
}

// Optional additional cost
record KickerCost(ManaCost cost, int kickerNumber) implements AdditionalCost {
    @Override public boolean isMandatory() { return false; }
    @Override public Optional<String> keyword() { return Optional.of("Kicker"); }
}

// Mandatory additional cost
record DevourCost() implements AdditionalCost {
    @Override public boolean isMandatory() { return false; }  // Can devour 0
}

// "As an additional cost to cast this spell, sacrifice a creature"
record MandatorySacrificeCost(Predicate<Permanent> what) implements AdditionalCost {
    @Override public boolean isMandatory() { return true; }
}
```

## Unpayable Costs (Rule 118.6)

Some costs cannot be paid:

```java
interface UnpayableCost extends Cost {
    /** Unpayable costs can never be paid */
    @Override
    default boolean canPay(PaymentContext context) {
        return false;
    }
}

// Example: Spells with mana cost containing {∞}
// Example: Costs that require more than you have with "can't" effects
```

## Cost Rules

### Rule 118.7: Zero Costs

Reducing a cost to zero makes it {0}, not nothing:

```java
ManaCost reduceToZero(ManaCost cost, int reduction) {
    int remaining = Math.max(0, cost.genericPart() - reduction);
    if (remaining == 0 && cost.coloredPart().isEmpty()) {
        return ManaCost.ZERO;  // {0}, not null
    }
    return cost.withGeneric(remaining);
}
```

### Rule 118.12: "If you do"

"If you do" checks if payment was attempted, not if it succeeded:

```java
interface PaymentAttempt {
    /** Did the player attempt to pay? */
    boolean wasAttempted();

    /** Did the payment succeed? */
    boolean wasSuccessful();
}
```

## Implementation Notes

### Cost Lock-in

Once calculated at step 601.2f, costs don't change:

```java
class SpellBeingCast {
    private final TotalCost lockedCost;  // Set at 601.2f

    // Cost modifiers that appear after this point don't affect this spell
}
```

### Mana Abilities During Payment

Players can activate mana abilities during cost payment:

```java
interface ManaAbilityWindow {
    /** Open window for mana ability activation */
    void openWindow(PlayerId player);

    /** Activate a mana ability */
    void activateManaAbility(ManaAbility ability, ObjectId source);

    /** Close window and continue payment */
    void closeWindow();
}
```

### Partial Payments

Some costs allow partial payment tracking:

```java
interface PartialPayment {
    /** Amount paid so far */
    Cost paidSoFar();

    /** Amount remaining */
    Cost remaining();

    /** Continue payment */
    void continuePaying();
}
```

## Related Systems

- [Stack System](stack-system.md) - Cost payment during casting
- [Ability System](ability-system.md) - Activation costs
- [Event System](event-system.md) - Payment events
- [Turn Tracker](turn-tracker.md) - Mana abilities timing
