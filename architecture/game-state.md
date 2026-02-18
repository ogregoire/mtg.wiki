# Game State

The game state is the **single, comprehensive entry point** for reading and mutating all game data. From the game state, one can access every zone, every game object, every player's data (life, poison counters, etc.), every permanent's status (tapped, phased out, transformed), and every active continuous effect.

## Design Goals

1. **Complete**: All game data is reachable from `GameState`. No need to go through `Player` to reach zones, or through `Battlefield` to check permanent status. The game state is the root of the entire data model.
2. **Queryable**: Rich query methods for common access patterns: cards in a player's hand, permanents controlled by a player, tapped creatures, phased-out permanents, etc.
3. **Mutable**: Zone changes, status changes, and player data changes are all performed through the game state. It is the authority for all mutations.
4. **Observable**: The game state provides access to the continuous effect registry, so any system can inspect what effects are currently applied and where.

## Current Problems

The current `GameState` interface is a zone aggregator. It delegates to `Player` for life/zones and to `Permanent` for status. This leads to:

- **No central object store**: Game objects are scattered across zones. `findObject(ObjectId)` does a linear scan through every zone. There is no index mapping an `ObjectId` to its object or its location. The game state does not know about all objects — it only knows about zones, and zones only know about their own contents.
- **Fragmented access**: Player data (life, poison, energy) lives on `Player`, not on `GameState`. To check a player's life, you need `gameState.players().get(0).lifeTotal()` rather than a direct query.
- **No continuous effects access**: There is no way to ask the game state "what continuous effects are active?" — this data lives in a separate registry with no link from the game state.
- **No zone-change operations**: To move a permanent to the graveyard, you must interact with individual zone objects. The game state cannot orchestrate zone moves.
- **No status queries**: You cannot ask "which permanents are tapped?" or "is this permanent phased out?" without iterating the battlefield yourself and calling methods on each permanent.
- **Player holds zones**: The `Player` interface owns `library()`, `hand()`, `graveyard()`. The game state discovers these by asking each player. This inverts the ownership — zones are game state data, not player data.

## Proposed Interface

### Core Game State

```java
public interface GameState {

    // --- Players ---

    /// All players in turn order.
    List<Player> players();

    /// The active player (the player whose turn it is).
    Player activePlayer();

    /// Set the active player.
    void setActivePlayer(Player player);

    /// The next player in turn order after the given player.
    Player nextPlayerInTurnOrder(Player current);

    // --- Player data ---

    /// Returns the game data for a player (life total, poison counters, etc.).
    PlayerState playerState(Player player);

    // --- Objects ---

    /// The central object registry. Every game object in the game is here.
    ObjectRegistry objects();

    // --- Zones (shared) ---

    /// The battlefield zone (contains all permanents).
    Battlefield battlefield();

    /// The stack zone (contains spells and abilities).
    Stack stack();

    /// The exile zone.
    Exile exile();

    /// The command zone.
    CommandZone commandZone();

    // --- Zones (per-player) ---

    /// The library for a player.
    Library library(Player player);

    /// The hand for a player.
    Hand hand(Player player);

    /// The graveyard for a player.
    Graveyard graveyard(Player player);

    // --- Continuous effects ---

    /// The registry of all active continuous effects.
    ContinuousEffectRegistry continuousEffects();

    // --- Last known information ---

    /// The last known information tracker.
    LastKnownInformation lastKnownInformation();

    // --- Game end ---

    boolean isGameOver();
    Optional<GameResult> getResult();
    void setResult(GameResult result);

    // --- Mana ---

    /// Empty all mana pools (Rule 500.4).
    void emptyManaPools();
}
```

Note: `findObject(ObjectId)` and `findZone(ObjectId)` are removed from `GameState`. They move to `ObjectRegistry` where they are O(1) lookups instead of linear scans.

### Object Registry

