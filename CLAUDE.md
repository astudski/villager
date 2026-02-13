# CLAUDE.md — Villager

This file provides guidance for AI assistants working in this repository.

## Project Overview

Villager is a new project. This document should be updated as the codebase evolves.

## Repository Structure

```
villager/
├── CLAUDE.md          # AI assistant guidance (this file)
└── (project files to be added)
```

> **Note:** This repository is in its initial state. Update this section as directories and modules are added.

## Development Setup

### Prerequisites

_(To be documented once the tech stack is chosen.)_

### Installation

```sh
# Clone the repository
git clone <repo-url>
cd villager

# Install dependencies (update command based on package manager)
# npm install / yarn / pnpm install / pip install -r requirements.txt / etc.
```

### Running the Project

```sh
# (Add run commands here once the project has an entry point)
```

## Development Workflow

### Branching

- Feature branches should follow the pattern: `<author>/<description>`
- Keep commits small and focused with clear messages

### Testing

```sh
# (Add test commands here once a testing framework is set up)
```

### Linting & Formatting

```sh
# (Add lint/format commands here once tooling is configured)
```

### Building

```sh
# (Add build commands here once a build system is configured)
```

## Code Conventions

- Write clear, self-documenting code; only add comments where logic is non-obvious
- Keep functions small and focused on a single responsibility
- Prefer explicit over implicit behavior
- Handle errors at system boundaries (user input, external APIs), trust internal code

## AI Assistant Guidelines

When working in this repository:

1. **Read before writing** — Always read existing code before proposing changes
2. **Minimal changes** — Only make changes that are directly requested or clearly necessary
3. **No over-engineering** — Avoid adding abstractions, helpers, or features beyond what is asked
4. **Run checks** — Run tests, linting, and builds after making changes to confirm nothing is broken
5. **Update this file** — When adding new tooling, frameworks, or significant architectural decisions, update this CLAUDE.md to reflect the current state of the project
