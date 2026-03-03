# Architecture Design

## Core Philosophy

- **Core is independent** - Fully playable as a library, no Unity dependencies
- **Separation of concerns** - Each system manages its own domain
- **Testable** - Core can be unit tested without Unity

## Project Structure

```
ColonyCore/
├── src/
│   └── ColonyCore.Core/
│       ├── ColonyCore.Core.csproj
│       └── ColonyCore/
│           ├── GameCore.cs           # Entry point
│           ├── Entities/
│           │   ├── Resident.cs       # ID + position only
│           │   ├── Task.cs
│           │   └── Tile.cs
│           ├── Systems/
│           │   ├── TaskSystem.cs     # Task queue, assignment
│           │   └── MapSystem.cs      # Tile grid
│           └── Events/
│               └── GameEvents.cs     # Push notifications
└── tests/
    └── ColonyCore.Core.Tests/
```

## Architecture Pattern

### Service-Based Architecture

`GameCore` acts as the facade, holding references to each system. Systems are independent and communicate through well-defined APIs.

```
GameCore
    ├── TaskSystem (manages task queue, assignment)
    └── MapSystem (manages tile grid)
```

### Entity Component Pattern

Each system manages its own "component" data for entities:

- **Resident** - Owns: ID, position, energy level (0-100), inventory (items carried)
  - Each robot manages its own energy decay and auto-recharge behavior
- **TaskSystem** - Owns: assigned task, task state per resident
- **NavigationSystem** (future) - Owns: path, target, movement state

## Interaction Model

### Write Operations (modify state)

Only these two methods modify game state:

- `Tick()` - advance simulation by one fixed interval
- `AddTask(task)` - player adds a task

**Note:** Unlike the original `Update(deltaTime)`, `Tick()` uses a fixed interval to ensure deterministic simulation. Variable delta time is handled in Unity's rendering layer via interpolation.

### Read Operations (presentation)

All other APIs are read-only for querying state:

- `GetAllResidents()` - all residents with positions
- `GetResident(id)` - single resident
- `GetTile(x, y)` - single tile
- `GetPendingTasks()` - queued tasks
- `GetNeedLevel(residentId, needType)` - robot's need levels (e.g., energy)

### Event System (push for one-shot changes)

Events notify Unity when something important happens:

```csharp
public class GameEvents
{
    public event Action<TaskId> OnTaskCompleted;
    public event Action<ResidentId, string> OnNeedCritical;  // residentId, needType
    public event Action<IReadOnlyList<Position>> OnMapChanged;
}
```

**Pattern:**
- Events fire with minimal data (IDs, not full objects)
- Unity subscribes to events
- On event, Unity calls Get* methods to query actual state

## API Design

### GameCore

```csharp
public class GameCore
{
    // Lifecycle
    void Initialize();
    void ConfigureFixedTick(float tickInterval); // e.g., 0.016f for 60 ticks/sec

    // Called at fixed intervals (deterministic simulation)
    void Tick();  // Advance by one fixed interval

    // Write operations (only these modify state)
    void AddTask(TaskDefinition definition);

    // Read operations (presentation - current state)
    IReadOnlyList<Resident> GetAllResidents();
    Resident GetResident(ResidentId id);
    Tile GetTile(int x, int y);
    IReadOnlyList<GameTask> GetPendingTasks();
    GameTask GetTask(TaskId id);
    float GetNeedLevel(ResidentId resident, string needType); // e.g., energy level (0-100)

    // Read operations (interpolation - dual snapshots for smooth rendering)
    IReadOnlyList<Resident> GetCurrentResidents();   // Most recent tick
    IReadOnlyList<Resident> GetPreviousResidents();  // Previous tick (for lerp)

    // Events (one-shot notifications)
    GameEvents Events { get; }
}
```

### GameEvents

```csharp
public class GameEvents
{
    // Fired when a task transitions to Completed
    public event Action<TaskId> OnTaskCompleted;

    // Fired when a need drops below critical threshold
    public event Action<ResidentId, string> OnNeedCritical;

    // Fired when tiles are modified (digging, building)
    public event Action<IReadOnlyList<Position>> OnMapChanged;
}
```

### TaskSystem

- **Ordering**: FIFO for "ready" tasks (dependencies met)
- Tasks declare prerequisites; only enter queue when ready
- Residents pick from front of queue based on proximity or priority

### MapSystem

- 2D grid of tiles
- Each tile: position, occupied flag, type (optional)
- Fires `OnMapChanged` when tiles modified
- Query API for pathfinding integration

## Testing Strategy

- Core library has zero Unity dependencies
- Unit tests instantiate GameCore directly
- Integration tests mock event handlers for assertions
- Unity project only handles: rendering, input, audio

## Unity Integration

Unity project imports Core as:
- **Package** (recommended), or
- **Git submodule**

### Simulation Loop (Deterministic)

Simulation runs at a fixed tick rate (e.g., 60 ticks/sec). This ensures deterministic behavior regardless of frame rate.

```csharp
public class GameBootstrap : MonoBehaviour
{
    public float tickInterval = 1f / 60f; // 60 ticks/sec
    private float _accumulator;

    void Update(float deltaTime)
    {
        _accumulator += deltaTime;
        while (_accumulator >= tickInterval)
        {
            _gameCore.Tick();
            _accumulator -= tickInterval;
        }
    }
}
```

### Rendering Loop (Interpolated)

Unity's Update interpolates visual positions between previous and current tick state. This creates smooth animation that lags by one tick.

```csharp
void Update()
{
    float t = _accumulator / tickInterval; // 0-1 interpolation factor

    foreach (var resident in _gameCore.GetCurrentResidents())
    {
        var prev = _gameCore.GetPreviousResidents().First(r => r.Id == resident.Id);
        transform.position = Vector3.Lerp(prev.Position, resident.Position, t);
    }
}
```

### API Usage Summary

Unity calls:

- `GameCore.ConfigureFixedTick(interval)` at startup
- `GameCore.Tick()` in fixed-timestep loop (deterministic)
- `GameCore.GetCurrentResidents()` / `GetPreviousResidents()` for interpolated rendering
- `GameCore.AddTask()` from UI event handlers
- `GameCore.Get*()` for query-only rendering
- Subscribes to `GameCore.Events.*` for state changes

## MVP Scope

### Must Have

- [ ] TaskSystem with FIFO-ready queue
- [ ] MapSystem with tile grid
- [ ] Per-robot energy management (self-managed decay, auto-recharge)
- [ ] Resident entity with inventory (can carry items)

### Future Extensibility

- [ ] Multiple survival needs
- [ ] Task dependencies
- [ ] Navigation/pathfinding
- [ ] Buildings
- [ ] Enemies/threats