The `ObjectRegistry` is the central store for **every** game object. It is the source of truth for what objects exist and where they are. Zones are secondary views over this data — they provide zone-specific operations (ordering, LIFO, etc.) but the registry is what knows about all objects.

```java
public interface ObjectRegistry {

    // --- Lookup ---

    /// Find an object by ID. O(1).
    Optional<GameObject> findById(ObjectId id);

    /// Find which zone an object is in. O(1).
    Optional<ZoneType> findZone(ObjectId id);

    /// Find which zone an object is in, returning the zone instance. O(1).
    Optional<Zone<?>> findZoneInstance(ObjectId id);

    // --- Registration ---

    /// Register a new object (e.g., card created at game start, token created by effect).
    void register(GameObject object, ZoneType zone);

    /// Update an object's zone location (called during zone changes).
    void updateZone(ObjectId id, ZoneType newZone);

    /// Remove an object entirely (e.g., token ceasing to exist).
    void remove(ObjectId id);

    // --- Queries ---

    /// All objects currently in a specific zone type.
    List<GameObject> inZone(ZoneType zone);

    /// All objects owned by a player.
    List<GameObject> ownedBy(Player player);

    /// All objects in a specific zone owned by a player.
    List<GameObject> inZoneOwnedBy(ZoneType zone, Player player);

    /// Total number of registered objects.
    int size();
}
```

#### How it works

The registry maintains two maps:

```
objectsById:  Map<ObjectId, GameObject>    — every object in the game
zoneIndex:    Map<ObjectId, ZoneType>      — which zone each object is in
```

When a card is created at game start, it is registered in the registry with zone `LIBRARY`. When a permanent enters the battlefield, the registry's zone index is updated from the source zone to `BATTLEFIELD`. When a token ceases to exist, it is removed from the registry entirely.

#### Relationship to zones

Zones and the registry are kept in sync. The registry is the authority for "does this object exist?" and "where is it?". Zones are the authority for zone-specific structure (library ordering, stack LIFO, graveyard ordering):

```
ObjectRegistry (source of truth)
├── objectsById: {id1: Card, id2: Permanent, id3: Spell, ...}
└── zoneIndex:   {id1: LIBRARY, id2: BATTLEFIELD, id3: STACK, ...}

Zones (structural views)
├── Library    → ordered list of ObjectIds (top to bottom)
├── Hand       → set of ObjectIds
├── Battlefield → set of ObjectIds (with controller index)
├── Graveyard  → ordered list of ObjectIds (top to bottom)
├── Stack      → LIFO list of ObjectIds
├── Exile      → set of ObjectIds (with face-down tracking)
└── CommandZone → set of ObjectIds
```

Zone operations that add/remove objects must also update the registry. This happens in one of two ways:

1. **Zone changes through `GameEventProcessor`** (the normal path): The processor updates both the registry and the zones atomically.
2. **Initial setup**: Cards are registered in the registry and added to libraries at game start.

#### What the registry does NOT do

The registry stores objects and their locations. It does not:

