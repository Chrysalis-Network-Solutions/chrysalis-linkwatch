
# Chrysalis LinkWatch — Architecture Overview

## 1. Purpose

This document describes the logical architecture of Chrysalis LinkWatch V1.0.

It establishes the main application components, their responsibilities, and their interactions.

This document reflects the approved architecture and is intended to guide implementation, testing, and future maintenance.

The architecture describes the intended system design. Components must not be considered implemented or validated until their implementation and corresponding tests have been completed.

## 2. Architectural Principles

Chrysalis LinkWatch follows these principles:

- Modular monolithic architecture.
- Clear separation of responsibilities.
- Local-first operation.
- Vendor-independent monitoring.
- Asynchronous execution where appropriate.
- Lightweight resource consumption.
- Security by design.
- Persistent and traceable measurement records.
- Evidence-based monitoring and diagnostics.
- Reproducible deployment.

The system must remain practical to operate and maintain without unnecessary infrastructure complexity.

## 3. System Architecture

Chrysalis LinkWatch is designed as a modular monolithic application.

Its logical architecture consists of eight main components:

1. Web Interface
2. Application Layer
3. Probe Engine
4. Scheduler
5. Event Engine
6. Integration Layer
7. Report Engine
8. Persistence Layer

These components operate within a single application deployment.

The architecture does not require microservices, external message brokers, or centralized cloud infrastructure.

## 4. Component Responsibilities

### 4.1 Web Interface

Provides the administrative interface for configuring and monitoring the system.

Responsibilities:

- User authentication.
- Dashboard presentation.
- Target management.
- Probe configuration.
- Incident visualization.
- Historical measurement consultation.
- Report access.
- System health visibility.

The interface communicates with the application through authenticated API endpoints.

### 4.2 Application Layer

Coordinates application use cases and business operations.

Responsibilities:

- Process administrative requests.
- Validate application operations.
- Coordinate services and repositories.
- Enforce application-level rules.
- Provide API responses.
- Coordinate authentication and authorization.

FastAPI manages the application lifecycle through its lifespan mechanism.

### 4.3 Probe Engine

Executes network connectivity and service availability tests.

Supported probe types planned for V1.0:

- ICMP.
- TCP.
- DNS.
- HTTP.
- HTTPS.

Each probe implements a common execution interface and returns a normalized result.

Probe execution must be independent of persistence and incident management.

ICMP execution uses the operating system `ping` command rather than requiring Scapy.

### 4.4 Scheduler

Coordinates the execution of configured probes.

Responsibilities:

- Schedule enabled probe configurations.
- Manage execution intervals.
- Enforce execution timeouts.
- Control concurrent execution.
- Prevent overlapping executions for the same configuration.
- Coordinate graceful shutdown.
- Assign persistent execution sequence numbers.

The scheduler operates as a single logical worker per application instance.

The initial design uses asyncio and does not depend on APScheduler.

### 4.5 Event Engine

Processes completed probe executions and evaluates monitoring state.

Responsibilities:

- Process normalized probe results.
- Maintain consecutive failure and recovery counters.
- Detect incident opening conditions.
- Detect confirmed recovery conditions.
- Maintain incident state.
- Preserve event processing order.
- Prevent duplicate event processing.

The Event Engine operates independently of probe execution and scheduling.

It does not infer root causes or automatically recommend corrective actions.

### 4.6 Integration Layer

Provides communication with supported external network infrastructure.

The initial V1.0 integration target is MikroTik RouterOS 7.

Integration responsibilities:

- Read configured router information.
- Retrieve supported operational information.
- Associate router information with WAN links.
- Provide read-only access.

The integration must not perform router configuration changes.

Optional integrations must not compromise the availability of core monitoring functions when disabled.

### 4.7 Report Engine

Generates operational reports from persisted monitoring information.

Planned formats:

- CSV.
- HTML.

Reports must reflect stored evidence and must not introduce unsupported diagnostic conclusions.

### 4.8 Persistence Layer

Provides persistent storage for application configuration and monitoring history.

The initial database is SQLite.

SQLAlchemy 2 provides asynchronous database access, while Alembic manages schema migrations.

Responsibilities:

- Store monitored targets.
- Store probe configurations.
- Store probe results.
- Store incident records.
- Store event processing state.
- Store execution sequence state.
- Store router and WAN link information.
- Store application settings.
- Preserve historical relationships.

SQLite WAL mode and foreign key enforcement are part of the approved database strategy.

## 5. Logical Execution Flow

The intended monitoring flow is:

1. The Scheduler identifies an eligible probe configuration.
2. The Scheduler reserves an execution sequence.
3. The Probe Engine executes the configured test.
4. The Probe Engine produces a normalized result and effective configuration snapshot.
5. The result is submitted to the persistence processing pipeline.
6. The Event Engine evaluates the result and updates monitoring state.
7. The Persistence Layer stores the result, event state, and incident changes atomically.
8. The Application Layer exposes persisted information through authenticated APIs.
9. The Web Interface presents measurements and incidents.
10. The Report Engine generates reports from persisted records.

