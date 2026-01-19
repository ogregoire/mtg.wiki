# Card Parsing and Effect Model

Card parsing transforms oracle text into immutable ability objects. Effects use **ObjectSelection** to specify what they operate on, separating the "what to do" from the "what to do it to".

## Relevant Rules

- **Rule 109**: Objects
- **Rule 112**: Spells
- **Rule 113**: Abilities
- **Rule 114**: Targets
- **Rule 115**: Special Actions
- **Rule 608**: Resolving Spells and Abilities

## Overview

```
┌───────────────────────────────────────────────────────────────┐
│                     CARD PARSING PIPELINE                     │
│                                                               │
│  ┌─────────────┐    ┌──────────────┐    ┌─────────────────┐   │
│  │ Oracle Text │ -> │    Parser    │ -> │ Immutable Card  │   │
│  │   (String)  │    │              │    │   Definition    │   │
│  └─────────────┘    └──────────────┘    └─────────────────┘   │
│                                                               │
│  "Destroy target creature"                                    │
│           ↓                                                   │
│  DestroyEffect(                                               │
│      selection = ObjectSelection.Targeted(                    │
│          filter = PermanentFilter.creature()                  │
│      )                                                        │
│  )                                                            │
└───────────────────────────────────────────────────────────────┘
```

## Parsing Approach

