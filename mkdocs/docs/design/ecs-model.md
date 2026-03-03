# ECS Model

## Overview

ColonyCore uses [Bevy](https://bevyengine.org/)'s native ECS architecture. Bevy provides a high-performance, data-oriented ECS that directly models our colony simulation domain.

## Bevy ECS Concepts

### Entities

Entities are lightweight unique identifiers (essentially just integers). In ColonyCore:

- **Resident (Robot)** - An entity with `Agent` tag component
- **Structure** - An entity with `Structure` component
- **Task** - An entity with `Task` component (can exist without being assigned)
- **Item** - May be a component on an entity or an entity itself

```rust
// Spawn a resident
let resident = commands.spawn((
    Agent,
    Position { x: 10, y: 20 },
    Energy { current: 100.0, max: 100.0 },
    Inventory::default(),
)).id();
```

### Components

Components are plain Rust structs that store data. They implement the `Component` trait via derive:

```rust
#[derive(Component)]
struct Position { x: i32, y: i32 }

#[derive(Component)]
struct Energy { current: f32, max: f32 }

#[derive(Component)]
struct Inventory { items: Vec<Item> }

#[derive(Component)]
struct TaskExecutor {
    recipe: Recipe,
    active_task: Option<Entity>, // Reference to task entity
}

// Tag component (zero-sized)
#[derive(Component)]
struct Agent;
```

### Systems

Systems are functions that operate on queries of components. They contain all game logic:

```rust
// Query all agents with energy that need recharging
fn auto_recharge_system(
    mut residents: Query<(&mut Energy, &Position), With<Agent>>,
    chargers: Query<&Position, With<Charger>>,
    time: Res<Time>,
) {
    for (mut energy, pos) in &mut residents {
        energy.current -= ENERGY_DECAY * time.delta_secs();

        if energy.current < CRITICAL_THRESHOLD {
            // Find nearest charger and navigate there
        }
    }
}
```

### Resources

Resources are singleton data (only one instance exists):

```rust
#[derive(Resource)]
struct GameConfig {
    tick_rate: f32,
    energy_decay_rate: f32,
}

#[derive(Resource, Default)]
struct GameTime {
    tick: u64,
}
```

Access in systems:

```rust
fn tick_system(mut game_time: ResMut<GameTime>) {
    game_time.tick += 1;
}
```

### Events

Events are one-shot messages fired and consumed during a frame:

```rust
#[derive(Event)]
struct TaskCompleted {
    task: Entity,
    resident: Entity,
}

#[derive(Event)]
struct EnergyCritical {
    resident: Entity,
}
```

Fire and consume:

```rust
// Fire event
fn complete_task_system(
    mut events: EventWriter<TaskCompleted>,
) {
    events.send(TaskCompleted { task, resident });
}

// Consume event
fn on_task_completed(
    mut events: EventReader<TaskCompleted>,
) {
    for event in events.read() {
        // Handle completion
    }
}
```

## ColonyCore Entity Archetypes

### Resident (Robot)

Components:
- `Agent` (tag)
- `Position` - World coordinates
- `Energy` - Current/max energy level
- `Inventory` - Items carried
- `TaskAssignment` (optional) - Currently assigned task

```rust
commands.spawn((
    Agent,
    Position { x: 0, y: 0 },
    Energy { current: 100.0, max: 100.0 },
    Inventory::default(),
));
```

### Structures

#### Wall
- `Structure` (type: Wall)
- `Position`

#### Storage Box
- `Structure` (type: StorageBox)
- `Position`
- `Inventory`

#### Workstation (Coal Mine, Charger, etc.)
- `Structure` (type: CoalMine/Charger)
- `Position`
- `Inventory`
- `TaskExecutor`

### Task

Tasks are entities that exist independently:

```rust
commands.spawn((
    Task {
        task_type: TaskType::MineCoal,
        priority: Priority::Normal,
    },
    TargetWorkstation(workstation_entity),
));
```

## System Scheduling

Systems run in the `FixedUpdate` schedule for deterministic simulation:

```rust
app.add_systems(FixedUpdate, (
    energy_system,
    logistics_system.before(task_system),
    task_system,
).chain());
```

The `.chain()` ensures systems run in order (energy → logistics → tasks).

## Comparison: Previous Design vs Bevy ECS

| Aspect | Previous (Custom) | Bevy ECS |
|--------|-------------------|----------|
| Entities | Typed IDs (`AgentId`) | Bevy `Entity` (integer) |
| Components | Fixed presets | Dynamic, any combination |
| Queries | Manual container iteration | Bevy `Query` system |
| Systems | Classes with `Tick()` | Functions with `Query` params |
| Events | Custom event bus | Bevy `EventWriter`/`EventReader` |
| Scheduling | Manual call order | Bevy scheduler with dependencies |

## Benefits of Bevy ECS

1. **Battle-tested** - Used in production games
2. **Performance** - Cache-friendly archetype storage
3. **Parallelism** - Systems run in parallel when possible
4. **Type Safety** - Compile-time query validation
5. **Testability** - Easy to write unit tests for systems
