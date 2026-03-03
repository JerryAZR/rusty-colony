# Component Catalog

This document lists all ECS components in ColonyCore and how they combine to form entities.

## Core Components

### Identity & Spatial

| Component | Data | Description |
|-----------|------|-------------|
| `Position` | `x: i32, y: i32` | Grid coordinates |
| `Agent` | (marker) | Tag for robot entities |
| `Structure` | `structure_type: StructureType` | Tag for buildings/workstations |

### Agent (Robot) Components

| Component | Data | Description |
|-----------|------|-------------|
| `Energy` | `current: f32, max: f32` | Power level for operation |
| `Inventory` | `items: HashMap<ItemType, u32>` | Items currently carried |

### Structure Components

| Component | Data | Description |
|-----------|------|-------------|
| `TaskExecutor` | `recipe: Recipe, in_use: bool` | Workstation that performs work |
| `Inventory` | `items: HashMap<ItemType, u32>, capacity: u32` | Stored items |
| `Provider` | `item_type: ItemType` | Items this structure produces |
| `ConsumerNeeds` | `needs: HashMap<ItemType, u32>` | Items this structure needs |
| `BlocksMovement` | (marker) | Prevents robot movement through tile |

### Task Components

| Component | Data | Description |
|-----------|------|-------------|
| `Task` | `task_type: TaskType, status: TaskStatus, priority: PriorityLevel` | Core task data (merged) |
| `TargetWorkstation` | `workstation: Entity` | Specific workstation to use |
| `RequiredRecipe` | `recipe: Recipe` | For finding suitable workstation |
| `PreferredWorker` | `worker: Entity, timeout: Timer` | Preferred robot for task |
| `RequiredWorker` | `worker: Entity` | Only this robot can do task |
| `AssignedAgent` | `agent: Entity` | Robot currently assigned (single source of truth) |
| `DeliveryTask` | `item: ItemType, from: Entity, to: Entity, quantity: u32` | Logistics delivery |

**Note:** Task state is now a field in `Task` component (enum: `Pending`, `Assigned`, `InProgress`, `Paused`, `Completed`) rather than separate marker components. This prevents archetype fragmentation during state transitions.

## Entity Archetypes

### Agent (Robot)

```rust
// Minimum robot
commands.spawn((
    Agent,
    Position { x, y },
    Energy { current: 100.0, max: 100.0 },
    Inventory::default(),
));

// Robot with task assigned
// Note: Assignment stored on TASK entity (AssignedAgent), not on robot
commands.spawn((
    Agent,
    Position { x, y },
    Energy { current, max },
    Inventory { items },
));
```

### Wall

```rust
commands.spawn((
    Structure { structure_type: StructureType::Wall },
    Position { x, y },
    BlocksMovement,
));
```

### Storage Box

```rust
commands.spawn((
    Structure { structure_type: StructureType::StorageBox },
    Position { x, y },
    BlocksMovement,
    Inventory {
        items: HashMap::new(),
        capacity: 100,
    },
));
```

### Coal Mine (Workstation)

```rust
commands.spawn((
    Structure { structure_type: StructureType::CoalMine },
    Position { x, y },
    BlocksMovement,
    TaskExecutor {
        recipe: Recipe::MineCoal,
        in_use: false,
    },
    Inventory {
        items: HashMap::new(),
        capacity: 50,
    },
    Provider { item_type: ItemType::Coal },
));
```

### Charger (Workstation)

```rust
commands.spawn((
    Structure { structure_type: StructureType::Charger },
    Position { x, y },
    BlocksMovement,
    TaskExecutor {
        recipe: Recipe::ConsumeFuel,
        in_use: false,
    },
    Inventory {
        items: HashMap::new(),
        capacity: 20,
    },
    ConsumerNeeds {
        needs: [(ItemType::Coal, 10)].into(),
    },
));
```

### Mining Task

