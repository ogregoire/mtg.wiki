# Tools

The MTG Tools module provides a command-line interface for working with Magic: The Gathering card data. It allows you to search through the complete catalog of MTG cards, explore their Oracle text, check format legalities, and find printings across different sets.

Rather than relying on an internet connection for every query, the tools maintain a local database synchronized with Scryfall's comprehensive card data. This approach offers fast, offline-capable searches while ensuring you always have access to up-to-date card information when you choose to sync.

The interface is designed to feel natural for players and developers alike. You can search by card name, filter by color or type, find cards legal in specific formats, or locate that obscure ruling you need for a Commander game.

## Prerequisites

Before using the card search command, you need to set up your local database:

1. **Start the database server** (recommended for concurrent access):
   ```bash
   ./mtg db start
   ```

2. **Sync card data from Scryfall** (required on first use):
   ```bash
   ./mtg db sync
   ```
   This downloads bulk data from Scryfall and populates the local H2 database. The initial sync may take several minutes.

## Card Search Command

```bash
./mtg card [options]
```

### Options

| Option | Short | Description |
|--------|-------|-------------|
| `--name <pattern>` | `-n` | Card name to search (default: `*` for all cards) |
| `--colors <colors>` | `-c` | Filter by card color (comma-separated) |
| `--color-id <colors>` | | Filter by color identity (comma-separated) |
| `--type <type>` | `-t` | Filter by type line |
| `--oracle <pattern>` | `-o` | Filter by oracle text |
| `--set <pattern>` | `-s` | Filter by set name |
| `--format <name>` | `-f` | Filter by format legality |
| `--dfc [yes\|no]` | | Filter double-faced cards |
| `--page <n>` | `-p` | Page number (default: 1) |

### Wildcards

Use `*` for wildcard matching in patterns:
- `--name "Lightning*"` matches "Lightning Bolt", "Lightning Helix", etc.
- `--name "*Bolt*"` matches any card with "Bolt" in the name
- `--set "Zendikar*"` matches "Zendikar", "Zendikar Rising", etc.

## Examples

### Basic Search

```bash
# Show details for a specific card
./mtg card --name "Lightning Bolt"

# Search for cards with "Bolt" in the name
./mtg card --name "*Bolt*"

# List all cards (paginated)
./mtg card
```

### Filtering by Color

```bash
# Find red cards
./mtg card --colors red

# Find blue and white cards (must have both colors)
./mtg card --colors blue,white

# Using color abbreviations
./mtg card --colors u,w
```

**Color values:** `white`/`w`, `blue`/`u`, `black`/`b`, `red`/`r`, `green`/`g`

### Color vs Color Identity

```bash
# Find cards that ARE red (actual card color)
./mtg card --colors red

# Find cards with red in their color identity (for Commander)
./mtg card --color-id red

# Find 5-color identity cards (like Bringer cycle)
./mtg card --color-id w,u,b,r,g
```

### Filtering by Type

```bash
# Find all creatures
./mtg card --type creature

# Find legendary creatures
./mtg card --type legendary,creature

# Find Human creatures (subtypes require wildcards)
./mtg card --type "*Human*"

# Find legendary planeswalkers
./mtg card --type legendary,planeswalker
```

**Valid card types:** artifact, battle, creature, enchantment, instant, land, planeswalker, sorcery, kindred, tribal, dungeon, conspiracy, phenomenon, plane, scheme, vanguard

**Valid supertypes:** basic, legendary, ongoing, snow, world, host, elite

### Filtering by Oracle Text

```bash
# Find cards that draw cards
./mtg card --oracle "*draw a card*"

# Find cards with "enters the battlefield" triggers
./mtg card --oracle "*enters the battlefield*"

# Combine with type filter
./mtg card --type creature --oracle "*draw a card*"
```

### Filtering by Format

```bash
# Find cards legal in Modern
./mtg card --format modern

# Find Dragons legal in Modern
./mtg card --name "*Dragon*" --format modern

# Find cards legal in Commander
./mtg card --format commander
```

### Filtering by Set

