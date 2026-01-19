# MTG Engine

A Java implementation of the Magic: The Gathering game engine.

## Overview

This project provides a rules-accurate MTG engine built with modern Java practices. It handles game state management, turn structure, priority, and rule enforcement.

## Modules

| Module | Description |
|--------|-------------|
| **mtg-engine** | Core game engine with rules implementation |
| **mtg-tools** | Tools and utilities for working with the engine |

## Quick Start

```java
// Create the injector with GameModule
var injector = Guice.createInjector(new GameModule());

// Get the game factory
var factory = injector.getInstance(GameFactory.class);

// Create a game
var game = factory.createGame(format, List.of(player1Data, player2Data));
```

## Architecture

### Game Objects

The engine models MTG game objects through a sealed interface hierarchy:

- **GameObject** - Base interface for all game objects
  - **Card** - A card in any zone
  - **Permanent** - A card or token on the battlefield
  - **Spell** - A card or copy on the stack
  - **Token** - A token (not a card)
  - **CardCopy** - A copy of a card
  - **AbilityOnStack** - An activated or triggered ability on the stack

### Dependency Injection

The engine uses Guice for dependency injection:

- `GameModule` - Top-level module providing `GameFactory`
- Each game gets its own child injector
- Each player gets their own scoped injector

## Documentation

- [Architecture Overview](architecture/general.md) - System design and how components interact
- [Game Objects](Game-Objects)
- [Events](Events)
- [Formats](Formats)

## Building

```bash
# Full build with tests
./mvnw clean verify

# Fast build (skip tests)
./mvnw clean package -DskipTests

# Format code
./mvnw spotless:apply
```
