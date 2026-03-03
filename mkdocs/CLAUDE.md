# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the **documentation directory** for ColonyCore, a Unity-based colony simulation game. The mkdocs folder contains design specifications that drive the implementation in the parent directory.

## Build Commands

```bash
# Serve documentation locally (from mkdocs/ directory)
mkdocs serve

# Build static site
mkdocs build
```

## Documentation Structure

- [index.md](docs/index.md) - Project overview
- [design/architecture.md](docs/design/architecture.md) - Core architecture, API design, Unity integration
- [design/task-system.md](docs/design/task-system.md) - Workstation task management specification
- [design/logistics-system.md](docs/design/logistics-system.md) - Resource transport and delivery specification
- [ROADMAP.md](docs/ROADMAP.md) - Milestone planning

## Architecture Summary

ColonyCore uses a **Service-Based Architecture** with **Entity Component Pattern**:

- **GameCore** - Entry point facade holding references to each system
- **TaskSystem** - Manages workstation tasks (mining, crafting, fueling)
- **MapSystem** - Manages 2D tile grid
- **LogisticsSystem** - Orchestrates resource flow between workstations
