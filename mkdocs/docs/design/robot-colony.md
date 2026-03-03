# Robot Colony Design

## Theme

Robots as colony residents instead of living creatures. No biological needs - instead, mechanical needs: energy, repair, maintenance.

## Survival: Energy System

### Concept
- Activity-based energy drain: different tasks consume different amounts
- Idle: low constant drain
- Bots automatically seek charging when energy drops to critical threshold
- Player provides charging stations; bots decide when to charge

### Values (Tunable)
| Activity | Energy Drain |
|----------|---------------|
| Idle | 0.1 / sec |
| Mining | 2.0 / sec |
| Building | 1.5 / sec |
| Hauling | 1.0 / sec |
| Charging | -5.0 / sec (restore) |
| Critical Threshold | 20% |

### Events

```rust
#[derive(Event)]
struct EnergyCritical { resident: Entity }

#[derive(Event)]
struct EnergyDepleted { resident: Entity }

#[derive(Event)]
struct EnergyFullyCharged { resident: Entity }
```

## Architecture: ECS Systems

### Systems (Functions)

Systems are functions that query and operate on component data:

| System Function | Responsibility |
|-----------------|----------------|
| `task_assignment` | Finds pending tasks, assigns to available robots |
| `energy_decay` | Decreases energy over time based on activity |
| `auto_recharge` | Robots with critical energy seek chargers |
| `pathfinding` | Updates navigation paths |

### Robot Components (Data Only)

Components store data. Logic lives in systems:

| Component | Data Stored |
|-----------|-------------|
| `Energy` | current: f32, max: f32 |
| `Position` | x: i32, y: i32 |
| `TaskAssignment` | task: Entity (optional) |

### Entity

- **Robot** - Entity ID with Energy, Position, TaskAssignment components attached

## Robot Behavior

Robot behavior emerges from systems operating on component data:

```rust
/// Energy system: robots with critical energy create recharge tasks
fn auto_recharge_system(
    mut commands: Commands,
    low_energy: Query<(Entity, &Energy, &Position), (With<Agent>, Without<TaskAssignment>)>,
    chargers: Query<&Position, With<Charger>>,
) {
    for (robot, energy, pos) in &low_energy {
        if energy.needs_charging() {
            // Spawn survival task for this robot
            commands.spawn((
                Task { task_type: TaskType::Recharge },
                RequiredWorker(robot),
                Priority::Survival,
            ));
        }
    }
}

impl Energy {
    // Helper method for read-only check
    fn needs_charging(&self) -> bool {
        self.current < self.max * 0.2
    }
}
```

## Task System

### Task Queue
- Shared FIFO queue
- Tasks have: position, type, priority (1-10)
- Robots pick based on proximity to task position + priority

### Task Lifecycle
```
Pending → Assigned → InProgress → Completed
                   ↘ (interrupted) → Pending
```

### Task Types (MVP)
- **MineTask** - Mine a tile
- **BuildTask** - Build a structure at position
- **HaulTask** - Move resources from A to B
- **ChargeTask** - (implicit) robot auto-selects when low energy

### Priority
- Higher priority tasks (closer to 10) are taken first
- Ties broken by proximity to robot

## Player Interaction

- `AddTask(TaskDefinition)` - Add task to queue
- Player does NOT directly control robots
- Player provides: tasks, charging stations, structures
- Robots automate: task selection, charging decisions, navigation

## Update Order

Systems run in `FixedUpdate` schedule:

```rust
app.add_systems(FixedUpdate, (
    energy_decay,
    auto_recharge.after(energy_decay),
    task_assignment.after(auto_recharge),
    task_execution.after(task_assignment),
    pathfinding,
).chain());
```
