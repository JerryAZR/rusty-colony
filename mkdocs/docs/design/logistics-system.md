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

Both systems share the same **free robot pool** and execute in sequence:

```csharp
Tick():
    freeBots = GetAvailableRobots()

    // 1. TaskSystem: Assign ready tasks to free bots
    while freeBots.Any() and readyTasks.Any():
        bot = freeBots.First()
        task = GetNextReadyTask()
        Assign(task, bot)
        freeBots.Remove(bot)

    // 2. LogisticsSystem: Assign delivery tasks to remaining bots
    if freeBots.Any():
        deliveries = PlanOptimalDeliveries(freeBots)
        for (bot, delivery) in deliveries:
            AssignDelivery(delivery, bot)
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

## Public API (Conceptual)

```csharp
class LogisticsSystem
{
    // Workstation registration
    void RegisterProvider(Position workstation, ItemType item, int quantity);
    void RegisterConsumer(Position workstation, ItemType item, int desiredQuantity);

    // Called each tick to reconcile supply/demand
    void Reconcile(TaskSystem taskSystem, MapSystem mapSystem);

    // Queries
    int GetAvailableSupply(ItemType item, Position near);
    int GetUnmetDemand(ItemType item);
}
```

## Implementation Notes

- Logistics runs in the game tick loop, after survival needs but before task assignment
- Workstations register their capabilities at placement time
- Inventory changes (production/consumption) update registered state
- Task submission respects task system constraints (see Task System spec)