```rust
commands.spawn((
    Task {
        task_type: TaskType::MineCoal,
        status: TaskStatus::Pending,
        priority: PriorityLevel::Normal,
    },
    TargetWorkstation(coal_mine_entity),
));

// After assignment - single field update, no archetype change
commands.entity(task_entity)
    .insert(AssignedAgent(robot_entity));

// Update status by modifying the field
fn assign_task(mut task: Mut<Task>) {
    task.status = TaskStatus::InProgress;  // No component add/remove!
}
```

### Delivery Task

```rust
commands.spawn((
    Task {
        task_type: TaskType::Deliver,
        status: TaskStatus::Pending,
        priority: PriorityLevel::Normal,
    },
    DeliveryTask {
        item: ItemType::Coal,
        from: coal_mine_entity,
        to: charger_entity,
        quantity: 5,
    },
    AssignedAgent(robot_entity),  // Single source of truth
));
```

### Survival Task (Charging)

```rust
commands.spawn((
    Task {
        task_type: TaskType::Recharge,
        status: TaskStatus::Pending,
        priority: PriorityLevel::Survival,  // Highest priority
    },
    RequiredRecipe(Recipe::ConsumeFuel),
    RequiredWorker(robot_entity),
));
```

## Component Combinations by System

### Task Assignment System Queries

| Query | Components | Purpose |
|-------|------------|---------|
| Pending tasks | `(Entity, &Task), Without<AssignedAgent>` | Find tasks to assign (status checked in code) |
| Available robots | `(Entity, &Position), (With<Agent>, Without<AssignedAgent>)` | Find free robots (no task points to them) |
| In-progress tasks | `(Entity, &Task), With<AssignedAgent>` | Tasks currently being worked |
| Recurring preferences | `(&Task, &PreferredWorker)` | Honor worker continuity |

### Energy System Queries

| Query | Components | Purpose |
|-------|------------|---------|
| All agents | `(&mut Energy), With<Agent>` | Apply decay |
| Critical energy | `(Entity, &Energy), (With<Agent>, Without<AssignedAgent>)` | Spawn survival tasks |

### Logistics System Queries

| Query | Components | Purpose |
|-------|------------|---------|
| Consumers | `(Entity, &Position, &Inventory, &ConsumerNeeds)` | Find unmet needs |
| Providers | `(Entity, &Position, &Inventory), With<Provider>` | Find surplus |
| Available robots | `(Entity, &Position), (With<Agent>, Without<AssignedAgent>)` | Assign deliveries |

### Task Execution Queries

| Query | Components | Purpose |
|-------|------------|---------|
| In-progress | `(&mut Task, &AssignedAgent)` | Progress work (check status field) |
| At workstation | `(&TaskExecutor, &Inventory)` | Check resources |

## Finding an Agent's Task

Since `TaskAssignment` is no longer stored on the agent, look up via the task:

```rust
// Get agent's current task by querying tasks that point to agent
fn get_agent_task(
    agent: Entity,
    tasks: Query<(Entity, &Task), With<AssignedAgent>>,
) -> Option<(Entity, &Task)> {
    tasks.iter()
        .filter(|(_, task)| {
            // Check if this task is assigned to our agent
            // Note: Would need AssignedAgent component access
        })
        .next()
}

// Or maintain a reverse index Resource for O(1) lookup
#[derive(Resource, Default)]
struct AgentTaskIndex {
    agent_to_task: HashMap<Entity, Entity>,
}
```

## State Transitions

With merged Task component, state changes are cheap field updates:

```rust
// Before (marker components - expensive archetype moves):
commands.entity(task)
    .remove::<Pending>()
    .insert(InProgress);

// After (field update - stays in same archetype):
fn transition_state(mut task: Mut<Task>) {
    task.status = TaskStatus::InProgress;
}
```

## Benefits of Consolidation

1. **Reduced archetype fragmentation**: Tasks no longer move between archetypes on state change
2. **Simpler queries**: No need for `With<Pending>` filters; check `task.status` field
3. **Single source of truth**: Assignment tracked only on task entity
4. **Fewer component types**: 20+ components reduced to ~15