```bash
# Find cards from Dominaria
./mtg card --set "Dominaria"

# Find cards from any Zendikar set
./mtg card --set "Zendikar*"

# Find cards from Double Masters sets
./mtg card --set "*Double Masters*"
```

### Double-Faced Cards

```bash
# Find all double-faced cards
./mtg card --dfc

# Find transform creatures
./mtg card --type creature --dfc

# Exclude double-faced cards
./mtg card --type creature --dfc no
```

### Pagination

```bash
# View page 2 of results
./mtg card --name "*Dragon*" --page 2

# Results show 20 cards per page
```

### Combined Filters

```bash
# Red creatures in Modern that deal damage
./mtg card --type creature --colors red --format modern --oracle "*damage*"

# Legendary creatures with 5-color identity for Commander
./mtg card --type legendary,creature --color-id w,u,b,r,g

# Blue instants that draw cards, legal in Legacy
./mtg card --type instant --colors blue --oracle "*draw*" --format legacy
```

## Output Format

### Single Card Display

When a single card matches (or exact name match), full details are shown:

```
Lightning Bolt  {R}
Instant

Lightning Bolt deals 3 damage to any target.

Color Identity: Red

Format Legalities:
  Legal: Modern, Legacy, Vintage, Pauper, Commander
  Not Legal: Standard, Pioneer

Printed in 50 sets (20 shown):
  - Double Masters 2022 (2X2)
  - Jumpstart 2022 (J22)
  ...

Rulings:
  [2004-10-04] Lightning Bolt deals 3 damage...

Links:
  Scryfall: https://scryfall.com/card/2x2/117
  Gatherer: https://gatherer.wizards.com/...
```

### Double-Faced Card Display

DFCs are shown side-by-side:

```
Delver of Secrets  {U}                   | Insectile Aberration
Creature — Human Wizard                  | Creature — Human Insect
                                         |
At the beginning of your upkeep,         | Flying
look at the top card of your             |
library...                               |
                                         |
1/1                                      | 3/2
```

### Search Results

Multiple matches show a paginated list:

```
Found 47 cards (page 1 of 3)

  Lightning Bolt  {R}
    Instant
    -> ./mtg card --name "Lightning Bolt"

  Searing Bolt  {1}{R}
    Instant
    -> ./mtg card --name "Searing Bolt"

Next page: ./mtg card --name "*Bolt*" --page 2
```

## Cautions

### Database Must Be Synced

The card command requires a populated database. If you see "No cards found" for common cards, run:
```bash
./mtg db sync
```

### Wildcard Shell Expansion

Always quote arguments containing `*` to prevent shell expansion:
```bash
# Correct
./mtg card --name "*Bolt*"

# Wrong - shell will expand * to filenames
./mtg card --name *Bolt*
```

### Type Validation

Invalid type names are rejected. Use wildcards for subtypes:
```bash
# Wrong - "Human" is a subtype, not a card type
./mtg card --type Human

# Correct - use wildcards for subtypes
./mtg card --type "*Human*"
```

### Color vs Color Identity

- `--colors` filters by the card's actual color (mana cost color indicators)
- `--color-id` filters by color identity (includes mana symbols in rules text)

Example: [[Bringer of the Green Dawn]] is green (`--colors green`) but has WUBRG color identity (`--color-id w,u,b,r,g`).

### Format Filter Behavior

The `--format` filter shows cards that are **legal or restricted** in that format. Banned cards are excluded.

### Case Insensitivity

All searches are case-insensitive:
```bash
./mtg card --name "lightning bolt"  # Works
./mtg card --name "LIGHTNING BOLT"  # Also works
```

### Database Concurrency

For best results when running multiple commands simultaneously, start the database server:
```bash
./mtg db start
```

This enables TCP server mode. Without the server, direct file access uses AUTO_SERVER mode which has some limitations.

## Database Commands

| Command | Description |
|---------|-------------|
| `./mtg db start` | Start the H2 TCP server |
| `./mtg db stop` | Stop the H2 TCP server |
| `./mtg db status` | Check server status |
| `./mtg db sync` | Sync data from Scryfall |

## Rules Command

