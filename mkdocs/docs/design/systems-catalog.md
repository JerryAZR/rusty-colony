# Systems Catalog

This document lists all ECS systems in ColonyCore, their responsibilities, and their data access patterns.

## System Categories

| Category | Systems | Runs In |
|----------|---------|---------|
| **Coordination** | `robot_coordination` | `FixedUpdate` |
| **Simulation** | `energy_decay`, `auto_recharge`, `task_execution` | `FixedUpdate` |
| **Lifecycle** | `workstation_task_spawner`, `task_cleanup` | `FixedUpdate` |
| **Presentation** | (rendering systems) | `Update` |

---

## Coordination Systems

### `robot_coordination_system`

**Purpose:** Central coordinator for all robot task assignment. Ensures proper priority ordering and prevents race conditions.

**Reads:**
- `Query<(Entity, &Task, &Priority), Without<AssignedAgent>>` - pending tasks
- `Query<(Entity, &Position), (With<Agent>, Without<TaskAssignment>)>` - available robots
- `Query<(Entity, &Position, &Inventory, &ConsumerNeeds)>` - consumers for logistics
- `Query<(Entity, &Position, &Inventory), With<Provider>>` - providers for logistics

**Writes:**
- `Commands` - inserts `TaskAssignment` on robots, spawns delivery tasks

**Calls:**
- `assign_tasks()` - pure function for task assignment algorithm
- `plan_deliveries()` - pure function for logistics algorithm

**System Set:** `FixedUpdate`, runs first in coordination chain

---

## Simulation Systems

### `energy_decay_system`

**Purpose:** Decrease energy for all agents based on their current activity.

**Reads:**
- `Query<(&mut Energy, Option<&TaskAssignment>), With<Agent>>` - agent energy and activity
- `Res<Time>` - delta time

**Writes:**
- `Energy.current` - decreases based on activity rate

**Events:**
- Writes `EnergyCritical` when threshold crossed
- Writes `EnergyDepleted` when reaching zero

**Rates:**
| Activity | Rate |
|----------|------|
| Idle | -0.1/sec |
| Mining | -2.0/sec |
| Building | -1.5/sec |
| Hauling | -1.0/sec |

---

### `auto_recharge_system`

**Purpose:** Robots with critical energy spawn survival tasks to seek chargers.

**Reads:**
- `Query<(Entity, &Energy), (With<Agent>, Without<TaskAssignment>)>` - unassigned agents with energy

**Writes:**
- `Commands` - spawns survival task entities with `RequiredWorker`

**Runs:** After `energy_decay_system`

---

### `task_execution_system`

**Purpose:** Progress in-progress tasks and handle completion.

**Reads:**
- `Query<(Entity, &mut Task, &AssignedAgent), With<InProgress>>` - active tasks
- `Query<&Position>` - robot positions for travel check
- `Query<(&TaskExecutor, &mut Inventory)>` - workstation state
- `Res<Time>` - delta time for work progress

**Writes:**
- `Task.status` - updates progress
- `Inventory` - consumes inputs, produces outputs
- `TaskExecutor.in_use` - releases on completion
- `Commands` - removes `InProgress`, inserts `Completed` or despawns

**Events:**
- Writes `TaskCompleted` on finish
- Writes `TaskStatusChanged` on transitions

---

### `pathfinding_system`

**Purpose:** Update navigation paths for moving agents.

**Reads:**
- `Query<(Entity, &Position, &TaskAssignment), (With<Agent>, Changed<Position>)>`
- `Query<&TargetWorkstation>` - destination
- `Query<&Position, With<Structure>>` - structure positions

**Writes:**
- (Future: Navigation component with path)

**Note:** Milestone 1 may use direct position interpolation instead of pathfinding.

---

## Lifecycle Systems

### `workstation_task_spawner`

**Purpose:** Workstations with recurring tasks spawn new task entities when needed.

