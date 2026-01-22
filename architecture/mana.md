# Mana System

The mana system handles mana production, storage, and payment according to Rule 106.

## Relevant Rules

- **Rule 106**: Mana
- **Rule 107.4**: Mana Symbols
- **Rule 202**: Mana Cost and Color
- **Rule 605**: Mana Abilities

## Core Types

```
┌───────────────────────────────────────────────────────────────┐
│                      MANA TYPE HIERARCHY                      │
│                                                               │
│  ManaType (sealed interface)                                  │
│  ├── Colored (enum: WHITE, BLUE, BLACK, RED, GREEN)           │
│  └── Colorless (enum: COLORLESS)                              │
│                                                               │
│  Access via:                                                  │
│    ManaType.WHITE, ManaType.BLUE, ..., ManaType.COLORLESS     │
│    ManaType.ALL → [WHITE, BLUE, BLACK, RED, GREEN, COLORLESS] │
│    ManaType.values() → same as ALL                            │
│    ManaType.fromColor(Color) → Colored                        │
└───────────────────────────────────────────────────────────────┘
```

### Mana (Pool Entry)

A `Mana` represents a single unit of mana in a player's pool:

```
┌───────────────────────────────────────────────────────────────┐
│                    Mana (sealed interface)                    │
│                                                               │
│  Common properties:                                           │
│    type()   → ManaType (what color/colorless)                 │
│    source() → GameObject (what produced it)                   │
│    isSnow() → boolean (from source's Snow supertype)          │
│                                                               │
├───────────────────────────────────────────────────────────────┤
│  Standard (record)                                            │
│    • Unrestricted mana                                        │
│    • Can be spent on anything                                 │
│                                                               │
│  Restricted (record)                                          │
│    • Has a ManaRestriction                                    │
│    • "Spend this mana only to cast artifact spells"           │
│    • restriction.canSpendOn(target) → boolean                 │
└───────────────────────────────────────────────────────────────┘
```

```java
// Creating mana
Mana whiteMana = Mana.of(ManaType.WHITE, source);
Mana restrictedMana = Mana.restricted(
    ManaType.COLORLESS,
    source,
    new ManaRestriction.TypeRestriction(Type.ARTIFACT)
);
```

### ManaRestriction

Spending restrictions on mana (Rule 106.12):

```java
sealed interface ManaRestriction {
    boolean canSpendOn(GameObject target);
}

// Type-based restriction (e.g., "only to cast artifact spells")
record TypeRestriction(Type type) implements ManaRestriction {
    @Override
    public boolean canSpendOn(GameObject target) {
        return target.types().contains(type);
    }
}
```

## Mana Symbols

Mana symbols represent mana requirements in costs (Rule 107.4):

```
┌───────────────────────────────────────────────────────────────┐
│                  ManaSymbol (sealed interface)                │
│                                                               │
│  All symbols have:                                            │
│    manaValue() → int        (contribution to mana value)      │
│    colors()    → Colors     (colors in color identity)        │
│    notation()  → String     (e.g., "{W}", "{2/W}")            │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  Colored (enum)        {W}, {U}, {B}, {R}, {G}                │
│  Colorless (enum)      {C}                                    │
│  Generic (record)      {0}, {1}, {2}, ...                     │
│  Variable (enum)       {X}                                    │
│  Snow (enum)           {S}                                    │
│                                                               │
│  Phyrexian (enum)              {W/P}, {U/P}, ...              │
│  HybridPhyrexian (enum)        {W/U/P}, {W/B/P}, ...          │
│                                                               │
│  Hybrid (enum)                 {W/U}, {W/B}, ... (two-color)  │
│  MonoColorHybrid (enum)        {2/W}, {2/U}, ... (2-or-color) │
│  ColorlessHybrid (enum)        {C/W}, {C/U}, ... (C-or-color) │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

### Symbol Examples

| Symbol | Type | Mana Value | Colors | Paid With |
|--------|------|------------|--------|-----------|
| `{W}` | Colored.WHITE | 1 | White | White mana |
| `{C}` | Colorless.COLORLESS | 1 | - | Colorless mana only |
| `{3}` | Generic(3) | 3 | - | Any 3 mana |
| `{X}` | Variable.X | 0* | - | Chosen at cast time |
| `{S}` | Snow.SNOW | 1 | - | Any snow mana |
| `{W/P}` | Phyrexian.WHITE_PHYREXIAN | 1 | White | White mana OR 2 life |
| `{W/U}` | Hybrid.WHITE_BLUE | 1 | W/U | White OR blue mana |
| `{2/W}` | MonoColorHybrid.TWO_WHITE | 2 | White | White OR 2 generic |
| `{C/W}` | ColorlessHybrid.COLORLESS_WHITE | 1 | White | Colorless OR white |
| `{W/U/P}` | HybridPhyrexian.WHITE_BLUE_PHYREXIAN | 1 | W/U | White OR blue OR 2 life |

*X has mana value 0 except while on the stack

## Mana Cost

A `ManaCost` represents the complete mana cost of an object:

```java
interface ManaCost extends Cost {
    List<ManaSymbol> symbols();
    int manaValue();
    Colors colors();
    int genericComponent();
    boolean hasVariable();
    int variableCount();
    boolean isEmpty();