The rules command provides access to the MTG Comprehensive Rules, including rule lookup, keyword search, full-text search, and glossary access.

```bash
./mtg rules [query] [options]
```

### Prerequisites

On first use, the rules are automatically downloaded from Wizards of the Coast. You can force a re-sync at any time:

```bash
./mtg rules --sync
```

### Options

| Option | Short | Description |
|--------|-------|-------------|
| `--search <query>` | `-s` | Full-text search in rules |
| `--glossary <term>` | `-g` | Look up a glossary term |
| `--extended` | `-e` | Show cross-references for keyword lookups |
| `--sync` | | Force re-sync from Wizards of the Coast |
| `--version` | `-v` | Show current rules version info |

### Query Types

The rules command accepts different types of queries:

- **Rule number**: Show the rule and all its sub-rules (e.g., `702.9`, `104.3a`)
- **Section number**: Show section overview (e.g., `702`)
- **Keyword name**: Show keyword ability rules (e.g., `flying`, `trample`)

### Examples

#### Rule Number Lookup

```bash
# Show rule 702.9 (Flying) and all sub-rules
./mtg rules 702.9

# Show specific sub-rule
./mtg rules 104.3a

# Show section 702 (Keyword Abilities) overview
./mtg rules 702
```

#### Keyword Ability Lookup

```bash
# Show Flying rules
./mtg rules flying

# Show Trample rules with cross-references
./mtg rules trample --extended
```

#### Full-Text Search

```bash
# Search for rules containing "damage"
./mtg rules --search "damage"

# Search for ETB triggers
./mtg rules --search "enters the battlefield"
```

#### Glossary Lookup

```bash
# Look up "mana value" definition
./mtg rules --glossary "mana value"

# Look up "permanent" definition
./mtg rules --glossary "permanent"
```

#### Sync Operations

```bash
# Force re-sync rules from Wizards
./mtg rules --sync

# Show current rules version
./mtg rules --version
```

### Output Formats

#### Keyword Lookup

```
702.9. Flying
702.9a Flying is an evasion ability.
702.9b A creature with flying can't be blocked except by creatures with flying and/or reach.
702.9c Multiple instances of flying on the same creature are redundant.

To see cards with flying, run: ./mtg card --oracle "*flying*"
```

#### Extended Keyword Lookup (--extended)

```
702.9. Flying
702.9a Flying is an evasion ability.
702.9b A creature with flying can't be blocked except by creatures with flying and/or reach.
702.9c Multiple instances of flying on the same creature are redundant.

Cross-references:
  702.17b (Horsemanship) - ./mtg rules 702.17b
  702.43 (Reach) - ./mtg rules 702.43
  509.1b (Declare Blockers) - ./mtg rules 509.1b

To see cards with flying, run: ./mtg card --oracle "*flying*"
```

#### Search Results

```
Search results for "damage":

104.3a [Game Concepts]
  ...player who would be dealt damage...
  -> ./mtg rules 104.3a

120.1 [Damage]
  Objects can deal damage to creatures, planeswalkers, battles, and players...
  -> ./mtg rules 120.1
```

#### Glossary Lookup

```
Mana Value
The total amount of mana in a mana cost, regardless of color...
```

### Cautions

#### Rules Sync

The rules are downloaded from Wizards of the Coast. If the sync fails, it may be due to:

- Network connectivity issues
- Changes in the rules file URL format
- The rules file not being available yet for the current date

If sync fails, you can try again later with `--sync`.

#### Case Insensitivity

All rule lookups and searches are case-insensitive:

```bash
./mtg rules flying    # Works
./mtg rules Flying    # Also works
./mtg rules FLYING    # Also works
```

#### Keyword vs Search

If a keyword is not recognized (not in section 702), the command automatically falls back to a full-text search.

## Data Storage

Data is stored in platform-specific locations:

| Platform | Database Location |
|----------|------------------|
| macOS | `~/Library/Application Support/mtg-engine/` |
| Linux | `~/.local/share/mtg-engine/` |
| Windows | `%LOCALAPPDATA%\mtg-engine\` |
