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
| `TaskAssignment` | `task: Entity` | Currently assigned task entity |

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
| `Task` | `task_type: TaskType, status: TaskStatus` | Core task data |
| `Priority` | `priority: PriorityLevel` | Scheduling priority |
| `TargetWorkstation` | `workstation: Entity` | Specific workstation to use |
| `RequiredRecipe` | `recipe: Recipe` | For finding suitable workstation |
| `PreferredWorker` | `worker: Entity, timeout: Timer` | Preferred robot for task |
| `RequiredWorker` | `worker: Entity` | Only this robot can do task |
| `AssignedAgent` | `agent: Entity` | Robot currently assigned |
| `DeliveryTask` | `item: ItemType, from: Entity, to: Entity, quantity: u32` | Logistics delivery |

### State Markers

| Component | Description |
|-----------|-------------|
| `Pending` | Task waiting for assignment |
| `InProgress` | Task being executed |
| `Paused` | Task interrupted (survival need) |
| `Available` | Robot ready for assignment |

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
commands.spawn((
    Agent,
    Position { x, y },
    Energy { current, max },
    Inventory { items },
    TaskAssignment(task_entity),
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
    },
    Priority::Normal,
    TargetWorkstation(coal_mine_entity),
    Pending,
));

// After assignment
commands.entity(task_entity)
    .insert(AssignedAgent(robot_entity))
    .insert(InProgress)
    .remove::<Pending>();
```

### Delivery Task

```rust
commands.spawn((
    Task {
        task_type: TaskType::Deliver,
        status: TaskStatus::Pending,
    },
    Priority::Normal,
    DeliveryTask {
        item: ItemType::Coal,
        from: coal_mine_entity,
        to: charger_entity,
        quantity: 5,
    },
    AssignedAgent(robot_entity),
));
```

### Survival Task (Charging)

```rust
commands.spawn((
    Task {
        task_type: TaskType::Recharge,
        status: TaskStatus::Pending,
    },
    Priority::Survival,
    RequiredRecipe(Recipe::ConsumeFuel),
    RequiredWorker(robot_entity),
));
```

## Component Combinations by System

### Task Assignment System Queries

| Query | Components | Purpose |
|-------|------------|---------|
| Pending tasks | `(Entity, &Task, &Priority), Without<AssignedAgent>` | Find tasks to assign |
| Available robots | `(Entity, &Position), (With<Agent>, Without<TaskAssignment>)` | Find free robots |
| Recurring preferences | `(&Task, &PreferredWorker)` | Honor worker continuity |

### Energy System Queries

| Query | Components | Purpose |
|-------|------------|---------|
| All agents | `(&mut Energy), With<Agent>` | Apply decay |
| Critical energy | `(Entity, &Energy), (With<Agent>, Without<TaskAssignment>)` | Spawn survival tasks |

### Logistics System Queries

| Query | Components | Purpose |
|-------|------------|---------|
| Consumers | `(Entity, &Position, &Inventory, &ConsumerNeeds)` | Find unmet needs |
| Providers | `(Entity, &Position, &Inventory), With<Provider>` | Find surplus |
| Available robots | `(Entity, &Position), (With<Agent>, Without<TaskAssignment>)` | Assign deliveries |

### Task Execution Queries

| Query | Components | Purpose |
|-------|------------|---------|
| In-progress | `(&mut Task, &AssignedAgent), With<InProgress>` | Progress work |
| At workstation | `(&TaskExecutor, &Inventory)` | Check resources |
