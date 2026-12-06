Architecture Template
Use this as a starting point for `ARCHITECTURE.md`. Keep it short and update it as decisions are made.

```markdown
# Architecture

## Intent

<!-- 1-2 sentences: what the system is and the main architectural goal -->

## Style

- Current style: Modular Monolith
- Rationale: Start simple, keep clear module boundaries, evolve only when pain appears.

## Modules / Bounded Contexts (initial)

- `xxx` — responsibility
- `yyy` — responsibility

## Key Decisions

| Decision         | Rationale                                             | Date       |
| ---------------- | ----------------------------------------------------- | ---------- |
| Modular monolith | Faster feedback, lower operational complexity for now | YYYY-MM-DD |
| ...              | ...                                                   | ...        |

## Conventions

- New features live inside the corresponding module under `src/modules/<name>/`
- Domain logic stays free of framework details
- Prefer explicit errors over exceptions when it improves clarity
- Tests follow the same module structure

## Evolution triggers

Add more structure only when one of these becomes true:

- A module has clear independent deployment or scaling needs
- The team is stepping on each other frequently inside the same files
- A part of the domain needs strong transactional consistency boundaries
```