    // Arithmetic
    ManaCost plus(ManaCost other);
    ManaCost minusGeneric(int amount);

    // Factory methods (via ManaParser)
    static ManaCost parse(String cost);  // "{2}{W}{W}" → ManaCost
    static ManaCost empty();
}
```

### Cost Interface Integration

`ManaCost` implements `Cost`, delegating payment to the player:

```java
@Override
default boolean canPay(CostContext context) {
    return context.player().canPay(this, context);
}

@Override
default void pay(CostContext context) {
    context.player().pay(this, context);
}
```

## Mana Pool

Each player has a `ManaPool` that stores produced mana:

```
┌───────────────────────────────────────────────────────────────┐
│                         ManaPool                              │
│                                                               │
│  Storage:                                                     │
│    contents()     → List<Mana>                                │
│    count(type)    → int                                       │
│    totalCount()   → int                                       │
│    containsSnow() → boolean                                   │
│    isEmpty()      → boolean                                   │
│                                                               │
│  Modification:                                                │
│    add(mana)                                                  │
│    addAll(List<Mana>)                                         │
│    remove(mana)                                               │
│    empty()          ← Called at end of each step/phase        │
│                                                               │
│  Payment:                                                     │
│    canPay(cost, context)     → ManaPoolPaymentResult          │
│    pay(cost, assignments)                                     │
│    canPayFully(cost, context) → boolean                       │
│    payFully(cost, context)   → PaymentResult                  │
└───────────────────────────────────────────────────────────────┘
```

### Implementation: DefaultManaPool

Uses a `ListMultimap<ManaType, Mana>` for efficient lookup by type.

## Payment Algorithm

### Payment Priority

Symbols are paid in order of specificity (most restrictive first):

| Priority | Symbol Type | Reason |
|----------|-------------|--------|
| 1 | Colored | Must be exact color |
| 2 | Colorless | Must be colorless |
| 3 | Snow | Must be from snow source |
| 4 | Phyrexian | Can use life as fallback |
| 5 | Hybrid (two-color) | Two color options |
| 6 | MonoColorHybrid / ColorlessHybrid | Multiple options |
| 7 | HybridPhyrexian | Three options |
| 8 | Variable | Not paid from pool |
| 9 | Generic | Most flexible - any mana |

### Mana Selection Priority

When selecting mana from the pool:

1. **Restricted mana that matches** - Use restricted mana first if it can be spent on the source
2. **Unrestricted mana** - Fallback to unrestricted mana
3. **Restricted mana that doesn't match** - Cannot be used

```java
private @Nullable Mana findManaOfType(ManaType type, ..., GameObject source) {
    var manaList = workingPool.get(type);

    // 1. Prefer restricted mana that matches source
    for (var mana : manaList) {
        if (mana instanceof Mana.Restricted(_, _, ManaRestriction restr)
                && restr.canSpendOn(source)) {
            return mana;
        }
    }

    // 2. Then unrestricted mana
    for (var mana : manaList) {
        if (!(mana instanceof Mana.Restricted)) {
            return mana;
        }
    }

    // 3. Restricted mana that doesn't match is NOT usable
    return null;
}
```

### Payment Results

```
┌───────────────────────────────────────────────────────────────┐
│               ManaPoolPaymentResult (sealed)                  │
│                                                               │
│  FullyPayable(assignments)                                    │
│    • All symbols can be paid from the pool                    │
│                                                               │
│  PartiallyPayable(payable, unpayable, partialAssignments)     │
│    • Some symbols can be paid                                 │
│    • Check if unpayable are Phyrexian (can use life)          │
│                                                               │
│  NotPayable()                                                 │
│    • No symbols can be paid                                   │
└───────────────────────────────────────────────────────────────┘

