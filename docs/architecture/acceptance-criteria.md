
# Acceptance Criteria

## 1. Purpose

This document defines the acceptance criteria for Chrysalis LinkWatch.

Its purpose is to establish objective and verifiable conditions for evaluating the implementation, behavior, security, and deployment of the application.

Acceptance criteria must be traceable to the approved architecture, data model, security requirements, and architectural decisions.

## 2. Acceptance Principles

All acceptance criteria must follow these principles:

- **Verifiability:** each criterion must be testable through observable evidence.
- **Traceability:** each criterion must correspond to an approved requirement or architectural decision.
- **Reproducibility:** tests must produce consistent results under documented conditions.
- **Evidence-based validation:** a criterion is accepted only when its expected behavior has been demonstrated.
- **Scope control:** acceptance tests must not introduce functionality outside the approved V1.0 scope.
- **Implementation independence:** documentation or example code alone does not constitute implementation evidence.

## 3. Acceptance Status

Each criterion must be assigned one of the following statuses:

- `not_implemented`: implementation has not started or is not available.
- `implemented`: implementation exists but has not completed acceptance validation.
- `passed`: implementation has successfully met the defined acceptance conditions.
- `failed`: validation identified behavior that does not meet the acceptance conditions.
- `blocked`: validation cannot proceed because of an unresolved dependency or external condition.

A criterion must not be marked as `passed` without recorded verification evidence.

## 4. Acceptance Scope

Acceptance validation covers the approved Chrysalis LinkWatch V1.0 scope:

- Monitoring target and probe configuration.
- ICMP, TCP, DNS, and HTTP/HTTPS probe execution.
- Probe scheduling and execution control.
- Result persistence and execution integrity.
- Incident detection, recovery, and administrative closure.
- Dashboard and authenticated API access.
- Data retention.
- CSV and HTML reporting.
- Initial read-only MikroTik RouterOS 7 integration.
- Application health and readiness.
- Security controls.
- Docker Compose deployment on ARM64 and AMD64.

Features explicitly excluded from V1.0 must not be included as acceptance requirements.

## 5. Verification Methods

Acceptance criteria must be verified using one or more of the following methods.

### 5.1 Unit Testing

Unit tests verify individual functions, classes, and isolated application components.

They must cover:

- Input validation.
- Probe result normalization.
- Event Engine state transitions.
- Execution sequence validation.
- Configuration validation.
- Data transformation and serialization.
- Security-related application logic.

### 5.2 Integration Testing

Integration tests verify the interaction between application components and infrastructure dependencies.

They must cover:

- Scheduler and Probe Engine interaction.
- Probe Engine and Persistence Layer interaction.
- Event Engine and database transactions.
- FastAPI and application services.
- SQLAlchemy and SQLite behavior.
- Authentication and session persistence.
- Report generation and stored monitoring results.

### 5.3 System Testing

System tests verify complete application workflows.

They must cover:

- Administrator authentication and dashboard access.
- Target and probe configuration.
- Scheduled monitoring execution.
- Result collection and persistence.
- Incident creation and recovery.
- Application health and readiness.
- Data retention.
- CSV and HTML report generation.

### 5.4 Deployment Validation

Deployment validation must be performed in the intended container environment.

It must cover:

- Docker Compose startup and shutdown.
- Persistent data storage.
- Container permissions and security restrictions.
- Secret file access.
- Health checks.
- Application operation under the configured resource constraints.
- ARM64 and AMD64 image compatibility.

### 5.5 Hardware and Environment Validation

Tests involving operating system behavior, network connectivity, or container capabilities must be validated in representative environments.

Results obtained in one architecture or hardware platform must not automatically be considered valid for another.

### 5.6 Verification Evidence

Every accepted criterion must have recorded evidence.

Evidence may include:

- Automated test results.
- Test execution logs.
- API responses.
- Database state verification.
- Container inspection results.
- Deployment test results.
- Reproducible manual test procedures.

The evidence must identify the criterion, test conditions, expected result, actual result, and validation outcome.

A test that has not been executed must not be reported as passed.

## 6. Monitoring Configuration Acceptance Criteria

### 6.1 Target Management

**AC-01 — Initial Configuration**

- A new installation must start without preconfigured monitoring targets.
- The administrator must create monitoring targets manually.
- The application must not perform automatic network discovery.

**AC-02 — Target Management Access**

- Only the authenticated administrator can create, modify, enable, disable, or soft-delete monitoring targets.
- Unauthenticated requests must be rejected.

**AC-03 — Target Validation**

- Valid target configurations must be accepted.
- Invalid target configurations must be rejected before execution.
- Validation must follow the approved security requirements.

**AC-04 — Target Soft Deletion**

- Soft deletion must set `deleted_at` and disable the target and its probe configurations.
- Open incidents associated with the target must be administratively closed.
- The incident status must become `closed`, with `closure_reason='target_deleted'`.
- Administrative closure must set `closed_at` to UTC, keep `resolved_at` NULL, and leave `duration_seconds` NULL.
- Existing results and incident history must remain available.
- Deleted targets must not generate new probe executions.

**AC-05 — Target History Preservation**

- Deleting a target must not physically remove its associated historical records.
- Creating a new target with the same hostname or IP address must generate independent identifiers and monitoring state.
- A new target must not inherit incidents, event counters, execution sequences, or monitoring state from a previously deleted target.

### 6.2 Probe Configuration

**AC-06 — Manual Probe Configuration**

- The administrator must create probe configurations manually.
- Each probe configuration must belong to an existing monitored target.
- The administrator must configure the supported execution parameters.

**AC-07 — Supported Probe Types**

The application must support the following probe types:

- ICMP.
- TCP.
- DNS.
- HTTP/HTTPS.

