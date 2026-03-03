# Logistics System Specification

## Overview

The Logistics System orchestrates resource flow between workstations. While the Task System manages individual work orders, the Logistics System determines **what tasks should exist** based on workstation needs and production.

## Core Concept

Structures with inventories report to the system:

- **What they provide** - Items currently available in their inventory
- **What they need** - Items they want to have in their inventory

The Logistics System continuously monitors these reports and assigns delivery tasks to satisfy the needs, matching **currently available supply** with **current demand**.

```mermaid
flowchart TB
    subgraph WS["Inventory Structures"]
        A[Charger<br/>Needs: Coal<br/>Provides: Energy]
        B[Assembler<br/>Needs: Iron, Copper<br/>Provides: Gear]
    end

    A -->|Reports| L[Logistics System]
    B -->|Reports| L

    L -->|Assigns Delivery Tasks| R[Free Robots]
```

## Responsibilities

1. **Demand Monitoring**: Track what workstations need
2. **Supply Monitoring**: Track what workstations provide
3. **Task Submission**: Create transport/production tasks to satisfy needs
4. **Priority Balancing**: Decide which needs to fulfill first

## Execution Model

Task assignment and logistics are handled by a single coordination system to ensure proper priority ordering:

```rust
app.add_systems(FixedUpdate, robot_coordination_system);
```

### Coordination System

One Bevy system handles all robot assignment to prevent race conditions:

```rust
fn robot_coordination_system(
    mut commands: Commands,
    pending_tasks: Query<(Entity, &Task, &Priority), Without<AssignedAgent>>,
    available_agents: Query<(Entity, &Position), (With<Agent>, Without<TaskAssignment>)>,
    consumers: Query<(Entity, &Position, &Inventory, &ConsumerNeeds)>,
    providers: Query<(Entity, &Position, &Inventory), With<Provider>>,
) {
    // 1. Task assignment algorithm (priority: survival > paused > recurring > normal)
    let task_assignments = assign_tasks(&pending_tasks, &available_agents);

    // 2. Track which robots remain available
    let assigned_robots: HashSet<Entity> = task_assignments.values().copied().collect();

    // 3. Logistics algorithm runs on remaining robots
    let remaining_robots: Vec<_> = available_agents
        .iter()
        .filter(|(e, _)| !assigned_robots.contains(e))
        .collect();
    let delivery_assignments = plan_deliveries(&consumers, &providers, &remaining_robots);

    // 4. Apply all assignments
    for (task, robot) in task_assignments {
        commands.entity(robot).insert(TaskAssignment(task));
    }
    for (robot, delivery) in delivery_assignments {
        commands.spawn((delivery, TaskAssignment(robot)));
    }
}
```

### Planner Functions

The actual algorithms are pure functions separate from the system:

```rust
/// Task assignment planner - decides which robot gets which task
fn assign_tasks(
    tasks: &Query<(Entity, &Task, &Priority), Without<AssignedAgent>>,
    robots: &Query<(Entity, &Position), (With<Agent>, Without<TaskAssignment>)>,
) -> HashMap<Entity, Entity> {  // task -> robot
    // Implementation: priority sorting, proximity matching, etc.
}

/// Logistics planner - matches supply/demand for remaining robots
fn plan_deliveries(
    consumers: &Query<(Entity, &Position, &Inventory, &ConsumerNeeds)>,
    providers: &Query<(Entity, &Position, &Inventory), With<Provider>>,
    available_robots: &[(Entity, &Position)],
) -> Vec<(Entity, DeliveryTask)> {  // robot -> delivery
    // Implementation: find needs, match with surplus, assign closest robot
}
```

### Key Properties

- **TaskSystem has priority**: General work is more important than logistics
- **Logistics fills idle time**: Only runs when TaskSystem is done
- **Independent operation**: Each system manages its own task assignments without cross-system submission

## Interaction with Task System

Both systems operate independently, sharing only the pool of available robots:

