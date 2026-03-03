# Task System Specification

## Overview

The Task System manages **tasks** - discrete units of work performed **at structures with TaskExecutor components**. Tasks transform items (consume inputs, produce outputs).

**In scope**: Mining coal at a CoalMine, burning fuel at a Charger, crafting items at an Assembler.

**Out of scope**: Transportation and delivery tasks are handled by the Logistics System.

See [Structures](structures.md) for TaskExecutor and Inventory details.

## Core Concepts

### Task Execution

A **Task** represents work to be performed at a structure with a **TaskExecutor** component:

1. Robot travels to the structure
2. Robot performs work according to the Recipe (consume inputs, produce outputs)
3. Task completes, robot becomes available again

### Robot Inventory

Robot inventories are **temporary buffers** only. They hold items during transport but are **not considered during reservation**. A robot picking up items from a workstation is instantaneous (no reservation needed for pickup).

### Task vs Recipe

- **Recipe** - Defined on TaskExecutor, describes what it produces
- **Task** - A request for work, references a TaskExecutor's recipe

## System Boundaries

| Aspect                  | Task System                                 | Logistics System            |
|-------------------------|---------------------------------------------|-----------------------------|
| **Tasks handled**       | Workstation tasks (mining, crafting, fueling) | Transport/delivery tasks    |
| **Work location**       | At workstations                             | Between workstations        |
| **Item transformation** | Yes (consume/produce)                       | No (move only)              |
| **Workstation state**   | Reserves exclusive use                      | Queries inventory levels    |
| **Timing**              | Any ready task can be assigned              | Real-time optimal matching  |

**Example - Coal Production:**

- Task System: Robot works at CoalMine (mining task)
- Logistics System: Robot moves coal from CoalMine to Charger (delivery task)

### Workflow

In Milestone 1, players **do not directly submit tasks**. Instead:

1. **Player configures workstation**: Sets active task count (e.g., "CoalMine with 3 active mining tasks")
2. **Workstation submits tasks**: Creates tasks with `TargetWorkstation` = self position
3. **System assigns tasks**: Finds available robots to complete them

```text
Player → Configure Workstation → Workstation.SubmitTask(TargetWorkstation=selfPos)
                                                    ↓
                                          TaskQueue ← System assigns robot
                                                    ↓
                                          Robot completes task
```

### Workstation Task Submission

Workstations automatically submit tasks based on their configuration:

- **CoalMine**: Submits Mining tasks while active count < configured max
  - Robot travels to CoalMine, performs mining work
  - Produced coal goes to CoalMine's output inventory

Each task includes:

- `TargetWorkstation` = workstation's own position
- `WorkerId` = null (any robot can pick up)

**Note**: Transporting items between workstations is handled by the Logistics System, not Task System.

### Survival Tasks (Charging)

For survival needs like charging:

- **Robot submits charging task**: When a robot needs to charge, it submits a task with:
  - `WorkerId` = self (only this robot can do it)
  - `TargetWorkstation` = null (any available charger can be used)
- **Task System picks station**: The Task System finds and reserves the nearest available charger
- **Robot travels and recharges**: Robot goes to the assigned charger and recharges

```mermaid
flowchart LR
    A[Robot energy low] --> B[SubmitTask<br/>WorkerId=self<br/>TargetWorkstation=null]
    B --> C[TaskSystem assigns<br/>nearest available Charger]
    C --> D[Robot travels to<br/>Charger and recharges]
```

Note: For Milestone 1, charging may be handled automatically by GameCore for simplicity. Future milestones will use the task system for this.

### Task Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Assigned
    Assigned --> InProgress
    InProgress --> Completed
    InProgress --> Paused
    Paused --> Pending
```

- **Pending**: In queue, waiting for workstation to become available
- **Assigned**: Workstation occupied, robot traveling to workstation
- **InProgress**: Robot arrived, workstation processing
- **Paused**: Task interrupted (e.g., robot needs to charge), workstation stays occupied
- **Completed**: Task finished successfully

Note: Failed status is not needed for Milestone 1. If a robot dies, its task becomes Paused (another robot can complete it).

## Task Execution Rules

A structure with TaskExecutor can only execute one task at a time.

**Assignment Conditions:**
1. Structure.TaskExecutor.IsInUse must be false
2. Structure.Inventory must have required ingredients (if any)
3. Structure.Inventory must have space for outputs (if any)
4. If task's `WorkerId` is set, only that robot can be assigned

**On Assignment:**
- Structure.TaskExecutor.IsInUse set to `true`
- Task status changes to `Assigned`
- Robot begins traveling to structure

See [Structures](structures.md) for TaskExecutor and Inventory details.

## Design Principles

1. **Reserve Structure**: Reserve the structure's TaskExecutor for exclusive use when a Pending task is assigned
2. **No Failure**: Tasks never fail in Milestone 1 (robot death becomes paused)
3. **No Splitting**: A task produces fixed output; if you need more, queue more tasks
4. **Single Assignment**: A task is assigned to exactly one robot at a time
5. **FIFO Order**: Normal tasks processed in creation order (fairness)
6. **Robot Inventory is Buffer**: Robot inventory doesn't participate in reservation

## Paused Tasks

When a robot's energy drops below critical threshold, it may pause its current task to go charge.

### Behavior

- **Preserve Reservation**: The workstation remains reserved (exclusive use kept)
- **High Priority**: Paused tasks are treated as highest priority Ready tasks
- **Any Robot**: Paused tasks can be picked up by any robot (not just original)
- **No Penalty Yet**: Future milestones may add completion time penalty

### Why This Works

- Workstation stays reserved → no other task can use it → no resource conflicts
- Original robot releases → energy can recover
- Any robot can complete → work gets done
- High priority → paused work completes before new work starts

## Task Priority

Tasks are assigned in the following priority order:

### 1. Survival Needs (Highest Priority)
When a robot's energy (or other survival need) drops below critical threshold, it immediately seeks a Charger. These tasks take precedence over all other work.

### 2. Paused Tasks
Tasks that were interrupted (e.g., robot had to stop working to charge) are given high priority to resume. The workstation remains reserved, and any available robot can complete the work.

### 3. Recurring Tasks
Workstations configured with repeat (e.g., "repeat 10" or "repeat forever") prefer to have the **same robot** continue working sequentially. This avoids travel time between tasks.

**Implementation - Worker Preference via Task Submission:**

1. **On task completion**: Workstation submits the next recurring task with `WorkerId` set to the robot that just completed the previous task
2. **Assignment**: Task System respects `WorkerId` — only that robot can be assigned (unless blocked by survival needs)
3. **Timeout**: If the preferred worker doesn't accept the task within a threshold (e.g., tick timeout or survival needs), clear `WorkerId` and treat as a normal task

```csharp
// When submitting recurring task
task.WorkerId = previousWorker;