Each probe type must validate its configuration according to its defined requirements.

**AC-08 — Independent Probe Configuration**

- Each probe configuration must maintain independent execution and incident state.
- Multiple configurations associated with the same target must be evaluated independently.

**AC-09 — Probe Configuration Changes**

- Operational parameter changes must apply to subsequent executions.
- Changing the probe type or its technical target must create a new probe configuration.
- Historical results and incident records must remain associated with their original configuration.

**AC-10 — Disable and Reactivation**

- Disabling a target or probe configuration must prevent new executions.
- An active execution must be allowed to finish normally.
- Disabling must not automatically close an open incident.
- Reactivation must preserve the existing execution sequence, event counters, and historical state.
- Reactivated configurations must become immediately eligible for execution.
- Reactivation must not generate synthetic probe results or artificial downtime incidents.
## 7. Scheduler and Probe Execution Acceptance Criteria

### 7.1 Scheduler

**SCH-AC-01 — Single Scheduler Instance**

- Only one Scheduler instance may run within an application process.
- The Scheduler must be initialized through the FastAPI application lifecycle.
- API endpoints must not create or start Scheduler instances.

**SCH-AC-02 — Global Concurrency Limit**

- The Scheduler must execute no more than 20 probes concurrently across all configurations.

**SCH-AC-03 — Fixed-Delay Execution**

- The next execution of a probe configuration must be scheduled after the previous execution finishes, plus its configured interval.
- Execution intervals must not cause overlapping executions.

**SCH-AC-04 — No Overlapping Executions**

- A probe configuration must never have more than one active execution.
- A configuration with an active execution must not start another execution.

**SCH-AC-05 — Pending Execution Queue**

- Pending executions must be processed in FIFO order according to their scheduled time.
- A probe configuration may have no more than one pending execution.
- Pending executions must be validated against the current configuration before execution.
- The Scheduler must not execute a pending configuration that has been disabled or deleted.

**SCH-AC-06 — Configuration Refresh**

- Configuration changes must be detected within a maximum of 5 seconds.
- Updated operational parameters must apply to the next execution.
- An active execution must retain the parameters with which it started.

**SCH-AC-07 — Disable Behavior**

- Disabling a target or probe configuration must prevent new executions.
- Active executions must be allowed to finish normally.
- Disabling must not automatically cancel an active execution or close an open incident.

**SCH-AC-08 — Restart Behavior**

- After application restart, enabled probe configurations must become immediately eligible for execution.
- The Scheduler must not execute missed or overdue runs as catch-up executions.
- Existing execution sequences must be preserved across restarts.

**SCH-AC-09 — Execution Timeout**

- Each execution must respect the timeout configured for its probe configuration.
- Timeout handling must be delegated to the execution lifecycle and must not leave an execution running indefinitely.
- External processes associated with an execution must be terminated when the execution times out or is cancelled.

**SCH-AC-10 — Graceful Shutdown**

- On SIGTERM or SIGINT, the Scheduler must stop scheduling new executions.
- Pending executions must be cancelled.
- Active executions must be given an opportunity to finish normally.
- The complete shutdown process must not exceed 15 seconds.
- Remaining active executions must be cancelled when the shutdown deadline is reached.
- External processes and application resources must be cleaned up.

**SCH-AC-11 — Persistent Execution Sequence**

- The Scheduler must reserve an execution sequence before starting each probe execution.
- Sequence reservation must be atomic and persistent.
- The first sequence for a new probe configuration must be 0.
- Sequence numbers must never be reused.
- Sequence gaps are acceptable.
- Execution sequences must persist across application restarts, disablement, and reactivation.

**SCH-AC-12 — Single Application Worker**

- The application must operate with a single worker per instance.
- Multiple application workers must not independently start duplicate Scheduler instances.

### 7.2 Probe Engine

**PE-AC-01 — Common Probe Interface**

- All probe types must implement the common `ProbeInterface` execution contract.
- Probe execution must receive the effective configuration and a unique execution identifier.
- Probe execution must return a normalized `ProbeResult`.

**PE-AC-02 — ICMP Probe**

- The ICMP probe must use the operating system's `ping` command.
- The implementation must support IPv4 and IPv6 targets.
- ICMP execution must not require Scapy or additional Linux capabilities by default.
- External ping processes must be terminated when an execution times out or is cancelled.

**PE-AC-03 — TCP Probe**

- The TCP probe must attempt to establish a connection to the configured hostname or IP address and port.
- Connection attempts must respect the configured timeout.
- The result must distinguish successful connections from connection failures and timeouts.

**PE-AC-04 — DNS Probe**

- The DNS probe must execute DNS queries using the configured query parameters.
- The result must record the resolved address or relevant DNS response information.
- DNS failures and timeouts must be represented using the common result contract.

**PE-AC-05 — HTTP/HTTPS Probe**

- The HTTP/HTTPS probe must perform requests against the configured URL.
- The implementation must support the approved HTTP and HTTPS configuration options.
- The result must record the HTTP response code and available execution metrics.
- Automatic redirects must not be followed.

**PE-AC-06 — Probe Configuration Validation**

- Each probe type must validate its required parameters before execution.
- Invalid configurations must be rejected before network execution.
- Validation must comply with the approved target validation and security requirements.

**PE-AC-07 — Execution Timeout**

- Every probe execution must respect its configured timeout.
- A timeout must produce a result with status `timeout`.
- Timed-out executions must not remain active indefinitely.
- External processes and pending network operations must be terminated or cancelled appropriately.

**PE-AC-08 — Standardized Result Status**

- Every probe result must use one of the following statuses:
  - `success`
  - `failure`
  - `timeout`
  - `error`
  - `skipped`