The result, event state, and incident updates must be committed within a single database transaction.

## 6. Execution and Persistence Model

Network probes may execute concurrently, subject to the approved global execution limit.

The initial design allows up to 20 concurrent probe executions.

Persistence uses one logical writer to serialize database write operations.

Completed executions enter a bounded in-memory persistence queue.

The persistence pipeline:

- Processes one event transaction at a time.
- Applies bounded retries for transient database failures.
- Preserves execution identity and sequence during retries.
- Applies backpressure when queue capacity is exhausted.
- Does not repeat a network probe because persistence failed.

The initial implementation does not provide a durable result queue. Results pending in memory may be lost after abrupt termination or unrecoverable persistence failure.

## 7. Incident Management

Incident state is maintained independently for each probe configuration.

Default thresholds:

- Three consecutive failures to open an incident.
- Two consecutive successful executions to confirm recovery.

Failure and timeout results affect failure counters.

Error and skipped results do not change failure or recovery counters.

Incident states:

- `open`
- `resolved`
- `closed`

A resolved incident represents confirmed recovery.

A closed incident represents administrative closure, such as the deletion of a monitored target.

Disabling a target or probe configuration does not automatically resolve or close its open incidents.

## 8. Data and Execution Integrity

The system uses UUIDs to identify probe executions.

Persistent incremental sequence numbers establish event ordering for each probe configuration.

The Event Engine must:

- Reject duplicate execution processing.
- Reject out-of-order events.
- Preserve state across application restarts.
- Process accepted events transactionally.
- Maintain independent state for each probe configuration.

Execution configuration snapshots preserve the effective parameters used by each probe execution.

Secrets must never be included in those snapshots.

## 9. Application Lifecycle

FastAPI manages application initialization and shutdown through its lifespan mechanism.

Initialization includes the required application services, database resources, persistence writer, and Scheduler.

The Scheduler must start only once per application instance.

Graceful shutdown must:

- Stop accepting new scheduled executions.
- Cancel pending executions.
- Allow active executions an opportunity to finish.
- Clean up external processes and database resources.
- Respect a maximum shutdown window of 15 seconds.

The deployment must use a single application worker to avoid duplicate Scheduler instances.

## 10. System Health

The application exposes two health endpoints:

- `GET /api/v1/system/health`
- `GET /api/v1/system/ready`

The health endpoint provides a minimal liveness indication.

The readiness endpoint evaluates required internal components:

- Application.
- Database.
- Scheduler.
- Persistence.
- Dependencies.

External WAN availability is not a prerequisite for application health.

Optional integrations must not cause global readiness failure when disabled.

## 11. Security Architecture

Security is implemented across application, database, deployment, and integration boundaries.

The approved design includes:

- One administrative account in V0.1.
- Argon2id password hashing.
- Mandatory authentication for dashboard and API operations.
- Persistent server-side sessions.
- CSRF protection.
- Login rate limiting.
- Protected secret files.
- Sanitized logs.
- Non-root container execution.
- Restricted container capabilities.
- Read-only container filesystem where supported.

See `security.md` for the detailed security requirements.

## 12. Deployment Architecture

The intended deployment model is Docker Compose on Linux.

Supported target architectures:

- ARM64.
- AMD64.

The container must:

- Run as a non-root user.
- Drop unnecessary Linux capabilities.
- Avoid privileged mode.
- Avoid host networking.
- Avoid Docker socket access.
- Use persistent storage.
- Mount secrets read-only.
- Provide a health check.

The deployment must remain manageable within a local network environment.

## 13. Technology Stack

| Area | Technology |
|---|---|
| Language | Python 3.12+ |
| API | FastAPI |
| Validation | Pydantic |
| Configuration | pydantic-settings |
| ORM | SQLAlchemy 2 |
| Database | SQLite |
| Migrations | Alembic |
| Async execution | asyncio |
| HTTP | HTTPX |
| DNS | dnspython |
| Templates | Jinja2 |
| Frontend | HTMX, Bootstrap, Chart.js |
| Testing | pytest |
| Code quality | Ruff |
| Deployment | Docker Compose |

## 14. Scope Boundaries

The initial version does not include:

- Centralized multi-tenant management.
- Mobile applications.
- AI-based predictive failure analysis.
- Automatic router configuration changes.
- General-purpose network discovery.
- Mandatory cloud infrastructure.

Features outside the approved V1.0 scope require an explicit architectural review.

## 15. Implementation Status

This document defines the intended architecture.

The existence of an architectural component does not imply that it has been implemented, tested, or validated.

Implementation and validation status must be tracked separately through development records and acceptance criteria.

---

Copyright (c) 2026 Chrysalis Network Solutions.