**Reads:**
- `Query<(Entity, &WorkstationConfig, &TaskExecutor), With<Provider>>` - active workstations
- `Query<&TargetWorkstation>` - existing pending tasks for this workstation

**Writes:**
- `Commands` - spawns task entities with `TargetWorkstation`
- May insert `PreferredWorker` based on previous completion

**Logic:**
- If active_tasks < configured_max and no pending task exists → spawn task
- If recurring with preferred worker → add `PreferredWorker` component

---

### `task_cleanup_system`

**Purpose:** Remove completed tasks and handle paused task requeueing.

**Reads:**
- `Query<(Entity, &Task, &AssignedAgent), With<Completed>>` - finished tasks
- `Query<(Entity, &Task, &AssignedAgent), With<Paused>>` - interrupted tasks

**Writes:**
- `Commands` - despawns completed tasks
- `Commands` - removes `TaskAssignment` from agents on completion
- `Commands` - removes `Paused`, inserts `Pending` for requeue

**Events:**
- Writes `TaskCompleted` (if not already sent)

---

## System Ordering

```rust
app.add_systems(FixedUpdate, (
    // Lifecycle: spawn new tasks before assignment
    workstation_task_spawner,

    // Simulation: energy state before assignment
    energy_decay_system,
    auto_recharge_system.after(energy_decay_system),

    // Coordination: assign all robots atomically
    robot_coordination_system
        .after(auto_recharge_system)
        .after(workstation_task_spawner),

    // Simulation: execute assigned work
    task_execution_system.after(robot_coordination_system),
    pathfinding_system.after(robot_coordination_system),

    // Lifecycle: cleanup after execution
    task_cleanup_system.after(task_execution_system),
).chain());
```

---

## Planner Functions (Pure Logic)

These are not Bevy systems but pure functions called by `robot_coordination_system`.

### `assign_tasks`

```rust
fn assign_tasks(
    tasks: &Query<(Entity, &Task, &Priority), Without<AssignedAgent>>,
    robots: &Query<(Entity, &Position), (With<Agent>, Without<TaskAssignment>)>,
) -> HashMap<Entity, Entity> // task -> robot
```

**Priority Order:**
1. Survival tasks (robots needing charge)
2. Paused tasks (resume interrupted work)
3. Recurring tasks with `PreferredWorker`
4. Normal tasks (FIFO)

**Matching Logic:**
- Proximity-based assignment
- Respect `RequiredWorker` constraints
- Honor `PreferredWorker` if available

---

### `plan_deliveries`

```rust
fn plan_deliveries(
    consumers: &Query<(Entity, &Position, &Inventory, &ConsumerNeeds)>,
    providers: &Query<(Entity, &Position, &Inventory), With<Provider>>,
    available_robots: &[(Entity, &Position)],
) -> Vec<(Entity, DeliveryTask)> // robot -> delivery task
```

**Algorithm:**
1. Find all unmet consumer needs
2. Match with providers having surplus
3. Assign closest available robot to each delivery
4. Create `DeliveryTask` for assignment

---

## Resources

### `Time<Fixed>`
- Fixed timestep delta for deterministic simulation
- Used by: `energy_decay_system`, `task_execution_system`

### `GameConfig` (Future)
- Tunable parameters (energy rates, task timeouts)
- Used by: all simulation systems

---

## Event Types

### `EnergyCritical`
```rust
struct EnergyCritical { resident: Entity }
```
**Sent by:** `energy_decay_system`
**Handled by:** `auto_recharge_system`

### `TaskCompleted`
```rust
struct TaskCompleted { task: Entity, agent: Entity }
```
**Sent by:** `task_execution_system`, `task_cleanup_system`
**Handled by:** `workstation_task_spawner` (for recurring)

### `TaskStatusChanged`
```rust
struct TaskStatusChanged {
    task: Entity,
    old_status: TaskStatus,
    new_status: TaskStatus,
}
```
**Sent by:** `task_execution_system`, `task_cleanup_system`