- Probe implementations must use these statuses consistently.

**PE-AC-09 — Result Normalization**

- Every probe execution must return a result conforming to the approved `ProbeResult` contract.
- Common execution fields must be populated consistently.
- Probe-specific measurements must be stored in the `details` field.
- The effective configuration used for execution must be preserved separately from the result measurements.

**PE-AC-10 — Internal Error Isolation**

- Internal Runner or Probe Engine errors must produce an `error` result when an execution result can be generated.
- Internal execution errors must not be interpreted as confirmed network connectivity failures.
- Internal errors must not independently trigger connectivity incidents.
- Errors must be recorded without exposing secrets or sensitive information.

## 8. Event Engine and Persistence Acceptance Criteria

### 8.1 Event Engine

**EE-AC-01 — Event Processing**

- Every accepted probe execution result must be processed by the Event Engine.
- Event processing must follow the approved execution ordering and integrity rules.

**EE-AC-02 — Independent Event State**

- Each probe configuration must maintain independent event counters and incident state.
- Multiple probe configurations associated with the same target must be evaluated independently.

**EE-AC-03 — Failure Detection**

- Results with status `failure` or `timeout` must increment the consecutive failure counter.
- A successful result must reset the consecutive failure counter.

**EE-AC-04 — Incident Creation**

- An incident must be opened when the configured consecutive failure threshold is reached.
- A probe configuration must not have more than one open incident at a time.
- Incident creation must be associated with the corresponding probe configuration.
- Unless explicitly configured otherwise, the default failure threshold must be 3 consecutive `failure` or `timeout` results.

**EE-AC-05 — Recovery Detection**

- Results with status `success` must increment the consecutive recovery counter.
- A failure or timeout must reset the consecutive recovery counter.

**EE-AC-06 — Incident Resolution**

- An open incident must be resolved when the configured consecutive recovery threshold is reached.
- Resolution must record the recovery timestamp and incident duration.
- A resolved incident must not automatically return to the open state.
- Unless explicitly configured otherwise, the default recovery threshold must be 2 consecutive `success` results.
- `resolved_at` must record the timestamp when recovery is confirmed.
- `duration_seconds` must represent the elapsed time between `started_at` and `resolved_at`.

**EE-AC-07 — Neutral Results**

- Results with status `error` or `skipped` must not increment or reset failure or recovery counters.
- Neutral results must advance the event processing sequence.
- Neutral results must not independently create, resolve, or close incidents.

**EE-AC-08 — Incident Lifecycle**

- Incidents must use the following statuses:
  - `open`
  - `resolved`
  - `closed`
- Open incidents must have no resolution or administrative closure timestamp.
- Resolved incidents must have a resolution timestamp and no administrative closure timestamp.
- Administratively closed incidents must have a closure timestamp, no resolution timestamp, and a closure reason.
- Administrative closure must not be interpreted as confirmed connectivity recovery.

**EE-AC-09 — Current Threshold Policy**

- Event Engine must evaluate results using the threshold policy in effect when each result is processed.
- Threshold changes must apply to subsequent event processing.
- Threshold changes must not retroactively modify previously processed incidents or event history.

**EE-AC-10 — Evidence-Based Incident Information**

- Incident information must be based on recorded probe results and verified measurements.
- The incident cause field must describe factual failure information.
- The application must not infer or assert unverified causes involving ISPs, routers, firewalls, or other network components.
- Missing measurements must not be interpreted as confirmed availability or confirmed connectivity failure.

### 8.2 Persistence

**PE-R-AC-01 — Atomic Result Processing**

- Probe result persistence, event state updates, and incident creation, modification, or resolution must occur within a single database transaction.
- All related changes must be committed together.
- If any operation fails, the complete transaction must be rolled back.
- A partially processed probe result must never be committed.

**PE-R-AC-02 — Transaction Management**

- Database operations associated with a probe execution result must be coordinated through a Unit of Work.
- Each Unit of Work must use its own database session.
- Repository operations must not independently commit transactions.
- Network operations must never execute inside a database transaction.
- Database transactions must remain as short as reasonably possible.

**PE-R-AC-03 — Execution Ordering**

- Every probe execution result must be validated against the persistent execution sequence for its probe configuration.
- Only results with a sequence greater than the last processed sequence may be accepted.
- Accepted results must advance the corresponding event processing sequence.
- Rejected results must not modify persisted monitoring state.

**PE-R-AC-04 — Duplicate Execution Handling**

- Each execution must have a unique `execution_id`.
- An execution already successfully persisted must not be processed again.
- Repeated delivery of the same execution must be handled idempotently.
- Reuse of an existing `execution_id` with different execution content must produce an integrity error.

**PE-R-AC-05 — Out-of-Order Execution Handling**

- Results with a sequence lower than the last successfully processed sequence must be rejected as out of order.
- A repeated sequence must be treated as a duplicate or an integrity conflict, according to its execution identity and content.
- Rejected out-of-order results must not create probe results, modify event counters, or alter incidents.
- Timestamp anomalies must be recorded without overriding the persistent sequence ordering rules.

**PE-R-AC-06 — Persistent Sequence Reservation**

- Execution sequences must be reserved atomically and persisted before probe execution begins.
- Sequence reservation must be independent of the transaction used to persist the execution result.
- Reserved sequence numbers must never be reused.
- Sequence gaps caused by failed, cancelled, or interrupted executions are acceptable.
- Execution sequences must remain persistent across application restarts, disablement, and reactivation.

**PE-R-AC-07 — Persistence Retry Policy**