// TaskSystem assignment logic
if (task.WorkerId != null && task.WorkerId.IsAvailable) {
    AssignTo(task, task.WorkerId);
} else {
    // Downgrade to normal task - clear preference
    task.WorkerId = null;
    // Add to normal queue with FIFO
}
```

### 4. Normal Tasks (Lowest Priority)
Standard auto-submitted workstation tasks. Among these, FIFO order applies (creation order).

### Priority Summary

| Priority | Task Type | Assignment Logic |
|----------|-----------|------------------|
| 1 (highest) | Survival needs | Robot self-assigns to nearest Charger |
| 2 | Paused tasks | Any robot, workstation stays reserved |
| 3 | Recurring tasks | Same robot preferred (continuity) |
| 4 (lowest) | Normal tasks | Any robot, FIFO order |

## Data Model

### Recipe

See [Structures](structures.md#taskexecutor) for Recipe details.

### Task

```
- Id: TaskId
- Status: TaskStatus
- TargetStructure: StructureId?        (null = find suitable structure by recipe, set when assigned)
- RequiredRecipe: Recipe?                (null when TargetStructure is set, else recipe to find)
- WorkerId: ResidentId?             (null = any robot; non-null = required worker)
```

**Examples:**
- **Mining task**: `TargetStructure = coalMineStructureId`, `RequiredRecipe = null`
- **Charging task**: `TargetStructure = null`, `RequiredRecipe = ConsumeFuel`

## Public API

TaskSystem is **internal** to GameCore. GameCore orchestrates the tick loop and routes queries to appropriate systems.

### TaskSystem → GameCore Interface

```csharp
class TaskSystem
{
    // Called each tick by GameCore
    void Tick(IRobotPool robotPool);

    // Called by Workstation to submit tasks
    TaskId SubmitTask(Workstation workstation, TaskPriority priority, ResidentId? preferredWorker = null);

    // Called by Robot when survival need is critical (e.g., needs to charge)
    TaskId SubmitSurvivalTask(ResidentId robotId, Recipe recipe);
}

enum TaskPriority
{
    Survival = 1,   // Highest - robot must charge/eat/etc
    Paused = 2,     // Workstation reserved, any robot can take
    Recurring = 3,  // Prefer same worker for continuity
    Normal = 4,     // Lowest - FIFO order
}
```

### Workstation Management (TBD)

The external API for configuring workstation task submission is **TBD** and depends on how workstations are managed. For example:

- Player configures "3 active mining tasks" on CoalMine
- Workstation internally tracks active vs. max tasks
- Workstation calls `TaskSystem.SubmitTask(workstation, TaskPriority.Normal)` as needed

### Robot Pool

Robots are managed at the GameCore level (or dedicated RobotSystem), shared between TaskSystem and LogisticsSystem:

```csharp
interface IRobotPool
{
    IReadOnlyList<ResidentId> GetAvailableRobots();  // Not currently working
    ResidentId GetNearestAvailable(Position near);
    void Assign(Robot robot, Task task);
    void Release(Robot robot, Task completedTask);  // May set preferred worker for recurring
}
```

### TaskSystem → Presentation

TaskSystem does not expose a public query API directly. GameCore routes queries:

| Query | Handler |
|-------|---------|
| Get all tasks | GameCore.GetTasks() |
| Get tasks by status | GameCore.GetTasksByStatus(TaskStatus) |
| Get task at workstation | GameCore.GetTaskAt(Position) |
| Get robot's current task | GameCore.GetRobotTask(ResidentId) |

**Implementation choice**: Use polling (query each frame) or event-driven (subscribe to changes).

```csharp
// Option 1: Polling
foreach (var task in gameCore.GetTasksByStatus(TaskStatus.InProgress)) {
    RenderTaskProgress(task);
}

// Option 2: Events
gameCore.Events.OnTaskStatusChanged += (taskId, oldStatus, newStatus) => {
    // Handle transition
};
```

### Events (TaskSystem → GameCore)

```csharp
class TaskEvents
{
    public event Action<TaskId, TaskStatus> OnTaskStatusChanged;
    public event Action<TaskId> OnTaskCompleted;  // For recipe completion, inventory updates
    public event Action<ResidentId, TaskId> OnTaskAssigned;  // Robot started traveling
}
```

## Open Questions

- [ ] Workstation management API (player configuration)
- [ ] Exact robot pool interface
- [ ] Query vs event-driven presentation pattern

## Implementation Notes

- Tasks should be structs for value semantics
- Workstations are reference types (classes) for mutability
- TaskSystem manages reservation state
- GameCore orchestrates task processing in tick loop
- Unity subscribes to events and queries state for rendering
