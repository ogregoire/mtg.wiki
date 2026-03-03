# Trigger System

This document catalogs all **trigger conditions** found in MTG — the events that cause triggered abilities to fire. For how triggers are detected and processed, see [Event System](event-system.md) and [Action Processing](action-processing.md).

## Trigger Words (Rule 603.1)

| Word | Semantics |
|---|---|
| **when** | Fires once (one-shot events: ETB, death, zone changes) |
| **whenever** | Fires every time the event recurs |
| **at** | Fires at a specific moment in the turn structure |

## Key Rules

| Rule | Behavior |
|---|---|
| 603.2b | "At the beginning of" triggers fire when the phase/step begins |
| 603.2e | "Becomes" triggers fire only on the state transition, not if already in that state |
| 603.2g | Prevented or replaced events do not trigger |
| 603.4 | Intervening "if" clause checked both on triggering and on resolution |
| 603.6 | Zone-change triggers |
| 603.7 | Delayed triggered abilities (contain when/whenever/at, but not at the start of the ability text) |
| 603.8 | State triggers — fire when a static game state becomes true; re-trigger if still true after leaving the stack |
| 603.10 | Look-back-in-time exceptions for zone-change, phase-out, unattach, control-loss, counter triggers |
| 603.12 | Reflexive triggered abilities ("when you do") — checked immediately after creation |
| 700.1 | One "happening" may be one event for one trigger and multiple events for another |

---

## 1. Phase/Step Triggers

| Condition |
|---|
| At the beginning of your upkeep |
| At the beginning of each player's upkeep |
| At the beginning of each opponent's upkeep |
| At the beginning of the next upkeep |
| At the beginning of your draw step |
| At the beginning of each player's draw step |
| At the beginning of combat on your turn |
| At the beginning of each combat |
| At the beginning of your second main phase |
| At the beginning of each player's first main phase |
| At the beginning of your end step |
| At the beginning of each player's end step |
| At the beginning of the next end step |
| At end of combat |
| At the beginning of the next cleanup step |

## 2. Zone-Change Triggers — Enters

| Condition | Notes |
|---|---|
| When [this permanent] enters | ETB: self |
| When [this permanent] enters, if [condition] | Conditional ETB (e.g., "if kicked") |
| Whenever a creature you control enters | |
| Whenever another creature enters | |
| Whenever another nontoken creature you control enters | |
| Whenever a nontoken creature an opponent controls enters | |
| Whenever a land enters under your control | Landfall |
| Whenever a land enters under an opponent's control | |
| Whenever a token you control enters | |
| Whenever a planeswalker you control enters | |
| Whenever a permanent you control enters tapped | |
| Whenever one or more creatures you control enter | Batch ETB |
| Whenever a Vehicle you control enters | |
| Whenever a face-down permanent you control enters | |
| Whenever a permanent of the chosen type enters | Named type |

## 3. Zone-Change Triggers — Leaves / Dies

| Condition | Notes |
|---|---|
| When [this creature] dies | Rule 700.4 |
| When [this creature] dies, if [condition] | Conditional death |
| Whenever a creature dies | Any creature |
| Whenever a creature you control dies | |
| Whenever another creature dies | Excludes self |
| Whenever a nontoken creature you control dies | |
| Whenever another nontoken creature you control dies | |
| Whenever a creature or planeswalker you control dies | |
| Whenever a nontoken creature an opponent controls dies | |
| Whenever a creature dealt damage by [this] this turn dies | Damage-linked |
| Whenever a nontoken modified creature you control dies | |
| Whenever a nontoken creature you control with a +1/+1 counter on it dies | Counter filter |
| Whenever a permanent you control is put into a graveyard | |
| Whenever a nontoken artifact you control is put into a graveyard | |
| Whenever a land is put into a graveyard from the battlefield | |
| When [this permanent] leaves the battlefield | |
| Whenever a permanent you control leaves the battlefield | |
| Whenever another nontoken permanent you control leaves the battlefield | |
| Whenever a token you control leaves the battlefield | |
| Whenever one or more creatures leave the battlefield without dying | |
| Whenever cards leave your graveyard | |
| Whenever a face-down creature you control dies | |

## 4. Combat Triggers

### 4a. Attack Triggers

