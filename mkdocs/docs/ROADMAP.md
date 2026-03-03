# ColonyCore Roadmap

## Milestone 1: Core Colony Simulation

### Overview

Initial colony with 3-5 robots, coal mining, and auto-recharging.

### Features

#### Entities

- [ ] **Resident (Robot)**
  - ID and position (data container)
  - Energy need (0-100) - self-managed decay and auto-recharge
  - Inventory - can carry items (e.g., coal)

- [ ] **Coal Deposit**
  - Infinite resource tile
  - Extractable via mining task

- [ ] **Coal-Powered Charger**
  - Accepts coal as fuel
  - Recharges nearby robots when fueled

- [ ] **Coal Item**
  - Resource item that can be carried/transported

#### Systems

- [ ] **TaskSystem**
  - `MineCoalTask` - extract coal from deposit
  - `TransportCoalTask` - move coal from deposit to charger
  - FIFO queue with task assignment to nearest available robot

#### Robot Behavior

- Each robot manages its own energy (0-100)
- Energy decays over time at fixed rate
- Auto-recharge: robot seeks charger when energy < 20%
- Fires `OnNeedCritical` when energy depleted

#### Initial State

- 3-5 robots spawned at colony center
- 1 coal deposit at fixed location
- 1 charger placed near robots
- Initial coal in deposit (infinite)

### Technical Requirements

- Fixed tick rate: 60 ticks/sec
- Deterministic simulation
- Dual snapshot for interpolation (current + previous residents)

---

## Milestone 2: Task Dependencies & Priorities

*Future milestone placeholder*

---

## Milestone 3: Pathfinding & Navigation

*Future milestone placeholder*
