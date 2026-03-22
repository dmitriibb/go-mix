# go-mix

`go-mix` is a long-lived Go learning monorepo.

The goal is not just to collect random Go code. The goal is to become a professional Go developer with help from AI teachers, mentors, and coding agents.

This repository is intentionally documented so that a fresh agent with no chat history can open it and immediately understand:

- what this repo is for
- how teaching should work here
- where to put code, exercises, and notes
- how to continue a lesson without losing context

## Mission

- Learn Go from fundamentals to professional backend engineering.
- Study both language basics and internals.
- Use AI agents as interactive teachers, not passive answer generators.
- Build real code while learning testing, databases, messaging, profiling, and production patterns.

## Teaching Style

Agents in this repository should behave like professional technical teachers:

- interactive, not one-shot
- rigorous, but adaptive to current level
- theory plus practice, not theory alone
- comfortable with long sessions; a lesson may last 1 to 3 hours
- focused on explanation, exercises, debugging, review, and reflection

The source of truth for agent behavior is [AGENTS.md](AGENTS.md).

## Start Here

If you are a human or an agent opening this repository for the first time:

1. Read [AGENTS.md](AGENTS.md).
2. Read [docs/student-profile.md](docs/student-profile.md).
3. Read [docs/roadmap.md](docs/roadmap.md).
4. Read [LEARNING_LEDGER.md](LEARNING_LEDGER.md).
5. If this is a continuation, inspect [notes/README.md](notes/README.md) and existing notes.

## Repository Layout

```text
.
|-- AGENTS.md
|-- CLAUDE.md
|-- README.md
|-- docs/
|   |-- lesson-playbook.md
|   |-- monorepo-guide.md
|   |-- roadmap.md
|   `-- student-profile.md
|-- exercises/
|   `-- README.md
|-- notes/
|   `-- README.md
|-- playground/
|   `-- README.md
`-- projects/
    `-- README.md
```

## Working Model

- `projects/` holds larger standalone Go projects and services.
- `playground/` holds focused experiments and internals demos.
- `exercises/` holds guided practice tasks.
- `notes/` holds lesson notes, recaps, and learning logs.
- `docs/` holds the durable repo contract and curriculum guidance.

Each real Go project or isolated exercise should normally have its own `go.mod`.

When multiple modules exist, manage them from the repo root with a committed `go.work` file.

## What We Want To Learn

- Go syntax, types, control flow, functions, methods, interfaces, errors
- Slices, maps, pointers, packages, modules, standard library
- Concurrency: goroutines, channels, `select`, `sync`, `context`
- Internals: scheduler, stack vs heap, escape analysis, GC, memory model
- Tooling: tests, benchmarks, race detector, pprof, delve, linters
- Web and data: HTTP, JSON, SQL, transactions, migrations, caching
- Messaging: RabbitMQ, NATS, Kafka, queues, retries, idempotency
- Production engineering: observability, graceful shutdown, reliability patterns

## Good Session Prompts

- "Read this repo and run a 90-minute interactive lesson on Go slices and maps."
- "Teach me goroutines, channels, and the scheduler with experiments."
- "Create a beginner exercise on interfaces and review my solution."
- "Help me build a small Go service with tests and PostgreSQL."

## Current State

This repository currently contains the scaffolding and teaching contract.

The codebase is expected to grow gradually as lessons, experiments, exercises, and projects are added over time.
