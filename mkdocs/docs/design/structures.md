# Structures Specification

## Overview

Structures are placeable objects that occupy tiles on the map. They provide functionality ranging from blocking movement to performing work.

## Core Concepts

### Structure

A structure occupies **one or more tiles** on the map. A tile cannot contain more than one structure.

Properties:
- **Position** - Tile(s) occupied
- **Components** - List of functional components attached
- **StructureType** - Categorizes the structure (Wall, StorageBox, Workstation, etc.)

### Components

Components are functional pieces attached to a structure. A structure may have zero or more components:

| Component | Function |
|-----------|----------|
| Inventory | Holds items + declares provides/demands |
| TaskExecutor | Defines what task happens here (mining, charging, crafting) |
| *(future)* | PowerRelay, SignalTower, etc. |

**Wall** = Structure with no components, `IsBlocked=true`

### Structure Types

```
StructureType
├── Wall                 // No components, blocks movement
├── StorageBox          // Inventory only (passive storage)
├── Workstation         // TaskExecutor + Inventory
│   ├── CoalMine        // Preset: MineCoal recipe
│   ├── Charger         // Preset: ConsumeFuel recipe
│   └── Assembler (future)  // Configurable recipe
└── (future)
    ├── PowerRelay      // Power component
    └── SignalTower     // Signal component
```

## Structure Instance

```
```rust
// Structure entity components:
// - Entity (implicit, the entity ID)
// - Structure (marker component)
// - StructureType (enum)
// - Position
// - BlocksMovement (marker for walls, workstations)
// - TaskExecutor (for workstations)
// - Inventory (for storage and workstations)
```
```

## Component Definitions

### Inventory

Holds items and declares what this structure provides/needs (for logistics):

```
```rust
#[derive(Component)]
struct Inventory {
    items: HashMap<ItemType, u32>,
    max_slots: usize,       // Max different item types
    max_stack_size: u32,   // Max per item type
    priority: InventoryPriority,
    provides: HashSet<ItemType>,  // Items this structure produces/holds
    demands: HashSet<ItemType>,   // Items this structure needs
}
```
```

**Priority:** Determines logistics priority

| Priority | Name | Usage | Logistics Behavior |
|----------|------|-------|-------------------|
| High | Active | Workstations | Items actively moved to/from |
| Low | Passive | Storage | Buffer only, never moves to/from another passive |

**Logistics Priority Rules:**
1. Active ↔ Active: Highest priority (workstation ↔ workstation)
2. Active ↔ Passive: Medium priority (workstation ↔ storage)
3. Passive ↔ Passive: **Never** (no movement between storage boxes)

**Configuration:**
- **Workstations**: Auto-configured from recipe (CoalMine provides Coal; Charger demands Coal)
- **Storage**: Player-configured (what items to store)

### TaskExecutor

Defines what task is performed at this location:

```
- Recipe: Recipe
- IsInUse: bool  // Whether currently executing a task
```

**Recipe** - Defines what work happens here:

```
- TaskType: TaskType              // what kind of work
```rust
struct Recipe {
    inputs: HashMap<ItemType, u32>,
    outputs: HashMap<ItemType, u32>,
    duration: f32,
    worker_power: f32,  // positive = consumes, negative = produces/charges
}
```
- Duration: float                     // time to complete in seconds
- WorkerPower: float                   // power consumed/produced by worker
                                         // positive = consumes, negative = produces/charges
```

**Workstation Types:**

| Type | Recipe | Provides | Demands |
|------|--------|----------|---------|
| CoalMine | MineCoal | Coal | - |
| Charger | ConsumeFuel | - | Coal |
| Assembler (future) | CraftItem | (recipe output) | (recipe input) |

See [Task System](task-system.md) for task execution details.

## Structure Types (Summary)

```
StructureType
├── Wall          // IsBlocked=true, no components
├── StorageBox   // IsBlocked=true, Inventory (player-configured)
└── Workstation  // IsBlocked=true, TaskExecutor + Inventory
    ├── CoalMine  // Preset: MineCoal recipe
    ├── Charger   // Preset: ConsumeFuel recipe
    └── Assembler (future)  // Configurable recipe
```

```rust
#[derive(Component)]
struct InventoryPriority(Priority);

enum Priority {
    Active,    // Workstation - logistics actively moves items to/from
    Passive,   // Storage - buffer only, never moves to/from passive
}
```

## Structure Placement Rules

1. **Single tile**: In Milestone 1, structures occupy exactly one tile
2. **No overlap**: A tile cannot contain multiple structures
3. **Adjacency**: Some structures may require adjacent tiles (e.g., Charger near robot path)

## Relationship to Task System

Workstations are structures with a **TaskExecutor** component:

- Structure provides placement and Inventory
- TaskExecutor holds the Recipe and tracks IsInUse
- TaskSystem assigns robots to workstations based on Inventory state

See [Task System](task-system.md) for task execution details.

## Future Extensibility

### Multi-tile Structures

Future milestones may support structures spanning multiple tiles:
- Large buildings
- Room walls
- Multi-tile factories

### Additional Components

- **PowerRelay**: Transfers power between tiles
- **SignalTower**: Extends wireless communication range
- **Turret**: Defensive structure

## Open Questions

- [ ] Structure placement API (how players place/demolish)
- [ ] Structure adjacency requirements
- [ ] Multi-tile structure implementation
- [ ] Component serialization for save/load
