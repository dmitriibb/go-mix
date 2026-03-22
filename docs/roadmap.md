# Go Learning Roadmap

This roadmap is intentionally practical. It is not a rigid curriculum; agents should adapt pace and order to the learner's progress.

## Phase 1: Fundamentals

Primary goal: become comfortable writing small Go programs without guessing.

Topics:

- modules, packages, and project layout
- variables, constants, types, zero values
- functions, control flow, loops, and conditionals
- arrays, slices, maps, strings, and runes
- structs, methods, pointers, and interfaces
- errors, panics, and idiomatic error handling
- standard library basics

Suggested artifacts:

- small CLIs
- data-structure exercises
- table-driven unit tests

## Phase 2: Design With Go

Primary goal: write code that feels idiomatic instead of transliterated from another language.

Topics:

- composition over inheritance
- interface design
- package boundaries
- dependency injection in Go style
- JSON, file I/O, configuration, and environment handling
- common standard library patterns

Suggested artifacts:

- small services or CLI tools
- refactoring exercises
- interface and testing exercises

## Phase 3: Concurrency And Internals

Primary goal: understand what the runtime is doing and how that affects program behavior.

Topics:

- goroutines and channels
- `select`, cancellation, and `context`
- `sync` primitives and when to use them
- the scheduler
- stack vs heap
- escape analysis
- garbage collection
- the memory model and race conditions

Suggested artifacts:

- concurrency playgrounds
- race detector demos
- benchmarks and profiling exercises

## Phase 4: Tooling And Engineering Quality

Primary goal: get comfortable with the tools professional Go developers use to validate and inspect code.

Topics:

- unit tests and table-driven tests
- subtests, test helpers, and test organization
- fuzzing
- benchmarks
- profiling with `pprof`
- debugging with Delve
- linting and static analysis
- module and workspace management

Suggested artifacts:

- benchmark labs
- profiling exercises
- deliberately broken code to debug

## Phase 5: Data And APIs

Primary goal: build backend services that talk to the outside world correctly.

Topics:

- `net/http`
- routing and middleware
- JSON APIs
- SQL basics
- transactions
- migrations
- caching
- repository and service design tradeoffs

Suggested artifacts:

- REST APIs
- CRUD services
- database-backed exercises

## Phase 6: Messaging And Distributed Patterns

Primary goal: understand asynchronous workflows and service integration patterns.

Topics:

- queues vs streams
- RabbitMQ, NATS, Kafka, or similar tools
- publishers, consumers, retries, backoff
- idempotency
- dead-letter flows
- eventual consistency
- outbox-style patterns

Suggested artifacts:

- small event-driven demo systems
- retry and idempotency exercises

## Phase 7: Production Readiness

Primary goal: write Go services that can survive real-world usage.

Topics:

- configuration strategy
- structured logging
- metrics and tracing
- health checks
- graceful shutdown
- timeouts and cancellation
- observability and debugging in production
- reliability tradeoffs

Suggested artifacts:

- service hardening tasks
- incident-style debugging exercises

## Phase 8: Portfolio Projects

Primary goal: combine the earlier phases into complete projects with increasing realism.

Possible project directions:

- REST API with PostgreSQL and tests
- worker service with message queue integration
- CLI tool with concurrency and profiling
- small distributed demo with retries and observability

## Default Teaching Pattern

For any phase, prefer:

1. short theory chunk
2. prediction or discussion
3. coding or experiment
4. review and correction
5. recap and next step