┌───────────────────────────────────────────────────────────────┐
│                  PaymentResult (sealed)                       │
│                                                               │
│  Success(manaSpent, lifePaid)                                 │
│    • Payment completed                                        │
│    • Lists mana removed and life paid                         │
│                                                               │
│  InsufficientMana(missingSymbols)                             │
│    • Not enough mana to pay                                   │
│                                                               │
│  InsufficientLife(required, available)                        │
│    • Phyrexian payment failed - not enough life               │
└───────────────────────────────────────────────────────────────┘
```

## Payment Choices

Payment choices for hybrid and Phyrexian symbols use the generic Choice system
(see `be.imgn.mtg.engine.game.Choice`). The pool presents available options to
the player via `Player.choose()`.

### ManaPaymentOption

```java
sealed interface ManaPaymentOption {
    // Pay with a specific color of mana
    record PayMana(ManaType type) implements ManaPaymentOption {}

    // Pay life instead of mana (Phyrexian mana)
    record PayLife(int amount) implements ManaPaymentOption {
        static final PayLife TWO = new PayLife(2);
    }

    // Pay generic mana (for mono-color hybrid symbols like {2/W})
    record PayGeneric(int amount) implements ManaPaymentOption {
        static final PayGeneric TWO = new PayGeneric(2);
    }
}
```

### Payment Flow

When paying a symbol with choices (e.g., Phyrexian `{W/P}`):

```java
// Build options based on what's available
var options = new ArrayList<Option<ManaPaymentOption>>();
if (hasMana) {
    options.add(new Option<>(
        new ManaPaymentOption.PayMana(symbol.manaType()),
        "Pay " + symbol.manaType().notation()));
}
if (canPayLife) {
    options.add(new Option<>(ManaPaymentOption.PayLife.TWO, "Pay 2 life"));
}

// Present choice to player
var choice = Choice.withDescriptions(options, "Pay " + symbol);
var selected = context.player().choose(choice).getFirst();

// Execute selected payment
return switch (selected) {
    case ManaPaymentOption.PayMana pay -> {
        var mana = findManaByType(pay.type(), source);
        yield new SymbolPayResult.PaidWithMana(mana);
    }
    case ManaPaymentOption.PayLife pay ->
        new SymbolPayResult.PaidWithLife(pay.amount());
    // ...
};
```

## Mana Effects

Mana effects represent the different ways abilities can add mana to a player's pool:

```
┌───────────────────────────────────────────────────────────────┐
│              AddManaEffect (sealed interface)                 │
│                                                               │
│  Exact(mana: List<ManaType>)                                  │
│    "Add {G}." or "Add {G}{G}."                                │
│    Fixed mana types, added directly to pool                   │
│                                                               │
│  Variable(mana: ManaType)                                     │
│    "Add X {G}."                                               │
│    Adds X mana of a single type (X determined at resolution)  │
│                                                               │
│  Selection(options: List<List<ManaType>>, amount: Amount?)    │
│    "Add {U} or {B}." → options=[[BLUE], [BLACK]], amount=null │
│    "Add two mana of any one color." → 5 color options, amount=2│
│    Player chooses one option, then that mana is added         │
│                                                               │
│  Combination(amount: Amount, allowedTypes: Set<Colored>)      │
│    "Add two mana in any combination of colors."               │
│    "Add three mana in any combination of {R} and/or {G}."     │
│    Each mana can be independently chosen from allowed types   │
└───────────────────────────────────────────────────────────────┘
```

### Examples

```java
// "Add {G}."
new AddManaEffect.Exact(List.of(ManaType.GREEN))

// "Add {G}{G}."
new AddManaEffect.Exact(List.of(ManaType.GREEN, ManaType.GREEN))

// "Add X {G}."
new AddManaEffect.Variable(ManaType.GREEN)

// "Add {U} or {B}."
new AddManaEffect.Selection(List.of(
    List.of(ManaType.BLUE),
    List.of(ManaType.BLACK)))