Card text parsing uses [**Google Mug dot-parse**](https://github.com/google/mug/tree/master/dot-parse), a lightweight Java parser combinator library. This provides:

- Composable parsers via method chaining
- Type-safe parsing directly to domain objects
- No separate grammar file - parsers defined in Java
- Minimal footprint (~1000 lines of code)
- Safety against infinite loops and left recursion

```
┌───────────────────────────────────────────────────────────────┐
│                  DOT-PARSE BASED PARSING                      │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                   Parser Combinators                    │  │
│  │              (Composable Java objects)                  │  │
│  │                                                         │  │
│  │  • Primitives: string(), word(), digit(), chars()       │  │
│  │  • Combinators: then(), or(), optional(), atLeastOnce() │  │
│  │  • Transform: map() directly to domain objects          │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│                              ▼                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                   Immutable Objects                     │  │
│  │                                                         │  │
│  │  • Ability, Effect, ObjectSelection                     │  │
│  │  • Created directly via map() transformations           │  │
│  │  • No separate AST → domain transformation step         │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

### Parser Definitions

```java
import com.google.mu.util.parser.Parser;
import static com.google.mu.util.parser.Parser.*;

class MtgParsers {

    // === Primitives ===

    static final Parser<Integer> NUMBER =
        digit().atLeastOnce().map(digits -> Integer.parseInt(digits));

    static final Parser<String> CARD_NAME =
        word().atLeastOnce().delimitedBy(" ");

    // === Object Types ===

    static final Parser<Type> OBJECT_TYPE =
        string("creature").map(s -> Type.CREATURE)
            .or(string("artifact").map(s -> Type.ARTIFACT))
            .or(string("enchantment").map(s -> Type.ENCHANTMENT))
            .or(string("land").map(s -> Type.LAND))
            .or(string("planeswalker").map(s -> Type.PLANESWALKER))
            .or(string("permanent").map(s -> Type.PERMANENT))
            .or(string("spell").map(s -> Type.SPELL));

    // === Selections ===

    static final Parser<ObjectSelection> TARGETED_SELECTION =
        string("target ").then(OBJECT_TYPE)
            .map(type -> new ObjectSelection.Targeted(
                new ObjectFilter.PermanentType(Set.of(type)),
                1, false, TargetRestriction.NONE
            ));

    static final Parser<ObjectSelection> ALL_SELECTION =
        string("all ").then(OBJECT_TYPE).followedBy("s").optional()
            .map(type -> new ObjectSelection.All(
                new ObjectFilter.PermanentType(Set.of(type))
            ));

    static final Parser<ObjectSelection> REFERENCE_SELECTION =
        string("it").map(s -> new ObjectSelection.Reference("it"))
            .or(string("that ").then(OBJECT_TYPE)
                .map(type -> new ObjectSelection.Reference("that " + type)));

    static final Parser<ObjectSelection> SELF_SELECTION =
        string("~").map(s -> new ObjectSelection.Self());

    static final Parser<ObjectSelection> SELECTION =
        TARGETED_SELECTION
            .or(ALL_SELECTION)
            .or(REFERENCE_SELECTION)
            .or(SELF_SELECTION);

    // === Effects ===

    static final Parser<Effect> DESTROY_EFFECT =
        string("destroy ").then(SELECTION)
            .map(sel -> new DestroyEffect(sel));

    static final Parser<Effect> EXILE_EFFECT =
        string("exile ").then(SELECTION)
            .map(sel -> new ExileEffect(sel, false, Optional.empty()));

    static final Parser<Effect> DRAW_EFFECT =
        string("draw ")
            .then(NUMBER.or(string("a").map(s -> 1)))
            .followedBy(" card").followedBy("s").optional()
            .map(n -> new DrawEffect(PlayerSelection.YOU, ValueExpression.constant(n)));

    static final Parser<Effect> TAP_EFFECT =
        string("tap ").then(SELECTION)
            .map(sel -> new TapEffect(sel));

    static final Parser<Effect> SINGLE_EFFECT =
        DESTROY_EFFECT
            .or(EXILE_EFFECT)
            .or(DRAW_EFFECT)
            .or(TAP_EFFECT);

    static final Parser<Effect> EFFECT =
        SINGLE_EFFECT.delimitedBy(", ").atLeastOnce()
            .map(effects -> effects.size() == 1
                ? effects.get(0)
                : new CompositeEffect(effects));

    // === Keywords ===

    static final Parser<KeywordAbility> KEYWORD =
        string("flying").map(s -> KeywordAbility.FLYING)
            .or(string("trample").map(s -> KeywordAbility.TRAMPLE))
            .or(string("vigilance").map(s -> KeywordAbility.VIGILANCE))
            .or(string("lifelink").map(s -> KeywordAbility.LIFELINK))
            .or(string("deathtouch").map(s -> KeywordAbility.DEATHTOUCH))
            .or(string("first strike").map(s -> KeywordAbility.FIRST_STRIKE))
            .or(string("double strike").map(s -> KeywordAbility.DOUBLE_STRIKE))
            .or(string("haste").map(s -> KeywordAbility.HASTE))
            .or(string("hexproof").map(s -> KeywordAbility.HEXPROOF))
            .or(string("indestructible").map(s -> KeywordAbility.INDESTRUCTIBLE))
            .or(string("menace").map(s -> KeywordAbility.MENACE));

    static final Parser<List<KeywordAbility>> KEYWORD_LINE =
        KEYWORD.delimitedBy(", ").atLeastOnce();

    // === Triggered Abilities ===

    static final Parser<TriggerCondition> ENTERS_BATTLEFIELD_TRIGGER =
        string("enters the battlefield")
            .map(s -> new EntersBattlefieldTrigger(
                ObjectFilter.any(), Optional.empty(), Map.of()
            ));

    static final Parser<TriggerCondition> DIES_TRIGGER =
        string("dies")
            .map(s -> new DiesTrigger(ObjectFilter.any(), Map.of()));

    static final Parser<TriggerCondition> TRIGGER_CONDITION =
        ENTERS_BATTLEFIELD_TRIGGER.or(DIES_TRIGGER);

    static final Parser<TriggeredAbility> TRIGGERED_ABILITY =
        string("when ").or(string("whenever "))
            .then(SELF_SELECTION.or(SELECTION)).optional()
            .then(TRIGGER_CONDITION)
            .followedBy(", ")
            .then(EFFECT)
            .map((trigger, effect) -> new TriggeredAbility(trigger, effect));

    // === Activated Abilities ===

    static final Parser<ActivatedAbility> ACTIVATED_ABILITY =
        COST.followedBy(": ").then(EFFECT)
            .map((cost, effect) -> new ActivatedAbility(cost, effect));

    // === Top-Level ===

    static final Parser<Ability> ABILITY =
        KEYWORD_LINE.map(kws -> (Ability) new KeywordAbilityGroup(kws))
            .or(TRIGGERED_ABILITY)
            .or(ACTIVATED_ABILITY)
            .or(EFFECT.map(SpellAbility::new));  // For instant/sorcery text

    static final Parser<List<Ability>> CARD_TEXT =
        ABILITY.delimitedBy("\n").atLeastOnce();
}
```

### Usage

```java
class CardParser {
    public CardDefinition parse(String name, String manaCost, String typeLine, String oracleText) {
        // Parse mana cost
        var cost = ManaCostParser.MANA_COST.parse(manaCost);

        // Parse types
        var types = TypeLineParser.TYPE_LINE.parse(typeLine);

        // Parse abilities from oracle text, skipping whitespace
        var abilities = MtgParsers.CARD_TEXT
            .parseSkipping(Character::isWhitespace, oracleText);

        return new CardDefinition(name, cost, types, abilities);
    }
}

// Example
var murder = cardParser.parse(
    "Murder",
    "{1}{B}{B}",
    "Instant",
    "Destroy target creature."
);
// Result: CardDefinition with SpellAbility containing
//         DestroyEffect(ObjectSelection.Targeted(creature))
```

## Who Is Responsible?

```
┌───────────────────────────────────────────────────────────────┐
│                  PARSING ORCHESTRATION                        │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                    CardParser                           │  │
│  │        (Entry point - parses complete cards)            │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│                              ▼                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                  PEG Parser + Grammar                   │  │
│  │         (Parboiled, ANTLR, or similar library)          │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │ AST                            │
│                              ▼                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                   ASTTransformer                        │  │
│  │       (Converts parse tree to domain objects)           │  │
│  └───────────────────────────┬─────────────────────────────┘  │
│                              │                                │
│        ┌─────────────────────┼─────────────────────────────┐  │
│        ▼                     ▼                             ▼  │
│  ┌───────────┐        ┌────────────┐        ┌───────────┐    │
│  │  Ability  │        │   Effect   │        │ Selection │    │
│  │  Objects  │        │  Objects   │        │  Objects  │    │
│  └───────────┘        └────────────┘        └───────────┘    │
└───────────────────────────────────────────────────────────────┘
```

## Value Expressions

Value expressions represent dynamic numeric values in MTG. They are the most complex parsing challenge because they can be:

- Constants: `3`, `two`
- Variables: `X`
- Counts: `the number of creatures you control`
- References: `that much`, `the damage dealt this way`
- Characteristics: `its power`, `that creature's toughness`
- Arithmetic: `twice that amount`, `X plus 1`
- Conditional: `1 if you control an artifact, otherwise 0`

```
┌───────────────────────────────────────────────────────────────┐
│                  VALUE EXPRESSION TYPES                       │
│                                                               │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                    ValueExpression                      │  │
│  │              (sealed interface - evaluate())            │  │
│  └─────────────────────────────────────────────────────────┘  │
│        │                                                      │
│        ├── Constant(int value)                                │
│        │   "3", "two", "a"                                    │
│        │                                                      │
│        ├── XValue(String name)                                │
│        │   "X", "Y" (for cards with multiple X)               │
│        │                                                      │
│        ├── Count(ObjectSelection what)                        │
│        │   "the number of creatures you control"              │
│        │                                                      │
│        ├── CharacteristicOf(ObjectSelection what, Char which) │
│        │   "its power", "that creature's toughness"           │
│        │                                                      │
│        ├── Reference(String bindingName)                      │
│        │   "that much", "the damage dealt this way"           │
│        │                                                      │
│        ├── Arithmetic(Op, ValueExpression, ValueExpression)   │
│        │   "twice that amount", "X plus 2"                    │
│        │                                                      │
│        └── Conditional(Condition, ValueExpr, ValueExpr)       │
│            "1 if you control a Dragon, otherwise 0"           │
└───────────────────────────────────────────────────────────────┘
```

### Value Expression Model

```java
sealed interface ValueExpression {
    /** Evaluate this expression in the given context */
    int evaluate(ResolutionContext ctx);

    // === Leaf expressions ===

    /** Fixed numeric constant */
    record Constant(int value) implements ValueExpression {
        @Override
        public int evaluate(ResolutionContext ctx) {
            return value;
        }
    }

    /** X value chosen during casting */
    record XValue(String name) implements ValueExpression {
        public static final XValue X = new XValue("X");

        @Override
        public int evaluate(ResolutionContext ctx) {
            return ctx.xValues().get(name);
        }
    }

    /** Count of objects matching selection */
    record Count(ObjectSelection selection) implements ValueExpression {
        @Override
        public int evaluate(ResolutionContext ctx) {
            return ctx.resolve(selection).size();
        }
    }

    /** Sum of a characteristic across objects */
    record TotalCharacteristic(
        ObjectSelection selection,
        Characteristic characteristic
    ) implements ValueExpression {
        @Override
        public int evaluate(ResolutionContext ctx) {
            return ctx.resolve(selection).stream()
                .mapToInt(obj -> ctx.getCharacteristic(obj, characteristic))
                .sum();
        }
    }

    /** Characteristic of a single object */
    record CharacteristicOf(
        ObjectSelection selection,
        Characteristic characteristic
    ) implements ValueExpression {
        @Override
        public int evaluate(ResolutionContext ctx) {
            var objects = ctx.resolve(selection);
            if (objects.isEmpty()) return 0;
            return ctx.getCharacteristic(objects.get(0), characteristic);
        }
    }

    /** Reference to a previously bound value */
    record Reference(String bindingName) implements ValueExpression {
        @Override
        public int evaluate(ResolutionContext ctx) {
            return ctx.bindings().getNumber(bindingName);
        }
    }

    /** Life total of a player */
    record LifeTotalOf(PlayerSelection player) implements ValueExpression {
        @Override
        public int evaluate(ResolutionContext ctx) {
            return ctx.state().getLifeTotal(ctx.resolvePlayer(player));
        }
    }

    // === Composite expressions ===

    /** Arithmetic operations */
    record Arithmetic(
        Operator op,
        ValueExpression left,
        ValueExpression right
    ) implements ValueExpression {
        @Override
        public int evaluate(ResolutionContext ctx) {
            int l = left.evaluate(ctx);
            int r = right.evaluate(ctx);
            return switch (op) {
                case ADD -> l + r;
                case SUBTRACT -> l - r;
                case MULTIPLY -> l * r;
                case DIVIDE -> r == 0 ? 0 : l / r;
                case MIN -> Math.min(l, r);
                case MAX -> Math.max(l, r);
            };
        }
    }

    /** Conditional value */
    record Conditional(
        Condition condition,
        ValueExpression ifTrue,
        ValueExpression ifFalse
    ) implements ValueExpression {
        @Override
        public int evaluate(ResolutionContext ctx) {
            return condition.test(ctx)
                ? ifTrue.evaluate(ctx)
                : ifFalse.evaluate(ctx);
        }
    }

    // === Factory methods for common patterns ===

    static ValueExpression constant(int n) {
        return new Constant(n);
    }

    static ValueExpression twice(ValueExpression expr) {
        return new Arithmetic(Operator.MULTIPLY, expr, new Constant(2));
    }

    static ValueExpression half(ValueExpression expr) {
        return new Arithmetic(Operator.DIVIDE, expr, new Constant(2));
    }

    static ValueExpression countOf(ObjectSelection selection) {
        return new Count(selection);
    }

    static ValueExpression powerOf(ObjectSelection selection) {
        return new CharacteristicOf(selection, Characteristic.POWER);
    }

    static ValueExpression toughnessOf(ObjectSelection selection) {
        return new CharacteristicOf(selection, Characteristic.TOUGHNESS);
    }
}

enum Operator { ADD, SUBTRACT, MULTIPLY, DIVIDE, MIN, MAX }
enum Characteristic { POWER, TOUGHNESS, MANA_VALUE, LOYALTY, DEFENSE }
```

### Value Expression Parsing

```java
class ValueExpressionParsers {

    // === Constants ===

    static final Parser<ValueExpression> NUMBER_CONSTANT =
        digit().atLeastOnce()
            .map(s -> ValueExpression.constant(Integer.parseInt(s)));

    static final Parser<ValueExpression> WORD_CONSTANT =
        string("a ").or(string("an ")).map(s -> ValueExpression.constant(1))
            .or(string("one").map(s -> ValueExpression.constant(1)))
            .or(string("two").map(s -> ValueExpression.constant(2)))
            .or(string("three").map(s -> ValueExpression.constant(3)))
            .or(string("four").map(s -> ValueExpression.constant(4)))
            .or(string("five").map(s -> ValueExpression.constant(5)));

    static final Parser<ValueExpression> X_VALUE =
        string("X").map(s -> ValueExpression.XValue.X);

    // === Count expressions ===

    static final Parser<ValueExpression> COUNT_EXPRESSION =
        string("the number of ")
            .then(MtgParsers.OBJECT_TYPE).followedBy("s")
            .then(CONTROL_FILTER.optional())
            .map((type, control) -> ValueExpression.countOf(
                new ObjectSelection.All(
                    control.map(c -> Filters.and(Filters.type(type), c))
                        .orElse(Filters.type(type))
                )
            ));

    // "cards in your graveyard"
    static final Parser<ValueExpression> CARDS_IN_ZONE =
        string("cards in ")
            .then(PLAYER_POSSESSIVE)
            .then(ZONE)
            .map((player, zone) -> ValueExpression.countOf(
                new ObjectSelection.All(Filters.inZone(zone, player))
            ));

    // === Characteristic expressions ===

    static final Parser<Characteristic> CHARACTERISTIC =
        string("power").map(s -> Characteristic.POWER)
            .or(string("toughness").map(s -> Characteristic.TOUGHNESS))
            .or(string("mana value").map(s -> Characteristic.MANA_VALUE))
            .or(string("loyalty").map(s -> Characteristic.LOYALTY));

    // "its power", "that creature's toughness"
    static final Parser<ValueExpression> POSSESSIVE_CHARACTERISTIC =
        MtgParsers.REFERENCE_SELECTION
            .followedBy("'s ").or(string("its ").map(s -> new ObjectSelection.Reference("it")))
            .then(CHARACTERISTIC)
            .map((sel, char_) -> ValueExpression.characteristicOf(sel, char_));

    // "the power of target creature"
    static final Parser<ValueExpression> CHARACTERISTIC_OF =
        string("the ").then(CHARACTERISTIC).followedBy(" of ")
            .then(MtgParsers.SELECTION)
            .map((char_, sel) -> new ValueExpression.CharacteristicOf(sel, char_));

    // === Reference expressions ===

    static final Parser<ValueExpression> REFERENCE =
        string("that much").map(s -> new ValueExpression.Reference("amount"))
            .or(string("that amount").map(s -> new ValueExpression.Reference("amount")))
            .or(string("the damage dealt this way")
                .map(s -> new ValueExpression.Reference("damage")))
            .or(string("the life gained this way")
                .map(s -> new ValueExpression.Reference("life gained")))
            .or(string("the mana spent to cast it")
                .map(s -> new ValueExpression.Reference("mana spent")));

    // === Arithmetic expressions ===

    // Requires careful handling to avoid left recursion
    static final Parser<ValueExpression> TWICE =
        string("twice ").then(VALUE_EXPRESSION)
            .map(ValueExpression::twice);

    static final Parser<ValueExpression> HALF =
        string("half ").then(VALUE_EXPRESSION).followedBy(", rounded down").optional()
            .map(ValueExpression::half);

    static final Parser<ValueExpression> PLUS =
        VALUE_EXPRESSION_BASE.followedBy(" plus ").then(VALUE_EXPRESSION_BASE)
            .map((l, r) -> new ValueExpression.Arithmetic(Operator.ADD, l, r));

    static final Parser<ValueExpression> MINUS =
        VALUE_EXPRESSION_BASE.followedBy(" minus ").then(VALUE_EXPRESSION_BASE)
            .map((l, r) -> new ValueExpression.Arithmetic(Operator.SUBTRACT, l, r));

    // === Conditional expressions ===

    // "1 if you control a Dragon, otherwise 0"
    static final Parser<ValueExpression> CONDITIONAL =
        VALUE_EXPRESSION_BASE
            .followedBy(" if ").then(CONDITION)
            .followedBy(", otherwise ").then(VALUE_EXPRESSION_BASE)
            .map((ifTrue, cond, ifFalse) ->
                new ValueExpression.Conditional(cond, ifTrue, ifFalse));

    // === Combined ===

    // Base expressions (no arithmetic to avoid left recursion)
    static final Parser<ValueExpression> VALUE_EXPRESSION_BASE =
        NUMBER_CONSTANT
            .or(WORD_CONSTANT)
            .or(X_VALUE)
            .or(COUNT_EXPRESSION)
            .or(CARDS_IN_ZONE)
            .or(POSSESSIVE_CHARACTERISTIC)
            .or(CHARACTERISTIC_OF)
            .or(REFERENCE);

    // Full expression including arithmetic
    static final Parser<ValueExpression> VALUE_EXPRESSION =
        TWICE
            .or(HALF)
            .or(PLUS)
            .or(MINUS)
            .or(CONDITIONAL)
            .or(VALUE_EXPRESSION_BASE);
}
```

### Binding Values During Resolution

Effects that produce values must bind them for later reference:

```java
record DamageEffect(
    ObjectSelection source,
    ObjectSelection target,
    ValueExpression amount
) implements Effect {

    @Override
    public void execute(ResolutionContext ctx) {
        int damage = amount.evaluate(ctx);

        for (var t : ctx.resolve(target)) {
            ctx.processor().dealDamage(ctx.resolve(source).get(0), t, damage);
        }

        // Bind for "the damage dealt this way"
        ctx.bind("damage", damage);
    }
}

record GainLifeEffect(
    PlayerSelection player,
    ValueExpression amount
) implements Effect {

    @Override
    public void execute(ResolutionContext ctx) {
        int life = amount.evaluate(ctx);
        ctx.processor().gainLife(ctx.resolvePlayer(player), life);

        // Bind for "the life gained this way"
        ctx.bind("life gained", life);
    }
}
```

### Complex Examples

```java
// "Draw cards equal to the number of creatures you control"
new DrawEffect(
    PlayerSelection.YOU,
    ValueExpression.countOf(
        ObjectSelection.All(Filters.and(
            Filters.creature(),
            Filters.controlledBy(PlayerSelection.YOU)
        ))
    )
)

// "Target creature gets +X/+X until end of turn, where X is your life total"
new ModifyEffect(
    ObjectSelection.Targeted(Filters.creature()),
    new PowerToughnessModification(
        new ValueExpression.LifeTotalOf(PlayerSelection.YOU),
        new ValueExpression.LifeTotalOf(PlayerSelection.YOU)
    ),
    Duration.UNTIL_END_OF_TURN
)

// "It deals damage equal to its power to target creature"
new DamageEffect(
    ObjectSelection.Reference("it"),
    ObjectSelection.Targeted(Filters.creature()),
    ValueExpression.powerOf(ObjectSelection.Reference("it"))
)

// "You gain life equal to the damage dealt this way"
new GainLifeEffect(
    PlayerSelection.YOU,
    new ValueExpression.Reference("damage")
)

// "Create X 1/1 tokens, where X is twice the number of cards in your graveyard"
new CreateTokenEffect(
    TokenBlueprints.SPIRIT_1_1_WHITE,
    ValueExpression.twice(
        ValueExpression.countOf(
            ObjectSelection.All(Filters.inZone(Zone.GRAVEYARD, PlayerSelection.YOU))
        )
    ),
    PlayerSelection.YOU
)
```

### Handling "Where X Is..."

Some cards define X inline: `"~ deals X damage, where X is the number of creatures you control"`

```java
// The "where X is" clause binds X to a specific expression
record XDefinition(String variable, ValueExpression definition) {}

static final Parser<XDefinition> WHERE_X_IS =
    string(", where ")
        .then(string("X").or(string("Y")))
        .followedBy(" is ")
        .then(ValueExpressionParsers.VALUE_EXPRESSION)
        .map((varName, expr) -> new XDefinition(varName, expr));

// When parsing, if we see "where X is", we replace XValue references
// with the defined expression
class XResolver {
    ValueExpression resolve(ValueExpression expr, Map<String, ValueExpression> definitions) {
        if (expr instanceof ValueExpression.XValue xv && definitions.containsKey(xv.name())) {
            return definitions.get(xv.name());
        }
        // Recursively resolve in composite expressions
        return expr;
    }
}
```

## ObjectSelection

ObjectSelection is the core abstraction for specifying what an effect operates on. It separates targeting (a game mechanic) from selection (identifying objects).

```java
sealed interface ObjectSelection permits
    ObjectSelection.Targeted,
    ObjectSelection.All,
    ObjectSelection.Reference,
    ObjectSelection.Controller,
    ObjectSelection.Self,
    ObjectSelection.Choice {

    /**
     * Targeted selection - requires player to choose legal targets during
     * casting/activation. Uses the stack. Can be responded to.
     * Example: "target creature", "target player"
     */
    record Targeted(
        ObjectFilter filter,
        int count,                    // "up to two target creatures"
        boolean upTo,                 // true = "up to", false = exactly
        TargetRestriction restriction // "target creature you control"
    ) implements ObjectSelection {}

    /**
     * All matching - no targeting, just filters at resolution time.
     * Example: "all artifacts", "each creature", "all permanents you control"
     */
    record All(ObjectFilter filter) implements ObjectSelection {}

    /**
     * Reference to previously bound object in same ability.
     * Example: "destroy it", "exile that card", "its controller"
     */
    record Reference(String bindingName) implements ObjectSelection {}

    /**
     * The controller of another selection.
     * Example: "target creature's controller", "its owner"
     */
    record Controller(ObjectSelection of) implements ObjectSelection {}

    /**
     * Self-reference to the source of the ability.
     * Example: "return ~ to its owner's hand"
     */
    record Self() implements ObjectSelection {}

    /**
     * Player makes choice at resolution (not targeting).
     * Example: "choose a creature", "an opponent chooses"
     */
    record Choice(
        ObjectFilter filter,
        PlayerId chooser,     // CONTROLLER, OPPONENT, TARGET_PLAYER
        int count
    ) implements ObjectSelection {}
}
```

### ObjectFilter

Filters define characteristics that objects must match:

```java
sealed interface ObjectFilter {
    boolean matches(GameObject object, GameState state);

    // Permanent filters
    record PermanentType(Set<Type> types) implements ObjectFilter {}
    record PermanentSubtype(Set<Subtype> subtypes) implements ObjectFilter {}
    record ControlledBy(PlayerSelection player) implements ObjectFilter {}
    record WithAbility(Class<? extends Ability> ability) implements ObjectFilter {}
    record Tapped() implements ObjectFilter {}
    record Untapped() implements ObjectFilter {}

    // Card filters (for graveyard, library, etc.)
    record CardType(Set<Type> types) implements ObjectFilter {}
    record ManaValueCompare(Comparison cmp, int value) implements ObjectFilter {}

    // Composite filters
    record And(List<ObjectFilter> filters) implements ObjectFilter {}
    record Or(List<ObjectFilter> filters) implements ObjectFilter {}
    record Not(ObjectFilter filter) implements ObjectFilter {}
}

// Convenience factory methods
class Filters {
    static ObjectFilter creature() {
        return new PermanentType(Set.of(Type.CREATURE));
    }
    static ObjectFilter artifact() {
        return new PermanentType(Set.of(Type.ARTIFACT));
    }
    static ObjectFilter creatureYouControl() {
        return new And(List.of(creature(), new ControlledBy(PlayerSelection.YOU)));
    }
}
```

## Effects as Immutable Objects

Effects are immutable records that describe what happens. They don't execute themselves - the Resolver executes them.

```java
sealed interface Effect permits
    DestroyEffect,
    ExileEffect,
    DamageEffect,
    DrawEffect,
    DiscardEffect,
    GainLifeEffect,
    CreateTokenEffect,
    CounterSpellEffect,
    ReturnToHandEffect,
    PutCountersEffect,
    // ... etc
    CompositeEffect,
    ConditionalEffect,
    ForEachEffect {
}

/** Destroy selected objects */
record DestroyEffect(ObjectSelection selection) implements Effect {}

/** Exile selected objects */
record ExileEffect(
    ObjectSelection selection,
    boolean faceDown,
    Optional<Duration> returnCondition  // "until ~ leaves the battlefield"
) implements Effect {}

/** Deal damage */
record DamageEffect(
    ObjectSelection source,      // usually Self
    ObjectSelection target,      // "target creature or player"
    ValueExpression amount       // could be fixed, X, or calculated
) implements Effect {}

/** Draw cards */
record DrawEffect(
    PlayerSelection player,      // "you", "target player", "each player"
    ValueExpression count
) implements Effect {}

/** Create tokens */
record CreateTokenEffect(
    TokenBlueprint token,
    ValueExpression count,
    PlayerSelection controller
) implements Effect {}

/** Composite - multiple effects in sequence */
record CompositeEffect(List<Effect> effects) implements Effect {}

/** Conditional - "if you do", "if that creature died this way" */
record ConditionalEffect(
    Condition condition,
    Effect then,
    Optional<Effect> otherwise
) implements Effect {}

/** For each - "for each creature you control, draw a card" */
record ForEachEffect(
    ObjectSelection iterate,
    Effect effectPerObject,
    String bindingName           // how to reference current object
) implements Effect {}
```

## Bindings and References

When a trigger condition matches, it creates bindings that effects can reference:

```java
/**
 * Example: "When an artifact becomes tapped, destroy it"
 *
 * Trigger: BecomesTappedTrigger(
 *     filter = Filters.artifact(),
 *     bindings = Map.of("it", TriggeredObject.TRIGGERING_PERMANENT)
 * )
 *
 * Effect: DestroyEffect(
 *     selection = ObjectSelection.Reference("it")
 * )
 */

/** Bindings created when trigger matches */
record TriggerBindings(Map<String, BoundValue> bindings) {
    sealed interface BoundValue {
        record ObjectRef(ObjectId id) implements BoundValue {}
        record PlayerRef(PlayerId id) implements BoundValue {}
        record NumberValue(int value) implements BoundValue {}
    }
}

/** Standard binding names */
class BindingNames {
    static final String IT = "it";
    static final String THAT_CARD = "that card";
    static final String THAT_PLAYER = "that player";
    static final String THAT_CREATURE = "that creature";
    static final String ITS_CONTROLLER = "its controller";
    static final String ITS_OWNER = "its owner";
    static final String THE_EXILED_CARD = "the exiled card";
}
```

### Resolution Context

When an effect resolves, it has access to bindings:

```java
record ResolutionContext(
    GameState state,
    ObjectId source,
    PlayerId controller,
    TriggerBindings bindings,
    Map<String, Object> xValues,
    TargetChoices targets          // for Targeted selections
) {
    /** Resolve a selection to actual objects */
    List<GameObject> resolve(ObjectSelection selection) {
        return switch (selection) {
            case Targeted t -> targets.get(t).stream()
                .filter(t.filter()::matches)  // recheck legality
                .toList();
            case All a -> state.findAll(a.filter());
            case Reference r -> List.of(state.getObject(bindings.get(r.bindingName())));
            case Self s -> List.of(state.getObject(source));
            case Controller c -> List.of(resolve(c.of()).get(0).controller());
            case Choice ch -> /* prompt player */ null;
        };
    }
}
```

## Triggered Abilities

Triggered abilities bind objects from the triggering event:

```java
sealed interface TriggerCondition {
    /** Check if this trigger matches the event */
    boolean matches(Event event, GameState state);

    /** Create bindings from matched event */
    TriggerBindings createBindings(Event event, GameState state);
}

record EntersBattlefieldTrigger(
    ObjectFilter filter,          // "when a creature enters"
    Optional<ObjectFilter> from,  // "from a graveyard"
    Map<String, String> bindings  // what to bind
) implements TriggerCondition {

    @Override
    public boolean matches(Event event, GameState state) {
        if (!(event instanceof EntersBattlefieldEvent etb)) return false;
        var permanent = state.getPermanent(etb.objectId());
        return filter.matches(permanent, state);
    }

    @Override
    public TriggerBindings createBindings(Event event, GameState state) {
        var etb = (EntersBattlefieldEvent) event;
        return new TriggerBindings(Map.of(
            "it", new BoundValue.ObjectRef(etb.objectId()),
            "that creature", new BoundValue.ObjectRef(etb.objectId())
        ));
    }
}

record DiesTrigger(
    ObjectFilter filter,
    Map<String, String> bindings
) implements TriggerCondition {}

record BecomesTappedTrigger(
    ObjectFilter filter,
    Map<String, String> bindings
) implements TriggerCondition {}

record SpellCastTrigger(
    ObjectFilter filter,          // "when you cast a creature spell"
    Optional<PlayerSelection> by  // "when an opponent casts"
) implements TriggerCondition {}
```

## Complete Card Examples

### Simple Targeted Spell

```
Murder - 1BB
Instant
Destroy target creature.
```

```java
CardDefinition murder = CardDefinition.builder()
    .name("Murder")
    .manaCost(ManaCost.of("{1}{B}{B}"))
    .type(Type.INSTANT)
    .ability(SpellAbility.of(
        DestroyEffect(ObjectSelection.Targeted(
            filter = Filters.creature(),
            count = 1,
            upTo = false,
            restriction = TargetRestriction.NONE
        ))
    ))
    .build();
```

### Mass Removal

```
Wrath of God - 2WW
Sorcery
Destroy all creatures. They can't be regenerated.
```

```java
CardDefinition wrathOfGod = CardDefinition.builder()
    .name("Wrath of God")
    .manaCost(ManaCost.of("{2}{W}{W}"))
    .type(Type.SORCERY)
    .ability(SpellAbility.of(
        DestroyEffect(
            selection = ObjectSelection.All(Filters.creature()),
            cantRegenerate = true
        )
    ))
    .build();
```

### Triggered Ability with Reference

```
Morbid Opportunist - 2B
Creature - Human Rogue
Whenever one or more other creatures die, draw a card. This ability
triggers only once each turn.
```

```java
CardDefinition morbidOpportunist = CardDefinition.builder()
    .name("Morbid Opportunist")
    .manaCost(ManaCost.of("{2}{B}"))
    .types(Type.CREATURE)
    .subtypes(Subtype.HUMAN, Subtype.ROGUE)
    .power(1).toughness(3)
    .ability(TriggeredAbility.builder()
        .trigger(DiesTrigger(
            filter = Filters.and(Filters.creature(), Filters.another()),
            bindings = Map.of()
        ))
        .effect(DrawEffect(PlayerSelection.YOU, ValueExpression.constant(1)))
        .oncePerTurn(true)
        .build())
    .build();
```

### Trigger with "It" Reference

```
Aura of Silence - 1WW
Enchantment
Artifact and enchantment spells your opponents cast cost 2 more.
Sacrifice ~: Destroy target artifact or enchantment.
```

```java
// For something like:
// "Whenever an artifact becomes tapped, destroy it."

TriggeredAbility.builder()
    .trigger(BecomesTappedTrigger(
        filter = Filters.artifact(),
        bindings = Map.of("it", TriggeredObject.TRIGGERING_PERMANENT)
    ))
    .effect(DestroyEffect(ObjectSelection.Reference("it")))
    .build();
```

### Modal Spell

```
Cryptic Command - 1UUU
Instant
Choose two —
• Counter target spell.
• Return target permanent to its owner's hand.
• Tap all creatures your opponents control.
• Draw a card.
```

```java
CardDefinition crypticCommand = CardDefinition.builder()
    .name("Cryptic Command")
    .manaCost(ManaCost.of("{1}{U}{U}{U}"))
    .type(Type.INSTANT)
    .ability(ModalSpellAbility.builder()
        .chooseCount(2)
        .mode(CounterSpellEffect(ObjectSelection.Targeted(Filters.spell())))
        .mode(ReturnToHandEffect(ObjectSelection.Targeted(Filters.permanent())))
        .mode(TapEffect(ObjectSelection.All(
            Filters.and(Filters.creature(), Filters.controlledBy(PlayerSelection.OPPONENTS))
        )))
        .mode(DrawEffect(PlayerSelection.YOU, ValueExpression.constant(1)))
        .build())
    .build();
```

## Ability Splitting

Rules text is split into individual abilities following these rules:

```
┌───────────────────────────────────────────────────────────────┐
│                  ABILITY SPLITTING RULES                      │
│                                                               │
│  1. Split by newlines first (each line is candidate ability)  │
│                                                               │
│  2. For each line:                                            │
│     │                                                         │
│     ├── If line is comma-separated keywords:                  │
│     │   "Flying, vigilance, trample"                          │
│     │   → Split into 3 separate KeywordAbility objects        │
│     │                                                         │
│     ├── If line starts with keyword + reminder text:          │
│     │   "Flying (This creature can't be blocked...)"          │
│     │   → Single KeywordAbility, strip reminder text          │
│     │                                                         │
│     └── Otherwise:                                            │
│         → Single ability (triggered, activated, or static)    │
│                                                               │
│  Example card: Baneslayer Angel                               │
│  "Flying, first strike, lifelink, protection from Demons      │
│   and from Dragons"                                           │
│  → 5 abilities:                                                │
│    • KeywordAbility(FLYING)                                   │
│    • KeywordAbility(FIRST_STRIKE)                             │
│    • KeywordAbility(LIFELINK)                                 │
│    • ProtectionAbility(Subtype.DEMON)                         │
│    • ProtectionAbility(Subtype.DRAGON)                        │
└───────────────────────────────────────────────────────────────┘
```

### AST Transformation

The parser produces an AST which is then transformed into domain objects:

```java
/** Transforms parse tree nodes into domain objects */
class ASTTransformer {
    private final EffectFactory effectFactory;
    private final SelectionFactory selectionFactory;

    public List<Ability> transform(ParseTree cardText) {
        var abilities = new ArrayList<Ability>();

        for (var abilityNode : cardText.children()) {
            abilities.add(transformAbility(abilityNode));
        }
        return List.copyOf(abilities);  // Immutable
    }

    private Ability transformAbility(ParseTree node) {
        return switch (node.rule()) {
            case "KeywordLine" -> transformKeywords(node);
            case "TriggeredAbility" -> transformTriggered(node);
            case "ActivatedAbility" -> transformActivated(node);
            case "StaticAbility" -> transformStatic(node);
            default -> throw new ParseException("Unknown ability type: " + node.rule());
        };
    }

    private Effect transformEffect(ParseTree node) {
        return switch (node.rule()) {
            case "DestroyEffect" -> new DestroyEffect(
                transformSelection(node.child("Selection"))
            );
            case "DrawEffect" -> new DrawEffect(
                PlayerSelection.YOU,
                transformNumber(node.child("CardCount"))
            );
            // ... etc
        };
    }

    private ObjectSelection transformSelection(ParseTree node) {
        return switch (node.rule()) {
            case "TargetedSelection" -> new ObjectSelection.Targeted(
                transformFilter(node.child("ObjectFilter")),
                1, false, TargetRestriction.NONE
            );
            case "AllSelection" -> new ObjectSelection.All(
                transformFilter(node.child("ObjectFilter"))
            );
            case "ReferenceSelection" -> new ObjectSelection.Reference(
                node.text()  // "it", "that creature", etc.
            );
            case "SelfSelection" -> new ObjectSelection.Self();
            // ... etc
        };
    }
}
```

### Grammar Extensibility

New card patterns are added by extending the grammar:

```peg
# Adding support for "Ward {2}" keyword
KeywordWithCost <- ('equip' / 'cycling' / 'kicker' / 'ward') SP Cost

# Adding support for "mill" effect
SingleEffect   <- ... / MillEffect
MillEffect     <- Selection SP 'mills' SP CardCount
```

## Parsing Flow

```
┌───────────────────────────────────────────────────────────────┐
│              HOW IS A CARD PARSED?                            │
│                                                               │
│  1. CardParser receives oracle text + card data               │
│     │                                                         │
│     ▼                                                         │
│  2. TypeParser extracts types, subtypes, supertypes           │
│     │                                                         │
│     ▼                                                         │
│  3. CostParser parses mana cost                               │
│     │                                                         │
│     ▼                                                         │
│  4. AbilitySplitter splits rules text into ability strings    │
│     │                                                         │
│     ├── Keyword lines split by comma                          │
│     │                                                         │
│     └── Other lines: one ability per line                     │
│     │                                                         │
│     ▼                                                         │
│  5. For each ability string, AbilityParser creates ability:   │
│     │                                                         │
│     ├── KEYWORD → KeywordRecognizer → KeywordAbility          │
│     │                                                         │
│     ├── TRIGGERED → TriggerParser + EffectParser              │
│     │   └── TriggerCondition + Effect                         │
│     │                                                         │
│     ├── ACTIVATED → CostParser + EffectParser                 │
│     │   └── ActivationCost + Effect                           │
│     │                                                         │
│     └── STATIC → StaticEffectParser                           │
│         └── ContinuousEffect or SpellEffect                   │
│     │                                                         │
│     ▼                                                         │
│  6. Immutable CardDefinition assembled with all abilities     │
└───────────────────────────────────────────────────────────────┘
```

## Selection Resolution at Runtime

```
┌───────────────────────────────────────────────────────────────┐
│           HOW IS A SELECTION RESOLVED?                        │
│                                                               │
│  During casting/activation (Targeted only):                   │
│  1. SpellCastingProcess finds all Targeted selections         │
│  2. For each: prompt player to choose legal targets           │
│  3. Choices stored in TargetChoices on stack object           │
│                                                               │
│  During resolution (all selection types):                     │
│  1. Resolver creates ResolutionContext with bindings          │
│  2. For each effect, resolve its ObjectSelection:             │
│     │                                                         │
│     ├── Targeted → get from TargetChoices, recheck legality   │
│     │                                                         │
│     ├── All → query GameState with filter                     │
│     │                                                         │
│     ├── Reference → lookup in TriggerBindings                 │
│     │                                                         │
│     ├── Self → return source object                           │
│     │                                                         │
│     └── Choice → prompt player at resolution time             │
│     │                                                         │
│     ▼                                                         │
│  3. Execute effect on resolved objects                        │
└───────────────────────────────────────────────────────────────┘
```

## Integration with Other Systems

| System                | Role with Card Parsing                              |
|-----------------------|-----------------------------------------------------|
| CardParser            | Entry point, coordinates parsing                    |
| CardDatabase          | Stores parsed CardDefinitions                       |
| ObjectFactory         | Creates runtime objects from CardDefinitions        |
| SpellCastingProcess   | Resolves Targeted selections during casting         |
| Resolver              | Resolves all selections during effect resolution    |
| TriggerRegistry       | Matches TriggerConditions to events                 |
| ContinuousEffectReg.  | Registers static abilities' effects                 |

## Extension: Adding New Effects

To add a new effect type:

```java
// 1. Define the effect record
record TransformEffect(ObjectSelection selection) implements Effect {}

// 2. Register handler with Resolver
class TransformEffectHandler implements EffectHandler<TransformEffect> {
    @Override
    public void execute(TransformEffect effect, ResolutionContext ctx) {
        var objects = ctx.resolve(effect.selection());
        for (var obj : objects) {
            ctx.processor().transform(obj.id());
        }
    }
}

// 3. Register parser pattern with EffectParser
effectParser.register(
    Pattern.compile("transform (.+)"),
    (matcher, ctx) -> new TransformEffect(
        selectionParser.parse(matcher.group(1), ctx)
    )
);
```

## Related Systems

- [Ability System](ability-system.md) - Runtime ability handling
- [Stack System](stack-system.md) - Target selection during casting
- [Action Processing](action-processing.md) - Effect execution
- [Object System](object-system.md) - CardDefinition → GameObject
