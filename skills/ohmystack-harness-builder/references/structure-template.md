# Structure Examples by Stack

## TypeScript / Node (API)

```
src/
  modules/
    orders/
      application/
      domain/
      infrastructure/
      api/
    payments/
      ...
  shared/
    errors/
    types/
  main.ts
tests/
docs/
  ARCHITECTURE.md
package.json
tsconfig.json
```

## Go

```
cmd/
  api/
    main.go
internal/
  orders/
    application/
    domain/
    infrastructure/
    http/
  shared/
pkg/          # only if truly reusable
docs/
  ARCHITECTURE.md
go.mod
```

## Python (FastAPI / similar)

```
src/
  app/
    modules/
      orders/
        application/
        domain/
        infrastructure/
        api/
      shared/
    main.py
tests/
docs/
  ARCHITECTURE.md
pyproject.toml
```

## Frontend (React / Next-like)

```
src/
  features/
    orders/
      components/
      hooks/
      api/
    auth/
  shared/
    ui/
    lib/
  app/          # or pages/
docs/
  ARCHITECTURE.md
```

## Ultra-minimal (exploration phase)

```
src/
  index.ts      # or main.go / main.py
tests/
docs/
  ARCHITECTURE.md
README.md
```

Only introduce modules after the first real feature boundaries appear.