// "Add {R}{R}, {R}{G}, or {G}{G}."
new AddManaEffect.Selection(List.of(
    List.of(ManaType.RED, ManaType.RED),
    List.of(ManaType.RED, ManaType.GREEN),
    List.of(ManaType.GREEN, ManaType.GREEN)))

// "Add two mana of any one color."
AddManaEffect.Selection.anyOneColor(Amount.exact(2))

// "Add one mana of any color."
AddManaEffect.Combination.anyColor(Amount.exact(1))

// "Add three mana in any combination of {R} and/or {G}."
new AddManaEffect.Combination(
    Amount.exact(3),
    EnumSet.of(ManaType.Colored.RED, ManaType.Colored.GREEN))
```

## Parsing

The `ManaParser` is a unified parser for mana-related text, handling both mana
costs and "Add mana" effects using parser combinators.

### Mana Cost Parsing

```java
// Parse mana costs
ManaParser.MANA_COST.parse("{2}{W}{W}") // → ManaCost
ManaParser.MANA_COST.parse("{0}")       // → empty ManaCost
ManaParser.MANA_COST.parse("{W/U/P}")   // → ManaCost with HybridPhyrexian
```

### Add Mana Effect Parsing

```java
// Parse add mana effects
ManaParser.ADD_MANA_EFFECT.parse("Add {G}.")                 // → Exact
ManaParser.ADD_MANA_EFFECT.parse("Add X {G}.")               // → Variable
ManaParser.ADD_MANA_EFFECT.parse("Add {U} or {B}.")          // → Selection
ManaParser.ADD_MANA_EFFECT.parse("Add two mana of any one color.") // → Selection
ManaParser.ADD_MANA_EFFECT.parse("Add one mana of any color.")     // → Combination
ManaParser.ADD_MANA_EFFECT.parse("Add three mana in any combination of {R} and/or {G}.") // → Combination
```

### Supported Patterns

| Pattern | Result Type |
|---------|-------------|
| `{G}`, `{G}{G}` | Exact |
| `X {G}` | Variable |
| `{U} or {B}` | Selection |
| `{R}{R}, {R}{G}, or {G}{G}` | Selection |
| `two mana of any one color` | Selection (5 color options) |
| `one mana of any color` | Combination (all 5 colors) |
| `X mana in any combination of colors` | Combination (all 5 colors) |
| `three mana in any combination of {R} and/or {G}` | Combination (subset) |

## Events

```java
// Fired when mana is added to a pool
record ManaAddedEvent(Player player, Mana mana) implements Event {}

// Fired when mana is removed from a pool
record ManaRemovedEvent(Player player, Mana mana) implements Event {}
```

## Package Structure

```
be.imgn.mtg.engine.mana/
├── Mana.java                    # Mana unit (Standard, Restricted)
├── ManaType.java                # Sealed interface (Colored, Colorless)
├── ManaSymbol.java              # All symbol types (10 nested types)
├── ManaCost.java                # Cost interface
├── ManaPool.java                # Pool interface
├── ManaRestriction.java         # Spending restrictions
│
├── ManaAssignment.java          # Symbol → Mana pairing
├── ManaPoolPaymentResult.java   # canPay result
├── PaymentResult.java           # payFully result
│
├── ManaPaymentOption.java       # Payment choices (PayMana, PayLife, PayGeneric)
├── ManaColorChoiceProvider.java # Color choice for effects
├── ManaSelectionChoiceProvider.java # Selection choice for effects
│
├── AddManaEffect.java           # Effect types (Exact, Variable, Selection, Combination)
│
├── ManaAddedEvent.java          # Event
├── ManaRemovedEvent.java        # Event
│
└── internal/
    ├── DefaultManaCost.java     # ManaCost implementation
    ├── DefaultManaPool.java     # ManaPool implementation
    ├── ManaParser.java          # Unified parser for costs and effects
    └── ManaModule.java          # Guice bindings
```

## Related Systems

- [Cost System](cost-system.md) - Integration with overall cost framework
- [Ability System](ability-system.md) - Mana abilities (Rule 605)
- [Event System](event-system.md) - ManaAddedEvent, ManaRemovedEvent
- [Turn Tracker](turn-tracker.md) - Mana pool empties at step/phase end