| Condition |
|---|
| Whenever [this creature] attacks |
| Whenever [this creature] attacks and isn't blocked |
| Whenever [this creature] attacks while saddled |
| Whenever a creature you control attacks |
| Whenever one or more creatures you control attack |
| Whenever you attack |
| Whenever you attack with one or more [type] creatures |
| Whenever you attack with one or more equipped creatures |
| Whenever you attack with one or more legendary creatures |
| Whenever you attack with one or more creatures with power 4 or greater |
| Whenever you attack with three or more creatures |
| Whenever you attack a player |
| Whenever a creature you control attacks alone |
| Whenever a [type] you control attacks alone |
| Whenever a player attacks |
| Whenever another creature attacks |
| Whenever a Vehicle you control attacks |
| Whenever [this creature] enters or attacks |

### 4b. Block Triggers

| Condition |
|---|
| Whenever [this creature] blocks |
| Whenever [this creature] blocks or becomes blocked |
| Whenever [this creature] becomes blocked |
| Whenever [this creature] becomes blocked by a creature |

### 4c. Combat Damage

| Condition |
|---|
| Whenever [this creature] deals combat damage to a player |
| Whenever [this creature] deals combat damage to an opponent |
| Whenever [this creature] deals combat damage |
| Whenever one or more creatures you control deal combat damage to a player |
| Whenever one or more [type] you control deal combat damage to a player |
| Whenever equipped creature deals combat damage to a player |
| Whenever enchanted creature deals combat damage to a player |

### 4d. General Damage

| Condition |
|---|
| Whenever [this creature] deals damage to a player |
| Whenever [this creature] deals damage to a creature |
| Whenever [this creature] deals damage to one or more creatures |
| Whenever [this creature] deals damage |
| Whenever a source deals damage to [this creature] |
| Whenever a source deals damage to you |
| Whenever a permanent you control is dealt damage |
| Whenever a creature or planeswalker an opponent controls is dealt excess damage |
| Whenever enchanted creature is dealt damage |

## 5. Spell/Ability Triggers

### 5a. You Cast a Spell

| Condition |
|---|
| When you cast this spell |
| Whenever you cast a spell |
| Whenever you cast a creature spell |
| Whenever you cast a noncreature spell |
| Whenever you cast an instant or sorcery spell |
| Whenever you cast an instant or sorcery spell from your hand |
| Whenever you cast a spell from your graveyard |
| Whenever you cast a spell from exile |
| Whenever you cast a spell from anywhere other than your hand |
| Whenever you cast a multicolored spell |
| Whenever you cast a spell with mana value N or greater |
| Whenever you cast a spell that's one or more colors |
| Whenever you cast a spell that targets one or more creatures you control |
| Whenever you cast a [creature type] spell |

### 5b. Opponent/Any Player Casts

| Condition |
|---|
| Whenever a player casts a spell |
| Whenever an opponent casts a spell |
| Whenever an opponent casts a creature spell |
| Whenever an opponent casts an instant or sorcery spell |
| Whenever an opponent casts a noncreature spell |

### 5c. Spell/Ability Interaction

| Condition |
|---|
| Whenever a spell or ability you control counters a spell |
| Whenever a spell you've cast is countered |
| Whenever a spell or ability an opponent controls causes you to discard |
| Whenever a spell deals damage |

### 5d. Targeting

| Condition |
|---|
| Whenever [this] becomes the target of a spell or ability |
| Whenever [this] becomes the target of a spell or ability an opponent controls |
| Whenever a permanent you control becomes the target of a spell or ability an opponent controls |
| Whenever [this] becomes the target of a spell or ability for the first time each turn |
| Whenever [this] becomes the target of an Aura spell |

### 5e. Activated Abilities

| Condition |
|---|
| Whenever you activate an ability of an artifact or creature (non-mana) |
| Whenever you activate a loyalty ability |
| Whenever you activate a boast/exhaust/ninjutsu/outlast ability |
| Whenever an opponent activates an ability of an artifact |

## 6. Player Action Triggers

### 6a. Draw

| Condition |
|---|
| Whenever you draw a card |
| Whenever you draw your second card each turn |
| Whenever you draw your third card each turn |
| Whenever an opponent draws a card |
| Whenever a player draws a card |

### 6b. Discard

