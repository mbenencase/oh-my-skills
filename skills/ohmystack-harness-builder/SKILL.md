---
name: ohmystack-harness-builder
description: Create the initial project harness for greenfield projects. Use when starting a new project, scaffolding the foundation, setting up architecture skeleton, creating project structure, or when the user asks for harness, bootstrap, scaffold, or initial setup. Generates Architecture.md, folder structure, and lightweight conventions without over-constraining the codebase.
---

# Mstack Harness Builder

Create a solid, lightweight foundation for a new project so development stays consistent without forcing heavy frameworks or patterns from day one.

## When to use

- Starting a greenfield project
- User says "cria o harness", "monta a estrutura inicial", "bootstrap do projeto", "scaffold"
- Before implementing the first features
- When the repository is empty or almost empty

## Core principles

1. **Lightweight by default** — Prefer modular monolith + clear boundaries over microservices or complex DDD tactical patterns unless the domain clearly needs them.
2. **Architecture as living document** — Always create/update `ARCHITECTURE.md` (or `docs/ARCHITECTURE.md`) with decisions and intentions.
3. **Progressive structure** — Start simple. Add folders and conventions only when they pay off.
4. **Make the next step obvious** — The harness should make it easy for the agent (and humans) to know where new code belongs.

## Workflow

### 1. Gather context (ask only what is missing)

Ask the user (or infer from conversation) for:

- Primary language / runtime (TypeScript, Go, Python, etc.)
- Type of project (API, web app, CLI, library, full-stack)
- Preferred style (minimal, modular monolith, hexagonal, etc.)
- Any hard constraints (must use specific frameworks, monorepo, etc.)

If the user already gave enough information, proceed without asking.

### 2. Create the Architecture Brief

Create or update `ARCHITECTURE.md` at the root (or `docs/ARCHITECTURE.md`) with this structure:

```markdown
# Architecture

## Intent

One or two sentences describing what the system is and the main goal of the architecture.

## Style

- Current style: Modular Monolith (or whatever was chosen)
- Rationale: ...

## Bounded Contexts / Modules (initial)

- List the main modules/contexts discovered so far

## Key Decisions

| Decision | Rationale | Date |
| -------- | --------- | ---- |
| ...      | ...       | ...  |

## Conventions

- Where new features live
- How to name things
- Testing approach
- Error handling style

## Evolution notes

- What we deliberately left simple for now
- Triggers that would justify more structure
```

Keep this document short and honest. Prefer "we chose X for now" over absolute statements.

### 3. Create the folder structure

Generate a minimal but clear structure appropriate to the language and project type.

**Recommended default (backend/API – TypeScript/Node example):**

```
src/
  modules/           # or contexts/
    <module-name>/
      application/   # use cases / services
      domain/        # entities, value objects, domain services (keep thin)
      infrastructure/# repositories, external adapters
      api/           # controllers, routes, DTOs
  shared/            # cross-cutting (errors, logging, types)
  main.ts            # or index.ts composition root
tests/
docs/
  ARCHITECTURE.md
```

Adapt aggressively to the language:

- Go → `cmd/`, `internal/`, `pkg/`
- Python → `src/<package>/`, `tests/`
- Frontend → `src/features/`, `src/shared/`, `src/app/`

Do **not** create empty folders for every possible future concern. Create only what is needed for the first features.

### 4. Add minimal supporting files

- `README.md` with project name, short description, and how to run
- Basic config files if missing (`.gitignore`, `tsconfig.json`, `package.json`, etc.) — only the essentials
- A simple `Makefile` or `justfile` / scripts section if useful
- Placeholder for the first module if the user already named one

### 5. Confirm and hand over

After creating the files, summarize:

- What was created
- The architectural intention recorded
- Suggested next step (usually: clarify the first feature with EARS / Event Storming, then implement)

## Anti-patterns to avoid

- Creating a full hexagonal/ports-and-adapters skeleton when the project is still exploring the domain
- Adding CQRS, Event Sourcing, or many layers "just in case"
- Generating dozens of empty folders
- Forcing a specific framework if the user did not ask for it
- Writing long architectural essays instead of a concise living document

## Integration with other skills

- After the harness is ready, prefer using **mstack-bdd** (or EARS) to clarify the first features.
- Use Event Storming / domain exploration when the domain is complex before locking the module boundaries.
- Keep `ARCHITECTURE.md` updated as decisions evolve.

## Output style

- Prefer creating real files over just describing the structure.
- Be explicit about what was created and why.
- If the user wants a different style (e.g. more DDD tactical, or ultra-minimal), adapt and record the decision in `ARCHITECTURE.md`.
