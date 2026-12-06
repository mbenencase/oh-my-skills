# Architecture Intentions

## Current Style
- Modular monolith
- Clear folder boundaries (domain / application / infrastructure)
- No direct database access from controllers/handlers

## Non-negotiables
- The system shall keep domain logic free of framework dependencies
- When a new feature is added, it shall live inside its own module/folder

## Preferred patterns
- Prefer composition over inheritance
- Prefer explicit dependencies (constructor injection)
