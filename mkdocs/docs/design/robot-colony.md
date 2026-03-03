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
- `OnEnergyCritical` - dropped below 20%
- `OnEnergyDepleted` - reached 0%
- `OnFullyCharged` - reached 100%

## Architecture: Server/Client Model

### Centralized Systems (Server)
| System | Responsibility |
|--------|----------------|
| TaskSystem | Global task queue, assignment logic |
| NavigationSystem | Pathfinding, flow fields |
| MapSystem | Tile grid, structures |
| EnergySystem | Global energy configuration, charging stations |

### Per-Robot Components (Client)
| Component | Owner System | Responsibility |
|-----------|--------------|----------------|
| TaskComponent | TaskSystem | Queries for tasks, tracks current task state |
| EnergyComponent | EnergySystem | Tracks energy level, decides when to charge |
| NavigationComponent | NavigationSystem | Queries paths, tracks position |

### Entity
- **Robot** - ID + Position only (data container)

## Robot Decision Flow

Each update frame:
```
1. If EnergyComponent.NeedsCharging():
       TaskComponent.InterruptTask()  // task goes back to queue
       Navigate to nearest charging station
       State = Charging
   Else if not working and no task assigned:
       task = TaskComponent.RequestTask()  // queries based on proximity + priority
       if task != null:
           Assign task
           State = Working
   Else if working:
       Progress task work
       If complete:
           TaskComponent.CompleteTask()
           State = Idle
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

1. EnergySystem - decay energy per robot
2. NavigationSystem - update positions
3. TaskSystem - assign tasks, progress work, handle interruptions