- Transient persistence failures must be retried using the approved retry policy.
- The policy must allow one initial attempt followed by a maximum of three retries.
- Retry delays must be 250 ms, 500 ms, and 1000 ms.
- Every retry must use the same `execution_id`, sequence, and probe result.
- Each retry must execute within a new database transaction.
- Persistence retries must never repeat the original network probe.
- The persistence layer must detect whether an execution has already been committed before attempting to persist it again.

**PE-R-AC-08 — Bounded Persistence Queue**

- Completed probe results must enter a bounded in-memory persistence queue.
- A single writer must coordinate database write operations.
- Only one persistence Unit of Work may execute at a time.
- The Event Engine must remain responsible for incident and event processing rules.
- The persistence queue must not be implemented as an unbounded in-memory collection.

**PE-R-AC-09 — Persistence Backpressure**

- The application must prevent new probe executions when the persistence queue cannot accept additional results.
- Queue saturation must apply backpressure to the Scheduler.
- Backpressure must prevent uncontrolled memory growth and loss of results under normal application operation.

**PE-R-AC-10 — Pending Result Protection**

- A probe configuration must not start another execution while its previous result remains pending persistence.
- Pending results must retain their original execution identity, sequence, and measurements.
- A persistence failure must not cause the same network probe to be executed again.

**PE-R-AC-11 — Critical Persistence Failure**

- Exhausting all persistence retries must produce a critical persistence error.
- An execution whose result has not been successfully persisted must not be marked as processed.
- Its event processing sequence must not advance.
- The application must retain the pending result in memory while recovery remains possible within the approved lifecycle limits.
- The application must not report successful persistence when the result has not been committed.

**PE-R-AC-12 — Effective Configuration Snapshot**

- Every persisted probe result must include an `effective_config_json` snapshot.
- The snapshot must represent the effective configuration used by the corresponding probe execution.
- The snapshot must include applicable default values.
- The snapshot must not contain passwords, tokens, credentials, or other secrets.
- Later configuration changes must not modify previously persisted execution snapshots.

### 8.3 Retention and Data Integrity

**RD-AC-01 — Probe Result Retention**

- Detailed probe results must be retained for 30 days.
- Results older than the configured retention period must be eligible for deletion.
- Retention cleanup must not delete results that are still within the retention period.

**RD-AC-02 — Incident Retention**

- Resolved and administratively closed incidents must be retained for 12 months.
- Incidents older than the configured retention period must be eligible for deletion.
- Open incidents must never be deleted by the retention process.

**RD-AC-03 — Monitoring State Retention**

- `probe_event_states` records must remain persistent throughout the lifetime of their associated probe configuration.
- `probe_execution_sequences` records must remain persistent throughout the lifetime of their associated probe configuration.
- Retention cleanup must never delete or reset monitoring counters, processing sequences, or execution sequences.

**RD-AC-04 — Batch Retention Cleanup**

- Retention cleanup must process eligible records in controlled batches.
- Cleanup operations must avoid unnecessarily long database transactions.
- Cleanup must not prevent normal probe execution and result persistence for an unreasonable period.
- Cleanup failures must be logged without silently reporting successful completion.

**RD-AC-05 — Historical Data Integrity**

- Deleting expired probe results must not modify existing incidents.
- Deleting expired probe results must not modify event counters or processing sequences.
- Incident summaries and their historical state must remain independent of detailed probe result retention.
- Historical records must remain associated with their original probe configuration.

**RD-AC-06 — Referential Integrity**

- Database foreign key constraints must protect relationships between monitoring targets, probe configurations, probe results, incidents, and associated monitoring state.
- A probe configuration must not be physically deleted while dependent historical records remain.
- Router and WAN link deletion must respect the approved foreign key and relationship rules.
- Target soft deletion must preserve associated probe configurations, results, incidents, and monitoring state.

**RD-AC-07 — Restart State Preservation**

- Application restarts must preserve incident states, event counters, processing sequences, and execution sequences.
- Restarting the application must not generate synthetic probe results.
- Restarting the application must not automatically resolve or close existing incidents.
- Enabled probe configurations must become eligible for execution according to the approved Scheduler restart behavior.

**RD-AC-08 — Timestamp Consistency**

- Application-generated timestamps must use UTC.
- Timestamps persisted in SQLite must follow the approved UTC normalization convention.
- Timestamps retrieved from SQLite must be interpreted consistently as UTC.
- Timestamp comparisons and incident duration calculations must use normalized UTC values.

**RD-AC-09 — Measurement Integrity**

- Monitoring availability and incident decisions must be based only on valid recorded probe measurements.
- Missing measurements must not be interpreted as successful connectivity.
- Missing historical results must not be treated as evidence of continuous availability.
- Retention cleanup must not generate synthetic measurements or alter historical monitoring conclusions.

### 8.4 System Health and Lifecycle

**SH-AC-01 — Health Components**

- The application must expose health information for the following five components:
  - `application`
  - `database`
  - `scheduler`
  - `persistence`
  - `dependencies`
- Each component must report its individual operational status.
- Health information must reflect the actual internal state of each component.

**SH-AC-02 — Health Status Values**

- Each health component must report one of the following statuses:
  - `healthy`
  - `degraded`
  - `unhealthy`
  - `unknown`
- `unknown` must indicate that the component's operational state cannot be reliably determined.
- An `unknown` status must never be treated as `healthy`.

**SH-AC-03 — Overall Health Evaluation**

- The overall system status must be derived from the status of its required components.
- All required components reporting `healthy` must produce an overall `healthy` status.
- A required component reporting `degraded` must produce an overall `degraded` status when the service remains functional.
- A required component reporting `unhealthy` must produce an overall `unhealthy` status.
- Insufficient information to determine the overall status must produce `unknown`, unless another required component already establishes an `unhealthy` status.
- Disabled optional components must not negatively affect the overall system status.

