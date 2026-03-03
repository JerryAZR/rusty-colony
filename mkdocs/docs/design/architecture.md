# Architecture Design

## Core Philosophy

- **Native ECS** - Leverage Bevy's ECS for all simulation state
- **Data-oriented** - Components are plain data, logic lives in systems
- **Testable** - Systems can be tested with Bevy's test infrastructure

## Project Structure

```
ColonyCore/
├── src/
│   ├── main.rs              # Entry point
│   ├── lib.rs               # Library exports
│   ├── components/          # ECS component definitions
│   │   ├── resident.rs      # Position, Energy, Inventory
│   │   ├── structure.rs     # StructureType, TaskExecutor
│   │   └── task.rs          # Task, TaskAssignment
│   ├── systems/             # ECS systems
│   │   ├── task_system.rs   # Task queue, assignment
│   │   ├── logistics.rs     # Resource transport
│   │   ├── energy.rs        # Energy decay, recharging
│   │   └── map.rs           # Tile grid
│   ├── resources/           # Singleton resources
│   │   ├── game_time.rs     # Tick counter
│   │   └── config.rs        # Game parameters
│   └── events/              # Event definitions
│       └── game_events.rs   # Task completed, etc.
└── tests/
    └── integration_tests.rs
```

## Architecture Pattern

### Bevy ECS Architecture

ColonyCore uses Bevy's native ECS:

- **Entities** - Lightweight IDs representing residents, structures, items
- **Components** - Data attached to entities (Position, Energy, Inventory)
- **Systems** - Functions that query and modify component data
- **Resources** - Singleton data (game config, tick counter)
- **Events** - One-shot messages between systems

```
App
├── Startup Systems (spawn initial entities)
└── Update Systems
    ├── energy_system (decay energy, trigger recharge)
    ├── logistics_system (monitor supply/demand, create tasks)
    ├── task_system (assign tasks to available robots)
    └── map_system (update tile states)
```

## Component Design

### Resident (Robot) Components

```rust
#[derive(Component)]
struct Position { x: i32, y: i32 }

#[derive(Component)]
struct Energy { current: f32, max: f32 }

#[derive(Component)]
struct Inventory { items: Vec<Item> }

#[derive(Component)]
struct Agent; // Tag component for resident entities
```

### Structure Components

```rust
#[derive(Component)]
struct Structure { structure_type: StructureType }

#[derive(Component)]
struct TaskExecutor { recipe: Recipe, active_task: Option<Task> }

#[derive(Component)]
struct Inventory { items: Vec<Item>, capacity: usize }
```

## System Design

### System Scheduling

Systems run in a fixed-timestep schedule for deterministic simulation:

```rust
app.add_systems(FixedUpdate, (
    energy_system,
    logistics_system.before(task_system),
    task_system,
    map_system,
).chain());
```

### Example: Energy System

```rust
fn energy_system(
    mut residents: Query<(&mut Energy, &Position, &Inventory), With<Agent>>,
    time: Res<Time>,
) {
    for (mut energy, pos, inventory) in &mut residents {
        energy.current -= ENERGY_DECAY_RATE * time.delta_seconds();

        if energy.current < CRITICAL_THRESHOLD {
            // Trigger auto-recharge behavior
        }
    }
}
```

### Example: Task Assignment System

```rust
fn task_system(
    mut commands: Commands,
    available_robots: Query<(Entity, &Position), (With<Agent>, Without<TaskAssignment>)>,
    pending_tasks: Query<(Entity, &Task, &Position), Without<AssignedAgent>>,
    mut events: EventWriter<TaskAssigned>,
) {
    // Match available robots to pending tasks
}
```

## Interaction Model

### Simulation Tick

The simulation advances via Bevy's `FixedUpdate` schedule:

```rust
app.insert_resource(Time::<Fixed>::from_hz(60.0));
```

All simulation systems run in `FixedUpdate` for deterministic behavior.

### Adding Tasks

Player input or logistics systems spawn task entities:

```rust
commands.spawn((
    Task { task_type: TaskType::MineCoal },
    Position { x, y },
    TargetStructure(structure_entity),
));
```

### Querying State

Systems query the World for current state:

```rust
// Get all residents
fn get_residents(residents: Query<(Entity, &Position, &Energy), With<Agent>>) {
    for (entity, pos, energy) in &residents {
        // Process resident
    }
}
```

### Events

Events notify systems of state changes:

```rust
#[derive(Event)]
struct TaskCompleted { task: Entity, resident: Entity }

#[derive(Event)]
struct EnergyCritical { resident: Entity }

#[derive(Event)]
struct MapChanged { positions: Vec<Position> }
```

## Testing Strategy

Bevy provides test infrastructure for ECS systems:

```rust
#[test]
fn test_energy_decay() {
    let mut app = App::new();
    app.add_systems(Update, energy_system);

    let resident = app.world_mut().spawn((
        Energy { current: 100.0, max: 100.0 },
        Agent,
    )).id();

    app.update();

    let energy = app.world().get::<Energy>(resident).unwrap();
    assert!(energy.current < 100.0);
}
```

## MVP Scope

### Must Have

- [ ] Task system with task entities and assignment
- [ ] Map as tile entities or resource
- [ ] Energy component with decay system
- [ ] Resident entity with Position, Energy, Inventory components

### Future Extensibility

- [ ] Multiple survival needs
- [ ] Task dependencies
- [ ] Navigation/pathfinding
- [ ] Buildings
- [ ] Enemies/threats