- Orchestrate zone changes (that's `GameEventProcessor`)
- Apply replacement effects (that's `ReplacementEffectRegistry`)
- Fire events (that's `EventBus`)
- Track last known information (that's `LastKnownInformation`)

It is a data structure, not a process.

### Player State

`PlayerState` holds all mutable per-player game data. This replaces the life/poison methods currently on `Player`.

```java
public interface PlayerState {

    /// The player this state belongs to.
    Player player();

    // --- Life (Rule 119) ---

    /// Current life total.
    int lifeTotal();

    /// Gain life.
    void gainLife(int amount);

    /// Lose life (for costs/effects, not damage).
    void loseLife(int amount);

    /// Set life total directly.
    void setLifeTotal(int amount);

    // --- Poison counters (Rule 122) ---

    /// Current number of poison counters.
    int poisonCounters();

    /// Add poison counters.
    void addPoisonCounters(int count);

    /// Remove poison counters.
    void removePoisonCounters(int count);

    // --- Energy counters (Rule 122) ---

    /// Current energy counter count.
    int energyCounters();

    /// Add energy counters.
    void addEnergyCounters(int count);

    /// Spend energy counters.
    void spendEnergyCounters(int count);

    // --- Experience counters ---

    /// Current experience counter count.
    int experienceCounters();

    /// Add experience counters.
    void addExperienceCounters(int count);

    // --- Rad counters ---

    /// Current rad counter count.
    int radCounters();

    /// Add rad counters.
    void addRadCounters(int count);

    /// Remove rad counters.
    void removeRadCounters(int count);

    // --- Designations ---

    /// Whether this player is the monarch.
    boolean isMonarch();

    /// Set monarch status.
    void setMonarch(boolean monarch);

    /// Whether this player has the initiative.
    boolean hasInitiative();

    /// Set initiative status.
    void setInitiative(boolean initiative);

    /// Whether this player has the city's blessing.
    boolean hasCitysBlessing();

    /// Set city's blessing status.
    void setCitysBlessing(boolean blessing);

    // --- Game participation ---

    /// Whether this player has left the game.
    boolean hasLeftTheGame();

    /// Mark this player as having left the game.
    void leaveGame();

    // --- Mana pool ---

    /// This player's mana pool.
    ManaPool manaPool();
}
```

### Player (Simplified)

With `PlayerState` absorbing game data, `Player` becomes an identity + choice interface:

```java
public interface Player {

    /// The player's identity data (id, team).
    PlayerData data();

    /// Make a game choice, blocking until the player decides.
    <T> List<T> choose(Choice<T> choice);
}
```

Zones are no longer owned by `Player`. They are owned by `GameState` and indexed by `Player`.

### Continuous Effect Registry

The continuous effect registry is accessible from `GameState`, providing full visibility into what effects are active:

```java
public interface ContinuousEffectRegistry {

    /// Register a continuous effect.
    void register(ContinuousEffect effect, ObjectId source, Timestamp timestamp);

    /// Unregister all effects from a source.
    void unregister(ObjectId source);

    /// All effects active in a specific layer.
    List<RegisteredEffect> effectsInLayer(Layer layer);

    /// All currently registered effects.
    List<RegisteredEffect> allEffects();

    /// All effects originating from a specific source.
    List<RegisteredEffect> effectsFrom(ObjectId source);

    /// All effects that apply to a specific object.
    List<RegisteredEffect> effectsAppliedTo(ObjectId target);

    /// Remove effects whose duration has expired.
    void cleanupExpired(GameState state);

    /// Registered effect record.
    record RegisteredEffect(
        ContinuousEffect effect,
        ObjectId source,
        Timestamp timestamp,
        Duration duration
    ) {}
}
```

## Data Ownership

### Before (Current)

```
Player
├── library()        ← Player owns its zones
├── hand()
├── graveyard()
├── manaPool()
├── lifeTotal()      ← Player owns game data
├── gainLife()
├── loseLife()
└── choose()

GameState
├── battlefield()    ← Shared zones
├── stack()
├── exile()
├── commandZone()
├── library(player)  ← Discovered from Player
├── hand(player)
├── graveyard(player)
├── findObject()
└── lastKnownInformation()
```

### After (Proposed)

```
GameState
├── players()
├── playerState(player)    ← Game data centralized here
│   ├── lifeTotal()
│   ├── poisonCounters()
│   ├── energyCounters()
│   ├── isMonarch()
│   └── manaPool()
│
├── objects()              ← Central object store
│   ├── findById(id)          O(1) lookup
│   ├── findZone(id)          O(1) lookup
│   ├── inZone(zoneType)
│   ├── ownedBy(player)
│   └── register / remove
│
├── battlefield()          ← Zones provide structure (ordering, LIFO, etc.)
├── stack()
├── exile()
├── commandZone()
├── library(player)
├── hand(player)
├── graveyard(player)
│
├── continuousEffects()    ← Effects visible from state
└── lastKnownInformation()

Player                     ← Identity + choice only
├── data()
└── choose()
```

## Access Patterns

The game state should make common access patterns straightforward:

### Finding any object by ID

```java
// O(1) — no zone scanning
Optional<GameObject> obj = state.objects().findById(id);

// Where is this object?
Optional<ZoneType> zone = state.objects().findZone(id);
```

### Getting cards in a player's hand

```java
List<Card> cardsInHand = state.hand(player).cards();
```

### Getting permanents on the battlefield

```java
// All permanents
List<Permanent> all = state.battlefield().all();

// Permanents controlled by a player
List<Permanent> mine = state.battlefield().controlledBy(player);

// Creatures controlled by a player
List<Permanent> creatures = state.battlefield().controlledByOfType(player, Type.CREATURE);
```

### Checking permanent status

```java
Permanent p = ...;
p.isTapped();
p.isPhasedOut();
p.isFaceDown();
p.isFlipped();
```

### Querying active continuous effects

```java
// All active effects
List<RegisteredEffect> effects = state.continuousEffects().allEffects();

// Effects applying to a specific permanent
List<RegisteredEffect> onCreature = state.continuousEffects().effectsAppliedTo(creatureId);

// Effects from a specific source (e.g., an enchantment)
List<RegisteredEffect> fromEnchantment = state.continuousEffects().effectsFrom(enchantmentId);
```

### Player data

```java
int life = state.playerState(player).lifeTotal();
int poison = state.playerState(player).poisonCounters();
boolean monarch = state.playerState(player).isMonarch();
```

## Guice Module Structure

```
Game Injector
├── GameStateModule
│   ├── GameState (singleton)
│   ├── ObjectRegistry (singleton)
│   ├── LastKnownInformation (singleton)
│   └── ContinuousEffectRegistry (singleton)
│
├── SharedZonesModule
│   ├── Battlefield (singleton)
│   ├── Stack (singleton)
│   ├── Exile (singleton)
│   └── CommandZone (singleton)
│
├── PlayerStateModule
│   └── Map<Player, PlayerState>  (per player, created at game setup)
│
└── PlayerZonesModule
    └── Per-player zones (Library, Hand, Graveyard per player)
```

Zones are no longer created in per-player child injectors. They are created centrally and indexed by player in `GameState`.

## Implementation Plan

The migration is split into five phases. Each phase is a self-contained commit that leaves the build green.

### Phase 1: Introduce `PlayerState`

Create `PlayerState` as a new concept alongside the existing `Player`. During this phase, `Player` keeps all its current methods — nothing is removed yet. This is purely additive.

#### Step 1.1: Create the `PlayerState` interface

**Create** `be.imgn.mtg.engine.game.PlayerState` (public API):

```java
public interface PlayerState {
    Player player();

    // Life (Rule 119)
    int lifeTotal();
    void gainLife(int amount);
    void loseLife(int amount);
    void setLifeTotal(int amount);

    // Poison counters (Rule 122)
    int poisonCounters();
    void addPoisonCounters(int count);
    void removePoisonCounters(int count);

    // Energy counters
    int energyCounters();
    void addEnergyCounters(int count);
    void spendEnergyCounters(int count);

    // Experience counters
    int experienceCounters();
    void addExperienceCounters(int count);

    // Rad counters
    int radCounters();
    void addRadCounters(int count);
    void removeRadCounters(int count);

    // Designations
    boolean isMonarch();
    void setMonarch(boolean monarch);
    boolean hasInitiative();
    void setInitiative(boolean initiative);
    boolean hasCitysBlessing();
    void setCitysBlessing(boolean blessing);

    // Game participation
    boolean hasLeftTheGame();
    void leaveGame();

    // Mana
    ManaPool manaPool();
}
```

#### Step 1.2: Create the `DefaultPlayerState` implementation

**Create** `be.imgn.mtg.engine.game.internal.DefaultPlayerState`:

- Constructor takes `Player` and `ManaPool`.
- Life total starts at 20 (same as current `PlayerImpl`).
- Poison/energy/experience/rad counters start at 0.
- Designations start as false.
- `hasLeftTheGame` / `leaveGame()` are new boolean flags (same pattern as current `PlayerImpl.leftTheGame`).
- Life management methods (`gainLife`, `loseLife`, `setLifeTotal`) use the same validation logic as `PlayerImpl` (reject non-positive amounts for gain/lose, etc.).

#### Step 1.3: Add `playerState()` to `GameState`

**Edit** `GameState.java` — add:

```java
PlayerState playerState(Player player);
```

**Edit** `DefaultGameState` — add a `Map<Player, PlayerState>` field, populated in the constructor from a new `Map<Player, PlayerState>` parameter.

#### Step 1.4: Wire into Guice

**Edit** `PlayerModule` — also provide a `PlayerState` singleton:

```java
@Provides @Singleton
PlayerState providePlayerState(Player player, ManaPool manaPool) {
    return new DefaultPlayerState(player, manaPool);
}
```

**Edit** `GameConfigurationModule.providePlayers()` — the child injector now also produces `PlayerState`. Collect both:

```java
@Provides @Singleton
List<Player> providePlayers(Injector injector) { /* unchanged */ }

@Provides @Singleton
Map<Player, PlayerState> providePlayerStates(Injector injector, List<Player> players) {
    // Each player's child injector already has PlayerState bound.
    // Re-fetch from the same child injectors used for players.
}
```

In practice, refactor `providePlayers()` to store child injectors so that `providePlayerStates()` can retrieve `PlayerState` from them. Alternatively, combine into a single provider that returns a record containing both.

**Edit** `GameStateModule.provideGameState()` — accept `Map<Player, PlayerState>` and pass it to `DefaultGameState`.

#### Step 1.5: Tests

- Unit tests for `DefaultPlayerState`: life, poison, energy, experience, rad, designations, leave-game.
- Unit tests for `GameState.playerState()` returning the correct state per player.

---

### Phase 2: Migrate consumers to `PlayerState`

Move all production code away from `Player`'s life/mana methods to `PlayerState`. After this phase, `Player`'s life/mana/zone methods are only called from tests and from `PlayerImpl` itself.

#### Step 2.1: Migrate `CostContext`

**Edit** `CostContext` — add a `PlayerState` field:

```java
public record CostContext(Player player, PlayerState playerState, GameObject source) {}
```

All call sites that construct a `CostContext` must now provide the `PlayerState`. These call sites already have access to `GameState` (which provides `playerState(player)`).

#### Step 2.2: Migrate `ManaCost` default methods

**Edit** `ManaCost.canPay()` and `ManaCost.pay()` — delegate to `PlayerState`:

```java
default boolean canPay(CostContext context) {
    return context.playerState().manaPool().canPayFully(this, context);
}

default void pay(CostContext context) {
    context.playerState().manaPool().payFully(this, context);
}
```

This removes the `canPay(ManaCost, CostContext)` and `pay(ManaCost, CostContext)` delegation through `Player`.

#### Step 2.3: Migrate `DefaultManaPool`

**Edit** `DefaultManaPool.canPayFully()` and `payFully()` — where they currently call `context.player().lifeTotal()` for Phyrexian mana, change to `context.playerState().lifeTotal()`.

#### Step 2.4: Migrate SBAs

The three player-related SBAs (`ZeroLifeSBA`, `PoisonCounterLossSBA`, `EmptyLibraryLossSBA`) are currently stubs. When they are implemented, they use `GameState` (already injected in their constructors):

```java
// ZeroLifeSBA
for (var player : gameState.players()) {
    if (gameState.playerState(player).lifeTotal() <= 0) { ... }
}

// PoisonCounterLossSBA
for (var player : gameState.players()) {
    if (gameState.playerState(player).poisonCounters() >= 10) { ... }
}
```

No need to reach through `Player` for these — `GameState.playerState()` provides everything.

#### Step 2.5: Migrate `GameState.emptyManaPools()`

**Edit** `DefaultGameState.emptyManaPools()` — iterate `playerStates` map and call `playerState.manaPool().empty()` instead of going through `Player`.

#### Step 2.6: Update tests

Update test fixtures that construct `CostContext` to include `PlayerState`. Update mana pool tests that mock `context.player().lifeTotal()` to mock `context.playerState().lifeTotal()` instead.

---

### Phase 3: Strip `Player` and move zone ownership

Now that no production code reaches through `Player` for zones, life, or mana, remove those methods from `Player` and make `GameState` the sole owner.

#### Step 3.1: Remove zone methods from `Player`

**Edit** `Player.java` — remove `library()`, `hand()`, `graveyard()`.

**Edit** `PlayerImpl` — remove the `Library`, `Hand`, `Graveyard` fields and constructor parameters.

**Edit** `PlayerModule.providePlayer()` — no longer inject zones:

```java
@Provides @Singleton
Player providePlayer(ChoiceHandler choiceHandler) {
    return new PlayerImpl(playerData, choiceHandler);
}
```

#### Step 3.2: Remove life/mana methods from `Player`

**Edit** `Player.java` — remove `lifeTotal()`, `gainLife()`, `loseLife()`, `setLifeTotal()`, `manaPool()`, `canPay()`, `pay()`, `hasLeftTheGame()`.

**Edit** `PlayerImpl` — remove life total field, mana pool field, all life/mana/payment methods, `hasLeftTheGame` flag.

`Player` is now:

```java
public interface Player {
    PlayerData data();
    <T> List<T> choose(Choice<T> choice);
}
```

#### Step 3.3: Move zone creation into `GameState`

**Edit** `DefaultGameState` constructor — receive per-player zones directly (not discovered from `Player`):

```java
DefaultGameState(
    Battlefield battlefield, Stack stack, Exile exile, CommandZone commandZone,
    Map<Player, Library> libraries,
    Map<Player, Hand> hands,
    Map<Player, Graveyard> graveyards,
    Map<Player, PlayerState> playerStates,
    LastKnownInformation lki,
    List<Player> players
) { ... }
```

**Edit** `GameConfigurationModule` — collect per-player zones from child injectors and provide them to `GameStateModule`:

```java
@Provides @Singleton
Map<Player, Library> provideLibraries(...) { /* from child injectors */ }

@Provides @Singleton
Map<Player, Hand> provideHands(...) { /* from child injectors */ }

@Provides @Singleton
Map<Player, Graveyard> provideGraveyards(...) { /* from child injectors */ }
```

Alternatively, introduce a `PlayerContext` record to bundle everything from a child injector:

```java
record PlayerContext(Player player, PlayerState state, Library library, Hand hand, Graveyard graveyard) {}
```

Then `GameConfigurationModule` provides `List<PlayerContext>` and `GameStateModule` unpacks it.

#### Step 3.4: Remove `canPay` / `pay` from `Player`

**Edit** `ManaCost.canPay()` / `pay()` — these were already migrated in Phase 2 to go through `PlayerState`. Verify `Player.canPay()` and `Player.pay()` no longer exist.

#### Step 3.5: Update all tests

- `PlayerImplTest` — strip tests for zones, life, mana payment (these are now in `DefaultPlayerStateTest`).
- `DefaultGameStateTest` — update constructor calls (no longer discovers zones from players).
- `GameStateModuleTest` — update module wiring tests.
- Mana pool tests — update `CostContext` construction.

---

### Phase 4: Expose continuous effects

This phase adds `continuousEffects()` to `GameState`. It can be done independently of Phases 1–3, or after them.

#### Step 4.1: Create `ContinuousEffectRegistry` interface

**Create** `be.imgn.mtg.engine.layer.ContinuousEffectRegistry` (public API):

```java
public interface ContinuousEffectRegistry {
    void register(ContinuousEffect effect, ObjectId source, Timestamp timestamp);
    void unregister(ObjectId source);
    List<RegisteredEffect> effectsInLayer(Layer layer);
    List<RegisteredEffect> allEffects();
    List<RegisteredEffect> effectsFrom(ObjectId source);
    List<RegisteredEffect> effectsAppliedTo(ObjectId target);
    void cleanupExpired(GameState state);

    record RegisteredEffect(
        ContinuousEffect effect, ObjectId source,
        Timestamp timestamp, Duration duration
    ) {}
}
```

#### Step 4.2: Create stub implementation

**Create** `be.imgn.mtg.engine.layer.internal.DefaultContinuousEffectRegistry`:

Returns empty lists for all queries. This allows the interface to be wired in immediately, with real behavior added when the layer system is implemented.

#### Step 4.3: Add to `GameState`

**Edit** `GameState.java` — add `ContinuousEffectRegistry continuousEffects()`.

**Edit** `DefaultGameState` — accept `ContinuousEffectRegistry` in constructor.

**Edit** `GameStateModule` — bind and inject `ContinuousEffectRegistry`.

### Phase 5: Introduce `ObjectRegistry`

Add a central object store so that every game object is reachable from `GameState` via O(1) lookup. This phase can be done independently of Phases 1–3 (it only depends on the existing `GameObject` and zone types).

#### Step 5.1: Create the `ObjectRegistry` interface

**Create** `be.imgn.mtg.engine.state.ObjectRegistry` (public API):

```java
public interface ObjectRegistry {
    Optional<GameObject> findById(ObjectId id);
    Optional<ZoneType> findZone(ObjectId id);
    Optional<Zone<?>> findZoneInstance(ObjectId id);

    void register(GameObject object, ZoneType zone);
    void updateZone(ObjectId id, ZoneType newZone);
    void remove(ObjectId id);

    List<GameObject> inZone(ZoneType zone);
    List<GameObject> ownedBy(Player player);
    List<GameObject> inZoneOwnedBy(ZoneType zone, Player player);
    int size();
}
```

#### Step 5.2: Create the `DefaultObjectRegistry` implementation

**Create** `be.imgn.mtg.engine.state.internal.DefaultObjectRegistry`:

- Two internal maps: `Map<ObjectId, GameObject>` and `Map<ObjectId, ZoneType>`.
- `findById` and `findZone` are simple map lookups — O(1).
- `register` adds to both maps; `remove` removes from both; `updateZone` updates the zone map.
- `inZone`, `ownedBy`, `inZoneOwnedBy` filter over the maps. Can add secondary indexes later if performance matters.

#### Step 5.3: Add `objects()` to `GameState`

**Edit** `GameState.java` — add:

```java
ObjectRegistry objects();
```

**Edit** `DefaultGameState` — accept `ObjectRegistry` in constructor; implement `objects()`.

**Remove** `findObject(ObjectId)` and `findZone(ObjectId)` from `GameState`. These are replaced by `objects().findById(id)` and `objects().findZone(id)`.

#### Step 5.4: Migrate callers of `findObject` and `findZone`

**Edit** all call sites of `gameState.findObject(id)` → `gameState.objects().findById(id)`.

**Edit** all call sites of `gameState.findZone(id)` → `gameState.objects().findZoneInstance(id)`.

These are currently in `DefaultGameState` itself and in test code.

#### Step 5.5: Register objects at game setup

The game setup code that creates cards and adds them to libraries must also register each card in the registry:

```java
for (var card : deck) {
    registry.register(card, ZoneType.LIBRARY);
    library.putOnBottom(card);
}
```

#### Step 5.6: Keep registry in sync during zone changes

Zone changes go through `GameEventProcessor`. The processor (or its resolvers) must call `registry.updateZone(id, newZone)` whenever an object moves zones, and `registry.remove(id)` when a token ceases to exist.

This is additive — existing zone operations continue to work, and the registry is updated alongside them. The registry does not replace zones; it supplements them with a global index.

#### Step 5.7: Wire into Guice

**Edit** `GameStateModule` — provide `ObjectRegistry` singleton:

```java
@Provides @Singleton
ObjectRegistry provideObjectRegistry() {
    return new DefaultObjectRegistry();
}
```

#### Step 5.8: Tests

- Unit tests for `DefaultObjectRegistry`: register, find, updateZone, remove, queries.
- Integration test: register cards at game start, verify they can be found.
- Verify `GameState.objects()` returns the registry.

---

## Summary of File Changes

### New files

| File | Phase | Description |
|------|-------|-------------|
| `game/PlayerState.java` | 1 | Public interface for per-player game data |
| `game/internal/DefaultPlayerState.java` | 1 | Implementation |
| `game/internal/DefaultPlayerStateTest.java` | 1 | Tests |
| `state/ObjectRegistry.java` | 5 | Public interface for central object store |
| `state/internal/DefaultObjectRegistry.java` | 5 | Implementation |
| `state/internal/DefaultObjectRegistryTest.java` | 5 | Tests |
| `layer/ContinuousEffectRegistry.java` | 4 | Public interface for continuous effects |
| `layer/internal/DefaultContinuousEffectRegistry.java` | 4 | Stub implementation |

### Modified files

| File | Phase | Change |
|------|-------|--------|
| `state/GameState.java` | 1, 4, 5 | Add `playerState()`, `continuousEffects()`, `objects()`; remove `findObject()`, `findZone()` |
| `state/internal/DefaultGameState.java` | 1, 3, 5 | Accept PlayerState map, zone maps, ObjectRegistry |
| `state/internal/GameStateModule.java` | 1, 3, 4, 5 | Wire PlayerState, zone maps, ContinuousEffectRegistry, ObjectRegistry |
| `game/internal/PlayerModule.java` | 1, 3 | Provide PlayerState; stop injecting zones into Player |
| `game/internal/GameConfigurationModule.java` | 1, 3 | Collect PlayerState/zones from child injectors |
| `cost/CostContext.java` | 2 | Add `playerState` field |
| `mana/ManaCost.java` | 2 | Delegate to `playerState().manaPool()` |
| `mana/internal/DefaultManaPool.java` | 2 | Use `context.playerState().lifeTotal()` |
| `game/Player.java` | 3 | Remove zone/life/mana methods |
| `game/internal/PlayerImpl.java` | 3 | Remove zone/life/mana fields and logic |
| `turn/internal/sba/ZeroLifeSBA.java` | 2 | Use `gameState.playerState(player)` |
| `turn/internal/sba/PoisonCounterLossSBA.java` | 2 | Use `gameState.playerState(player)` |

### Test files updated

| File | Phase |
|------|-------|
| `game/internal/PlayerImplTest.java` | 3 |
| `state/internal/DefaultGameStateTest.java` | 1, 3, 5 |
| `state/GameStateTest.java` | 1, 3, 5 |
| `state/internal/GameStateModuleTest.java` | 1, 3, 5 |
| `mana/internal/DefaultManaPoolTest.java` | 2 |
| `mana/internal/DefaultManaPoolEdgeCasesTest.java` | 2 |

## Related Systems

- [Zone System](zone-system.md) — Zone types and interfaces
- [Object System](object-system.md) — Game object hierarchy
- [Layer System](layer-system.md) — Continuous effects and characteristics calculation
- [Event System](event-system.md) — Event notification
- [Action Processing](action-processing.md) — Game event processing pipeline
