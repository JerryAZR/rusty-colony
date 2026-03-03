# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the **documentation directory** for ColonyCore, a Rust-based colony simulation game built with [Bevy](https://bevyengine.org/). The mkdocs folder contains design specifications that drive the implementation.

## Tech Stack

- **Language**: Rust
- **Engine**: Bevy (native ECS game engine)
- **Docs**: MkDocs for design documentation

## Documentation Structure

- [index.md](docs/index.md) - Project overview
- [design/architecture.md](docs/design/architecture.md) - Bevy ECS architecture
- [design/ecs-model.md](docs/design/ecs-model.md) - How Bevy ECS maps to colony entities
- [design/component-catalog.md](docs/design/component-catalog.md) - All components and entity archetypes
- [design/systems-catalog.md](docs/design/systems-catalog.md) - All systems and their data access
- [design/task-system.md](docs/design/task-system.md) - Workstation task management
- [design/logistics-system.md](docs/design/logistics-system.md) - Resource transport and delivery
- [design/robot-colony.md](docs/design/robot-colony.md) - Robot behavior design
- [design/structures.md](docs/design/structures.md) - Building and workstation specs
- [ROADMAP.md](docs/ROADMAP.md) - Milestone planning

## Architecture Summary

ColonyCore uses **Bevy ECS**:

- **Components** - Plain data structs (`Position`, `Energy`, `Inventory`)
- **Entities** - IDs that group components (residents, structures, tasks)
- **Systems** - Functions that query and modify component data
- **Resources** - Singleton data (`GameConfig`, `GameTime`)
- **Events** - One-shot messages between systems

Simulation systems run in `FixedUpdate` schedule for deterministic behavior.

## Build Commands

```bash
# Serve documentation locally (from mkdocs/ directory)
cd mkdocs
mkdocs serve

# Build static site
mkdocs build
```

For the Rust project (when implemented):

```bash
# Run the game
cargo run

# Run tests
cargo test

# Check compilation
cargo check
```