**SH-AC-04 — Application Health**

- The application component must report whether the application has completed its required initialization.
- The application component must report whether the application is operating within its expected lifecycle state.
- An application that has not completed initialization must not report `healthy`.
- An application that is shutting down must not report readiness.

**SH-AC-05 — Database Health**

- The database component must verify that the application can establish a database connection.
- The database component must perform a basic database query to verify operational access.
- Database health checks must not perform artificial periodic write operations.
- Database health information must not expose connection credentials or sensitive configuration.

**SH-AC-06 — Scheduler Health**

- The Scheduler component must report whether the Scheduler has completed initialization.
- The Scheduler component must report whether it is operating as expected.
- The application must not report the Scheduler as `healthy` if it has stopped unexpectedly.
- The application must ensure that only one Scheduler instance is active within the application process.
- A Scheduler that is intentionally stopped during application shutdown must not be treated as an unexpected failure.

**SH-AC-07 — Persistence Health**

- The Persistence component must report whether its writer is operational.
- The Persistence component must report whether it can accept completed probe results.
- The Persistence component must expose sufficient internal information to detect queue saturation and persistence failures.
- Queue saturation or temporary backpressure must produce a `degraded` status while the service remains operational.
- An inability to persist results and continue normal operation must produce an `unhealthy` status.

**SH-AC-08 — Dependency Health**

- The Dependencies component must report the operational state of mandatory internal dependencies.
- Optional integrations must not make the overall system unhealthy when they are disabled.
- An unavailable mandatory dependency must affect the overall system status according to its operational impact.
- Dependency checks must not require Internet or WAN connectivity unless explicitly required by the dependency itself.

**SH-AC-09 — Liveness Endpoint**

- The application must expose `GET /api/v1/system/health` as its Liveness endpoint.
- The endpoint must indicate whether the application process is alive.
- Liveness checks must not depend on Internet connectivity, WAN availability, external services, or successful database writes.
- Liveness checks must remain lightweight and must not execute expensive diagnostic operations.
- The endpoint must not report application readiness or guarantee that all internal components are operational.

**SH-AC-10 — Readiness Endpoint**

- The application must expose `GET /api/v1/system/ready` as its Readiness endpoint.
- Readiness must verify that the application has completed initialization.
- Readiness must evaluate the operational state of the required internal components.
- Readiness must verify database accessibility through a basic query.
- Readiness must verify that the Scheduler is initialized and operating as expected.
- Readiness must verify that the Persistence writer is operational and able to accept completed results.
- The endpoint must report the overall readiness status and relevant component statuses.
- The application must not report `healthy` readiness while a required component is unavailable.

**SH-AC-11 — Health Check Isolation**

- Health checks must not initiate network probes or modify monitoring configuration.
- Health checks must not create probe results, incidents, or synthetic measurements.
- Health checks must not perform artificial periodic database writes.
- Health checks must not interfere with Scheduler execution or Persistence operations.

**SH-AC-12 — FastAPI Application Lifecycle**

- Application services must be initialized through the FastAPI lifespan mechanism.
- The Scheduler must be initialized exactly once per application process.
- The Scheduler must never be started or restarted from API endpoints.
- Application readiness must not be reported before required services have completed initialization.
- Application shutdown must begin through the application lifecycle mechanism.

**SH-AC-13 — Graceful Shutdown**

- The application must handle `SIGTERM` and `SIGINT` through its approved shutdown procedure.
- Shutdown must prevent the Scheduler from starting new probe executions.
- Pending probe executions must be cancelled.
- Active probe executions must be given an opportunity to finish within the approved shutdown period.
- The total graceful shutdown period must not exceed 15 seconds.
- Remaining active executions must be cancelled when the shutdown limit is reached.
- External processes and application resources must be cleaned up during shutdown.
- Database connections and internal resources must be released appropriately.

**SH-AC-14 — Persistence During Shutdown**

- The Persistence component must stop accepting new results when shutdown begins.
- Results already accepted by the Persistence queue must be given an opportunity to complete within the approved shutdown period.
- Pending persistence operations must not exceed the global 15-second shutdown limit.
- The application must not report a pending result as successfully persisted unless its transaction has committed.
- The application must not claim guaranteed persistence for results that remain in memory when the process is forcibly terminated or the shutdown limit expires.

**SH-AC-15 — Docker Health Check Integration**

- The Docker container health check must use the Liveness endpoint.
- Temporary Readiness degradation must not independently trigger container restarts.
- Readiness information must remain available for external supervision and operational diagnostics.
- Docker health check behavior must not initiate additional network probes or database writes.

**SH-AC-16 — Health Information Security**

- Health endpoints must not expose passwords, tokens, credentials, secret values, or sensitive filesystem paths.
- Health responses must not expose database connection strings or authentication material.
- Health checks must not return production stack traces or internal exception details.
- Detailed Readiness information must be protected according to the approved internal access and authentication requirements.
- Liveness responses must expose only the minimum information necessary to establish process availability.

### 8.5 Authentication and Session Management

**AUTH-AC-01 — Mandatory Authentication**

- All dashboard pages and application API endpoints must require administrator authentication, except explicitly designated authentication and health endpoints.
- Unauthenticated requests to protected resources must be rejected.
- Authentication requirements must apply consistently to browser and API access.
- The application must not expose administrative functionality through unauthenticated endpoints.

**AUTH-AC-02 — Single Administrator Account**

- V0.1 must support exactly one administrator account.
- Role-based access control must not be introduced in V0.1.
- The application must not provide public administrator registration.
- Administrator account creation must be performed through the local application console.
- The application must not use default administrator credentials.

**AUTH-AC-03 — Password Security**