| Condition |
|---|
| Whenever you discard a card |
| Whenever you discard one or more cards |
| Whenever you discard a creature card |
| Whenever you discard a land card |
| Whenever you discard a nonland card |
| Whenever an opponent discards a card |

### 6c. Life Gain / Loss

| Condition |
|---|
| Whenever you gain life |
| Whenever you gain life for the first time each turn |
| Whenever you lose life |
| Whenever you lose life for the first time each turn |
| Whenever you pay life |
| Whenever an opponent loses life |

### 6d. Land Play

| Condition |
|---|
| Whenever you play a land |
| Whenever you play a land from exile |
| Whenever an opponent plays a land |

### 6e. Sacrifice

| Condition |
|---|
| Whenever you sacrifice a permanent |
| Whenever you sacrifice another creature |
| Whenever you sacrifice one or more creatures |
| Whenever you sacrifice a token |
| Whenever you sacrifice an artifact |
| Whenever you sacrifice a land |
| Whenever you sacrifice one or more Food/Blood/Clue tokens |

### 6f. Mana Production

| Condition |
|---|
| Whenever you tap a land for mana |
| Whenever you tap a [land type] for mana |
| Whenever you tap a creature for mana |
| Whenever you tap a nonland permanent for mana |
| Whenever you tap an artifact token for mana |

### 6g. Library Search

| Condition |
|---|
| Whenever an opponent searches their library |

## 7. Counter Triggers

| Condition |
|---|
| Whenever a counter is put on a creature you control |
| Whenever you put a counter on a creature you control |
| Whenever one or more +1/+1 counters are put on a permanent you control |
| Whenever one or more -1/-1 counters are put on a creature |
| When the Nth lore counter is put on [this Saga] |
| When the last time/defense counter is removed from [this permanent] |

## 8. Token Creation

| Condition |
|---|
| Whenever you create a token |
| Whenever you create one or more tokens |

## 9. Keyword Action Triggers

| Keyword | Condition |
|---|---|
| Cycling | Whenever you cycle a card |
| Cycling | Whenever you cycle or discard a card |
| Scry | Whenever you scry |
| Surveil | Whenever you surveil |
| Scry/Surveil | Whenever you scry or surveil |
| Investigate | Whenever you investigate for the first time each turn |
| Proliferate | Whenever you proliferate |
| Clash | Whenever you clash / clash and win |
| Foretell | Whenever you foretell a card |
| Die Roll | Whenever you roll a die / one or more dice |
| Die Roll | Whenever you roll a [specific number] or higher |
| Fight | Whenever this creature fights |
| Complete Dungeon | Whenever you complete a dungeon |
| Initiative | Whenever you take the initiative |

## 10. State-Change Triggers ("becomes...")

These fire only on the transition, not if the state already exists (Rule 603.2e).

| Condition |
|---|
| Whenever [a permanent] becomes tapped |
| Whenever [a permanent] becomes untapped |
| Whenever [this permanent] becomes attached/unattached |
| Whenever this creature becomes monstrous |
| Whenever a permanent you control transforms |
| Whenever a permanent you control is turned face up |

## 11. State Triggers (Rule 603.8)

Fire when a game state condition becomes true. Re-trigger if still true after leaving the stack.

| Condition |
|---|
| Whenever you have no cards in hand |
| When [game state condition is met] (devotion threshold, permanent count, etc.) |

## 12. Player Leaves Game

| Condition |
|---|
| When a player loses the game |

## 13. Reflexive Triggers (Rule 603.12)

| Condition |
|---|
| When you do (after a choice or action) |

---

## Variation Axes

The three main axes of variation across all trigger conditions:

1. **Event type** — what happens (damage, death, cast, enter, tap, etc.)
2. **Subject filter** — who/what (you, opponent, any player; creature type; token/nontoken; modified; legendary; etc.)
3. **Frequency modifier** — how often (first time each turn, during your turn, once per combat, etc.)

## Related Systems

- [Event System](event-system.md) — EventBus, event types, cause tracking
- [Action Processing](action-processing.md) — How triggers are detected and put on the stack
- [Ability System](ability-system.md) — Triggered ability representation
- [Combat System](combat-system.md) — Combat-specific trigger timing (Rules 508.3, 509.3, 510.3)
- [Turn Tracker](turn-tracker.md) — Phase/step timing for "at the beginning of" triggers
