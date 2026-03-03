# Simplified ECS Model

## Overview

ColonyCore uses a **simplified Entity-Component-System (ECS)** pattern that differs from full ECS frameworks (like Unity DOTS). This document clarifies our design decisions and constraints.

## Key Differences from Full ECS

| Aspect | Full ECS (Unity DOTS) | Our Simplified ECS |
|--------|----------------------|-------------------|
| **Entity IDs** | Typeless integer (`Entity`) | Typed IDs (`StructureId`, `AgentId`) |
| **Components** | Pure data, dynamically added/removed | Defined at compile time, fixed per preset |
| **Queries** | Runtime query by component types | Iterate over typed containers |
| **Archetypes** | Automatic chunking by component combination | None - each preset has fixed layout |

## Core Concepts

### 1. Typed Entity IDs

Instead of typeless entity IDs, we use strongly-typed IDs that make reference intent explicit:

```csharp
// Our approach - typed IDs make intent clear
readonly record struct StructureId(int Value);
readonly record struct AgentId(int Value);
readonly record struct TaskId(int Value);

StructureId wallId = new(42);     // Clearly a structure
AgentId robotId = new(7);         // Clearly an agent
```

This is a design choice that prioritizes readability and type safety. If we need to change to typeless IDs later, the refactor is straightforward.

### 2. Presets (Fixed Component Layouts)

We don't dynamically add/remove components. Instead, we define **presets** - entity types with fixed component configurations at compile time:

```csharp
// Preset definitions - components are fixed
class AgentPreset
{
    // Always has these components
    public Position Position;
    public Energy Energy;
    public Inventory Inventory;
    public AgentState State;
}

class WallPreset
{
    public Position Position;
    public StructureType Type = StructureType.Wall;
    // No other components - walls are simple
}

class WorkstationPreset
{
    public Position Position;
    public StructureType Type;
    public TaskExecutor TaskExecutor;  // Always present
    public Inventory Inventory;         // Always present
}
```

### 3. Container-Based Iteration

Systems iterate over typed containers rather than using ECS queries:

```csharp
// System iteration over typed containers
class TaskSystem
{
    private readonly List<WorkstationPreset> _workstations;
    private readonly List<AgentPreset> _agents;

    public void Tick()
    {
        // Iterate over workstations - no query needed
        foreach (var workstation in _workstations)
        {
            if (workstation.TaskExecutor.HasPendingTask)
            {
                AssignTask(workstation);
            }
        }
    }

    private void AssignTask(WorkstationPreset workstation)
    {
        // Find available agent - simple iteration
        foreach (var agent in _agents)
        {
            if (agent.State.IsAvailable)
            {
                // Assign task
                break;
            }
        }
    }
}
```

### 4. No Archetype System

Unlike full ECS, we don't need archetype chunking because:
- Component layouts are fixed per preset
- Systems know which presets they operate on
- No runtime component addition/removal

## Preset Catalog (Milestone 1)

| Preset | Components | Description |
|--------|-----------|-------------|
| **Agent** | Position, Energy, Inventory, AgentState | Robots that perform tasks |
| **Wall** | Position, StructureType | Blocks movement, no functionality |
| **StorageBox** | Position, StructureType, Inventory | Passive item storage |
| **CoalMine** | Position, StructureType, TaskExecutor, Inventory | Produces coal (Workstation preset) |
| **Charger** | Position, StructureType, TaskExecutor, Inventory | Consumes fuel, charges robots (Workstation preset) |

## Comparison: Full ECS vs Our Model

### Full ECS Approach
```csharp
// Create entity with dynamic components
Entity entity = entityManager.CreateEntity();
entityManager.AddComponent<Position>(entity);
entityManager.AddComponent<Velocity>(entity);

// Query entities with specific components
EntityQuery query = entityManager.CreateEntityQuery(
    ComponentType.ReadOnly<Position>(),
    ComponentType.ReadWrite<Velocity>()
);
```

### Our Simplified Approach
```csharp
// Create preset instance with fixed components
var agent = new AgentPreset
{
    Position = new Position(10, 20),
    Energy = new Energy(100),
    Inventory = new Inventory(),
    State = new AgentState()
};
_agents.Add(agent);

// Iterate over typed container - no query needed
foreach (var a in _agents)
{
    // Process agent
}
```

## Design Rationale

### Why Not Full ECS?

1. **No Unity Dependency**: Full ECS requires Unity's DOTS framework. Our core library must be standalone .NET Standard 2.1.

2. **Simpler Mental Model**: Typed IDs and fixed presets are easier to reason about than typeless entities and dynamic components.

3. **No Query Complexity**: Systems iterate over known collections rather than building runtime queries.

4. **Compile-Time Safety**: Typed IDs and fixed presets catch errors at compile time that would be runtime errors in full ECS.

### When Would We Need Full ECS?

- **Thousands of entities** with complex component combinations
- **Dynamic entity composition** (adding/removing components at runtime)
- **Cache-friendly iteration** over sparse component combinations
- **Parallel job scheduling** for entity processing

For ColonyCore's scale (~100-500 entities), our simplified model provides better developer experience without performance concerns.

## ECS vs Data Objects

The simplified ECS model applies **only to physical, simulated objects** that exist in the game world. Some entities are "data objects" that don't follow the ECS pattern:

| Aspect | ECS Objects (Agents, Structures) | Data Objects (Tasks, Recipes) |
|--------|----------------------------------|-------------------------------|
| **Examples** | Agent, Wall, StorageBox, CoalMine, Charger | Task, Recipe, LogisticRoute |
| **Has Position** | Yes - exists in world at coordinates | No - abstract data |
| **Has Components** | Yes - Position, Inventory, etc. | No - just data fields |
| **Simulated** | Yes - ticked each frame | No - state changes via system operations |
| **Has ID** | Yes (`AgentId`, `StructureId`) | Yes (`TaskId`) - for tracking/references |
| **Container Storage** | Stored in typed preset containers | Stored in appropriate system collections |

```csharp
// ECS Object - Agent (has components)
class AgentPreset
{
    public Position Position;      // Component
    public Energy Energy;          // Component
    public Inventory Inventory;    // Component
}

// Data Object - Task (no components, just data)
class Task
{
    public TaskId Id;                    // ID for tracking
    public TaskType Type;                // Enum categorization
    public TaskPriority Priority;        // Scheduling priority
    public AgentId? AssignedAgentId;     // Reference to assignee
    public StructureId? TargetStructureId; // Reference to target
    // ... other task fields, but NO "components"
}
```

Tasks, Recipes, and similar data objects are managed by their respective systems (TaskSystem, Recipe definitions) and don't participate in the ECS simulation loop.

## Migration Path

If we later need full ECS:

1. **IDs**: Typed IDs can be replaced with `Entity` integers (straightforward refactor)
2. **Presets**: Convert to archetypes (each preset becomes an archetype)
3. **Containers**: Replace with entity queries (system code changes more significantly)
4. **Components**: Add chunk storage (memory layout changes)

The domain model (entities, components, systems) remains the same - only the implementation changes.