- Administrator passwords must be hashed using Argon2id.
- Plaintext passwords must never be stored in the database.
- Password hashes must never be exposed through API responses, logs, or dashboard interfaces.
- Password verification must use the approved password hashing implementation.
- Passwords must never be included in application diagnostic output.

**AUTH-AC-04 — Initial Administrator Setup**

- Initial administrator creation must be performed through an interactive local console procedure.
- The setup procedure must require an administrator password to be explicitly provided.
- Initial setup must not rely on predefined usernames or passwords.
- The application must not report successful administrator initialization until the account has been securely persisted.

**AUTH-AC-05 — Administrator Login**

- The dashboard must provide an administrator authentication mechanism.
- Successful authentication must establish a new authenticated session.
- Failed authentication must not reveal whether the username or password was incorrect.
- Authentication errors must use generic responses that do not disclose sensitive account information.

**AUTH-AC-06 — Session Generation and Storage**

- Each authenticated session must use a cryptographically secure random session identifier.
- Session information must be persisted in SQLite.
- Session identifiers should be stored as hashes rather than plaintext values.
- The application must validate session identifiers against persisted session records.
- Session identifiers must not be predictable or reused.

**AUTH-AC-07 — Session Cookie Security**

- Authenticated sessions must be maintained using secure browser cookies.
- Session cookies must use the `HttpOnly` attribute.
- Session cookies must use `SameSite=Lax`.
- The `Secure` attribute must be enabled when the application is accessed through HTTPS.
- Session identifiers must never be exposed through URLs or client-visible application logs.

**AUTH-AC-08 — Session Lifecycle**

- Successful login must generate a new session identifier.
- Session identifiers must be rotated during authentication to prevent session fixation.
- Sessions must support configurable inactivity expiration.
- Sessions must support configurable absolute expiration.
- Expired or revoked sessions must no longer authorize access.
- Administrator logout must invalidate the corresponding persisted session.

**AUTH-AC-09 — Cross-Site Request Forgery Protection**

- State-changing authenticated requests must be protected against Cross-Site Request Forgery.
- CSRF protection must apply to browser-based administrative operations.
- The application must reject state-changing requests that fail the approved CSRF validation mechanism.

**AUTH-AC-10 — Password Change**

- The administrator must be able to change the account password through the dashboard.
- Password changes must require the current password.
- The new password must require confirmation.
- The new password must be stored using Argon2id.
- A successful password change must invalidate all existing authenticated sessions.
- The session used to perform the password change must also be invalidated.

**AUTH-AC-11 — Password Recovery**

- Administrator password recovery must be available only through a local application console command.
- The application must not provide public password recovery or unauthenticated password reset through the dashboard.
- Password recovery must establish a new password securely.
- A successful password reset must invalidate all existing authenticated sessions.
- Password recovery operations must not expose passwords or password hashes in logs.

**AUTH-AC-12 — Login Rate Limiting**

- Login attempts must be subject to rate limiting.
- Repeated failed login attempts must trigger progressively longer delays or temporary account lockout.
- The application must enforce the approved temporary protection mechanism.
- Rate limiting must not disclose sensitive authentication information.
- Authentication protection events must be recorded in application logs without storing passwords.

**AUTH-AC-13 — Session Revocation**

- Persisted sessions must support explicit invalidation.
- Revoked sessions must be rejected on subsequent authenticated requests.
- Password changes and password resets must invalidate all existing sessions.
- Session expiration and revocation must be enforced independently of browser cookie expiration.

**AUTH-AC-14 — Authentication Logging**

- Authentication events must be recorded according to the approved logging policy.
- Logs may record successful logins, failed attempts, logout, password changes, password recovery, and temporary account protection events.
- Logs must never contain plaintext passwords, password hashes, session identifiers, authentication tokens, or other authentication secrets.
- Authentication logs must not expose sensitive account information.

### 8.6 Secret Management and Secure Logging

**SEC-AC-01 — Secret Storage**

- Application secrets must be stored as individual files under the designated `secrets/` directory.
- The `secrets/` directory must be excluded from version control.
- Secret files must not be included in application configuration exports or database backups unless explicitly handled through an approved secure procedure.
- Secrets must not be stored as plaintext values in SQLite.

**SEC-AC-02 — Secret References**

- Database records may contain logical references to secret files.
- Logical references must not contain the actual secret values.
- Application components requiring secrets must retrieve them through the approved secret management mechanism.
- Missing or inaccessible required secrets must produce a controlled application error.

**SEC-AC-03 — Secret File Permissions**

- Secret directory and file permissions must follow the approved deployment security configuration.
- The designated application user must have only the access required to read its assigned secrets.
- Secret files must be mounted read-only inside the application container.
- The application must not modify or overwrite mounted secret files.

**SEC-AC-04 — Secret Exposure Prevention**

- Passwords, tokens, credentials, session secrets, and authentication material must never be written to application logs.
- Secret values must never appear in API responses, dashboard pages, error messages, or diagnostic output.
- Application exceptions must not expose secret contents.
- Configuration snapshots must exclude all secret values.

**SEC-AC-05 — Secure URL Handling**

- URLs containing embedded credentials must be rejected during target validation.
- Application logs must sanitize URLs before recording them.
- Sanitization must prevent credentials, tokens, and other sensitive URL components from appearing in logs.

**SEC-AC-06 — Structured Logging**

- Application logs must use structured JSON output.
- Logs must be written to standard output and standard error.
- Log entries must provide sufficient context for operational troubleshooting without exposing sensitive information.
- Production logs must not expose internal stack traces to application users.

**SEC-AC-07 — Security Event Logging**