- **Task System**: Manages workstation tasks (mining, charging, crafting)
- **Logistics System**: Manages delivery tasks (transport between structures)

Each system assigns tasks directly to robots without cross-system submission:

```text
Tick Loop:
    freeBots = GetAvailableRobots()

    // Task System gets first priority
    freeBots = TaskSystem.AssignTasks(freeBots)

    // Logistics System uses remaining robots
    LogisticsSystem.AssignDeliveries(freeBots)
```

## Workstation Reporting

Each workstation reports:

### Provider Report
- **Item Type**: What it provides
- **Quantity Available**: Current stock
- **Production Rate**: How fast it produces (for future use)

### Consumer Report
- **Item Type**: What it needs
- **Quantity Needed**: Desired stock level
- **Priority**: How urgent (future milestone)

## Milestone 1 Scope

In Milestone 1, logistics is minimal:

1. **CoalMine** (workstation): Robots must work here to produce coal. Has production rate and storage cap.
2. **Charger** (workstation): Consumes coal, provides energy to robots. Has fuel storage capacity.
3. **Transport tasks**: Move coal from CoalMine output storage to Charger input storage.

The system simply:

- Monitors Charger fuel level
- When below threshold, submits TransportCoal task
- Robot picks up from CoalMine output, delivers to Charger input

## Future Milestones

Future milestones will add complexity:

- **Multiple item types** (iron, copper, gears, etc.)
- **Multiple producers/consumers** of each type
- **Priority-based allocation** (which consumer gets limited resources?)
- **Path optimization** (which robot should transport what?)
- **Buffer management** (maintain minimum stock levels)

The algorithm for these scenarios can become complex, which is why it's documented separately.

## Data Flow

```
Tick():
    1. Collect reports from all inventory structures
    2. For each unmet need:
         a. Find nearest provider with surplus
         b. Assign delivery task if path exists
    3. Update inventory state
```

## ECS Components

### Provider Component

```rust
#[derive(Component)]
struct Provider {
    item_type: ItemType,
    rate: f32, // Items per second produced
}
```

### Consumer Needs Component

```rust
#[derive(Component)]
struct ConsumerNeeds {
    // Item type -> desired quantity
    needs: HashMap<ItemType, u32>,
}
```

### Delivery Task Component

```rust
#[derive(Component)]
struct DeliveryTask {
    item: ItemType,
    from: Entity, // Source structure
    to: Entity,   // Destination structure
    quantity: u32,
}
```

## Logistics System

```rust
fn logistics_system(
    mut commands: Commands,
    available_agents: Query<(Entity, &Position), (With<Agent>, Without<TaskAssignment>)>,
    consumers: Query<(Entity, &Position, &Inventory, &ConsumerNeeds)>,
    providers: Query<(Entity, &Position, &Inventory), With<Provider>>,
) {
    for (consumer_entity, consumer_pos, consumer_inv, needs) in &consumers {
        for (item_type, desired) in &needs.needs {
            let current = consumer_inv.count(*item_type);
            if current < *desired {
                // Find provider with surplus
                if let Some((provider_entity, _)) = find_provider_with_surplus(
                    &providers, *item_type, *desired - current
                ) {
                    // Assign delivery task to available agent
                    if let Some((agent, _)) = available_agents.iter().next() {
                        commands.spawn((
                            DeliveryTask {
                                item: *item_type,
                                from: provider_entity,
                                to: consumer_entity,
                                quantity: *desired - current,
                            },
                            TaskAssignment(agent),
                        ));
                    }
                }
            }
        }
    }
}
```

## Implementation Notes

- Logistics system runs in `FixedUpdate` after the task system (`.after(task_system)`)
- Workstations are entities with `Provider` or `ConsumerNeeds` components
- Inventory changes are tracked via the `Inventory` component
- Delivery tasks are spawned as entities with `DeliveryTask` and `TaskAssignment` components
