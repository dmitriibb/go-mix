# Monorepo Guide

This repository will contain multiple Go modules over time.

## Directory Roles

### `projects/`

Use this for larger standalone work such as:

- APIs
- CLIs
- workers
- integrations
- multi-package applications

Typical shape:

```text
projects/example-service/
|-- go.mod
|-- cmd/
|   `-- api/
|       `-- main.go
|-- internal/
|   `-- ...
`-- README.md
```

### `playground/`

Use this for focused experiments and throwaway learning spikes such as:

- scheduler demos
- channel experiments
- GC or allocation investigations
- benchmark labs

These can be smaller and less formal than `projects/`, but they should still be understandable.

### `exercises/`

Use this for guided practice.

Typical shape:

```text
exercises/fundamentals/slices-01/
|-- README.md
|-- go.mod
|-- main.go
`-- main_test.go
```

### `notes/`

Use this for durable learning context, not random scratch text.

Examples:

- session recap
- things the learner found confusing
- a list of follow-up topics
- decisions about study direction

## Workspace Conventions

- Commit `go.work` once the repository contains multiple active modules.
- Keep module boundaries explicit.
- Do not create shared packages prematurely.
- Prefer simple layouts at the start; add complexity only when it helps the lesson or the code.

## Naming Guidance

- Use clear, topic-oriented names.
- Prefer names like `http-api`, `worker-pool-demo`, or `postgres-basics`.
- Avoid vague names like `test1`, `play`, or `newapp`.

## Documentation Rule

If you create a new durable project, exercise, or teaching track, add a small README in that directory so the next agent can understand why it exists.