- Relevant authentication, authorization, configuration, and application security events must be recorded.
- Security event records must not contain passwords, password hashes, secrets, authentication headers, session identifiers, or tokens.
- Logging failures must not cause sensitive information to be exposed through alternative error reporting mechanisms.

**SEC-AC-08 — Secret Handling During Integration**

- External integration credentials must be retrieved using logical secret references.
- Integration components must not store credentials in ordinary functional configuration records.
- Integration requests must not expose credentials through URLs or application logs.
- Secrets must remain isolated from probe results, incident records, and effective configuration snapshots.

### 8.7 Docker and Deployment Security

**DEP-AC-01 — Container User**

- The application container must run as a non-root user.
- The application must use the approved UID and GID `10001`.
- Application processes must not require root privileges during normal operation.

**DEP-AC-02 — Container Capabilities**

- The container must drop all Linux capabilities by default using `cap_drop: ALL`.
- Additional capabilities must not be introduced without an approved architectural decision.
- The initial deployment must not require `NET_RAW`.
- The application must not run in privileged container mode.

**DEP-AC-03 — Filesystem Protection**

- The container root filesystem must be read-only.
- Temporary writable storage must use the approved `/tmp` tmpfs mount.
- Persistent application data must use an explicitly configured Docker volume.
- Persistent data directory ownership must permit access to UID/GID `10001`.
- Secret mounts must remain read-only.

**DEP-AC-04 — Container Isolation**

- The application must not require host networking.
- The application must not mount the Docker socket.
- The application must not require privileged host access.
- Container permissions must remain limited to the resources required for application operation.

**DEP-AC-05 — Network Exposure**

- The application must bind to the configured deployment address and port.
- Docker port publication must use the approved `LINKWATCH_BIND_ADDRESS` configuration.
- The application must not require direct public Internet exposure.
- Deployment access must follow the approved LAN, firewall, VLAN, and ACL security requirements.
- Administrative access must remain protected by authentication.

**DEP-AC-06 — Multi-Architecture Support**

- The application image must support ARM64 and AMD64 architectures.
- The build process must produce the corresponding architecture-specific images.
- The published image must provide a multi-platform manifest.
- Architecture compatibility must be verified independently for each supported platform.

**DEP-AC-07 — Container Health Check**

- The Docker health check must use the application Liveness endpoint.
- Health check execution must remain lightweight.
- Temporary Readiness degradation must not independently trigger container restarts.

**DEP-AC-08 — Reproducible Deployment**

- The application must be deployable through Docker Compose.
- Deployment configuration must distinguish environment-level settings from functional application settings.
- Persistent data and secret mounts must be explicitly configured.
- Deployment instructions must document required environment variables, volumes, permissions, and network exposure.
- The deployment must not depend on an external cloud service.

**DEP-AC-09 — Container Process Management**

- The application process must receive and handle container termination signals.
- Container shutdown must follow the approved graceful shutdown procedure.
- External processes created by probe execution must be terminated when their execution is cancelled or expires.
- Container shutdown must respect the approved global 15-second graceful shutdown limit.

**DEP-AC-10 — Deployment Verification**

- ARM64 and AMD64 deployment verification must be performed independently.
- Verification must include container startup, non-root execution, filesystem restrictions, health checks, persistent storage, and graceful shutdown.
- A successful build alone must not be considered proof of deployment compatibility.

### 8.8 MikroTik Integration

**MIK-AC-01 — Supported Router Platform**

- The initial router integration must support MikroTik RouterOS version 7.
- The integration must use the approved RouterOS API access mechanism.
- Router integration must remain optional for the operation of independent WAN monitoring.

**MIK-AC-02 — Read-Only Operation**

- The MikroTik integration must operate in read-only mode.
- The application must not modify router configuration.
- The application must not execute commands that change routing, firewall, interface, or system configuration.
- Router integration must not perform automatic remediation.

**MIK-AC-03 — Router Configuration**

- Administrators must manually configure router connection information.
- Router records must support the approved connection parameters.
- Router credentials must be provided through logical secret references.
- Credentials must not be stored as plaintext in SQLite.

**MIK-AC-04 — WAN Link Association**

- Administrators must be able to associate configured WAN links with supported router interfaces.
- WAN link records must preserve their relationship with the corresponding router.
- Monitored targets may optionally reference a WAN link.
- Monitoring targets must remain operational without a WAN link association.

**MIK-AC-05 — Integration Failure Isolation**

- Router integration failures must not stop independent ICMP, TCP, DNS, or HTTP/HTTPS monitoring.
- Unavailable optional router integrations must not make the overall system unhealthy when disabled.
- Integration failures must be reported without inventing router or ISP failure causes.
- Integration errors must be logged without exposing credentials or sensitive connection information.

**MIK-AC-06 — Integration Security**

- Router API access must use the configured router address and API port.
- Credentials must be retrieved through the approved secret management mechanism.
- Router communication must not expose credentials in URLs, logs, or application responses.
- Router integration must follow the approved network access and deployment security requirements.

**MIK-AC-07 — Integration Scope**

- The initial integration must provide only the approved read-only information required for WAN diagnostics.
- General network discovery must not be introduced.
- Router configuration backup, configuration changes, automatic remediation, and unrelated management functions are outside the V1.0 scope.

### 8.9 Dashboard and Reporting

**UI-AC-01 — Dashboard Access**

- The web dashboard must require administrator authentication.
- Dashboard access must use the approved session management mechanism.
- Unauthenticated users must not access protected monitoring information.

**UI-AC-02 — Monitoring Overview**

- The dashboard must present the configured monitoring targets and their associated probe configurations.
- The dashboard must present current monitoring and incident states based on persisted application data.
- The dashboard must distinguish between confirmed measurements and unavailable or missing information.
- The dashboard must not infer connectivity status when valid measurements are unavailable.

**UI-AC-03 — Probe Results**

- The dashboard must provide access to persisted probe execution results.
- Probe result information must include the applicable execution timestamp and status.
- Available measurements and probe-specific details must be displayed according to their result type.
- Historical result views must respect the configured retention period.

**UI-AC-04 — Incident Visibility**

- The dashboard must display open, resolved, and administratively closed incidents.
- Incident information must identify the associated monitoring target and probe configuration.
- Incident timestamps and duration information must reflect persisted incident records.
- Administrative closure must be distinguishable from confirmed connectivity recovery.

**UI-AC-05 — Monitoring Configuration**

- Administrators must be able to create, inspect, modify, enable, disable, and soft-delete monitoring targets according to the approved configuration rules.
- Administrators must be able to configure the supported probe types and their parameters.
- Configuration interfaces must validate input before persistence.
- The dashboard must not expose arbitrary command execution or unrestricted filesystem access.

**UI-AC-06 — System Health Visibility**

- The dashboard must provide access to relevant application health information.
- Component statuses must distinguish `healthy`, `degraded`, `unhealthy`, and `unknown`.
- Health information must not expose sensitive internal configuration or secrets.

**UI-AC-07 — CSV Reporting**

- The application must support exporting applicable monitoring and incident information in CSV format.
- CSV reports must use persisted application data.
- CSV exports must respect the available historical data and retention policies.
- Exported values must preserve the distinction between missing measurements and valid recorded measurements.

**UI-AC-08 — HTML Reporting**

- The application must support generating HTML reports from persisted monitoring and incident information.
- HTML reports must identify their reporting period.
- Report contents must distinguish confirmed measurements, incident states, and unavailable information.
- HTML report generation must not modify monitoring results or incident state.

**UI-AC-09 — Report Consistency**

- Reports must use persisted data as their source of truth.
- Report generation must not create synthetic probe results or incidents.
- Report generation must not alter event counters, execution sequences, or monitoring state.
- Reports must respect the configured data retention policies.

**UI-AC-10 — Report Security**

- Report generation and access must follow the approved administrator authentication requirements.
- Reports must not expose passwords, tokens, credentials, secret values, or authentication material.
- Report output must safely encode untrusted monitoring data to prevent unintended HTML or script execution.

### 8.10 Verification and Release Acceptance

**REL-AC-01 — Automated Test Coverage**

- The project must provide automated unit tests for critical application logic.
- The project must provide integration tests for database persistence, Event Engine processing, and Scheduler behavior.
- Critical security requirements must have corresponding verification tests.
- Test execution results must be documented.

**REL-AC-02 — Probe Verification**

- ICMP, TCP, DNS, and HTTP/HTTPS probes must be verified independently.
- Verification must include successful execution, connectivity failure, timeout, invalid configuration, and execution cancellation where applicable.
- Probe-specific measurements must be validated against the normalized result contract.

**REL-AC-03 — Event Engine Verification**

- Incident creation, update, recovery, and administrative closure must be verified.
- Consecutive failure and recovery thresholds must be tested.
- Duplicate and out-of-order event handling must be tested.
- Neutral `error` and `skipped` results must be verified.
- Event processing state must remain consistent across application restarts.

**REL-AC-04 — Persistence Verification**

- Atomic transaction behavior and rollback must be tested.
- Duplicate execution handling and execution sequence integrity must be tested.
- Persistence retries and queue backpressure must be verified.
- Retention cleanup must be verified without altering incident or monitoring state.
- SQLite foreign key constraints must be verified.

**REL-AC-05 — Scheduler Verification**

- Maximum concurrency must not exceed 20 simultaneous probe executions.
- A probe configuration must never execute concurrently with another execution of itself.
- Fixed-delay scheduling and pending execution behavior must be verified.
- Configuration changes and disablement must follow the approved Scheduler behavior.
- Graceful shutdown must be verified within the approved 15-second limit.

**REL-AC-06 — Authentication and Security Verification**

- Mandatory authentication must be verified for protected dashboard and API resources.
- Password hashing, login protection, session expiration, revocation, and CSRF protection must be tested.
- Password changes and resets must invalidate all existing sessions.
- Logs and API responses must be checked for sensitive information exposure.
- Secret file permissions and read-only mounts must be verified.

**REL-AC-07 — Health Verification**

- Liveness and Readiness endpoints must be verified independently.
- Each of the five health components must be tested under its applicable operational states.
- Degraded and unhealthy conditions must produce the expected overall health status.
- Health checks must not create probe results, incidents, or artificial database writes.

**REL-AC-08 — Deployment Verification**

- Docker Compose deployment must be verified on ARM64.
- Docker Compose deployment must be verified independently on AMD64.
- Non-root execution, capability restrictions, read-only filesystem, persistent storage, secret mounts, and health checks must be tested.
- Successful deployment on one architecture must not be considered proof of compatibility with the other.

**REL-AC-09 — Functional Scope Verification**

- V1.0 functionality must remain within the approved project scope.
- Initial configuration must remain manual.
- The application must not introduce general network discovery, multi-tenant centralized operation, mobile applications, predictive AI, or automatic router configuration changes.
- Optional MikroTik integration must not be required for independent WAN monitoring.

**REL-AC-10 — Release Readiness**

- All mandatory acceptance criteria must be implemented and verified before release.
- Failed or blocked mandatory criteria must prevent release acceptance.
- Verification evidence must identify the criterion, test conditions, expected result, actual result, and outcome.
- Untested functionality must not be reported as passed.
- Release documentation must accurately describe implemented functionality and known limitations.
- The release must not claim support for an architecture or deployment environment that has not been verified.


