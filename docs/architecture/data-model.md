# Chrysalis LinkWatch — Data Model

## 1. Purpose

This document defines the logical and relational data model for Chrysalis LinkWatch V1.0.

It describes the database entities, attributes, relationships, constraints, indexes, and data retention rules.

The model is based on the approved architecture and Architecture Decision Records (ADRs).

The database implementation must preserve the integrity rules defined in this document.

## 2. Database Conventions

### 2.1 Database Engine

- SQLite.
- SQLAlchemy 2.x asynchronous ORM.
- aiosqlite driver.
- Alembic for schema migrations.

### 2.2 Identifiers

- Persistent business entities use integer primary keys.
- Probe executions use UUID identifiers.
- UUID values are stored as canonical text.
- Execution sequence numbers are maintained independently for each probe configuration.

### 2.3 Timestamps

- All application timestamps use UTC.
- SQLite does not enforce timezone-aware timestamp semantics.
- Application code is responsible for storing and interpreting timestamps consistently as UTC.
- Timestamps must not be interpreted using the host's local timezone.

### 2.4 JSON Fields

JSON fields are stored as serialized JSON text in SQLite.

The application is responsible for validating and serializing their contents.

### 2.5 Foreign Keys

- Foreign key enforcement must be enabled for every SQLite connection.
- Referential integrity must be preserved during normal operations and retention cleanup.
- Historical records must not be removed through cascading deletion.

## 3. Main Entities

The database contains the following nine tables:

| Table | Responsibility |
|---|---|
| `monitored_targets` | Defines monitored network destinations. |
| `probe_configs` | Defines tests and execution parameters for each target. |
| `probe_results` | Stores individual probe execution results. |
| `incidents` | Stores detected connectivity incidents and their lifecycle. |
| `routers` | Stores MikroTik router integration records. |
| `wan_links` | Defines WAN interfaces associated with routers. |
| `settings` | Stores application functional settings. |
| `probe_event_states` | Maintains Event Engine state for each probe configuration. |
| `probe_execution_sequences` | Maintains execution sequence allocation for each probe configuration. |

## 4. Entity Relationships

The principal relationships are:

- One monitored target can have multiple probe configurations.
- One probe configuration can have multiple probe results.
- One probe configuration can have multiple incidents over time.
- One router can have multiple WAN links.
- One WAN link can be associated with multiple monitored targets.
- One probe configuration has one Event Engine state record.
- One probe configuration has one execution sequence record.

### 4.1 Relationship Integrity

- Probe configurations reference their monitored target.
- Probe results and incidents reference their probe configuration.
- WAN links reference their router.
- Monitored targets may reference a WAN link.
- Event state and execution sequence records reference their probe configuration.

The database must prevent deletion of records that are still required by historical or operational records, according to the foreign key rules defined in the following sections.

## 5. Entity Definitions

The following sections define the attributes and constraints of each table.


### 5.1 monitored_targets

Stores the network destinations monitored by LinkWatch.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Primary key. |
| `name` | TEXT | No | Administrative name of the monitored target. |
| `description` | TEXT | Yes | Optional target description. |
| `hostname` | TEXT | No | Hostname or IP address of the target. |
| `target_type` | TEXT | No | Target classification. |
| `wan_link_id` | INTEGER | Yes | Optional reference to `wan_links.id`. |
| `enabled` | BOOLEAN | No | Indicates whether the target is enabled. |
| `deleted_at` | DATETIME | Yes | Soft deletion timestamp in UTC. |
| `created_at` | DATETIME | No | Record creation timestamp in UTC. |
| `updated_at` | DATETIME | No | Last modification timestamp in UTC. |

Constraints and behavior:

- `id` is the primary key.
- `wan_link_id` references `wan_links.id`.
- Deleting a WAN link sets the associated target reference to NULL.
- Targets use soft deletion.
- Soft deletion sets `deleted_at`, disables the target, and disables its probe configurations.
- Historical probe results and incidents must be preserved.
- Physical deletion must be restricted while dependent probe configurations exist.

### 5.2 probe_configs

Defines the probe types and execution parameters associated with monitored targets.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Primary key. |
| `target_id` | INTEGER | No | Reference to `monitored_targets.id`. |
| `probe_type` | TEXT | No | Probe type identifier. |
| `interval_seconds` | INTEGER | No | Interval between scheduled executions. |
| `timeout_ms` | INTEGER | No | Maximum execution time in milliseconds. |
| `failure_threshold` | INTEGER | No | Consecutive failures required to open an incident. |
| `recovery_threshold` | INTEGER | No | Consecutive successes required to confirm recovery. |
| `probe_options_json` | TEXT | No | Serialized probe-specific configuration. |
| `enabled` | BOOLEAN | No | Indicates whether the probe configuration is enabled. |
| `created_at` | DATETIME | No | Record creation timestamp in UTC. |
| `updated_at` | DATETIME | No | Last modification timestamp in UTC. |

Constraints and behavior:

- `id` is the primary key.
- `target_id` references `monitored_targets.id`.
- Physical deletion is restricted while dependent results, incidents, or operational state records exist.
- Disabling a configuration does not delete its historical records or reset its Event Engine state.
- Changing the probe type or technical target requires a new probe configuration.
- Operational parameter changes apply to subsequent executions.

### 5.3 probe_results

Stores the detailed result of each probe execution.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Primary key. |
| `execution_id` | TEXT | No | Unique canonical UUID identifying the execution. |
| `probe_config_id` | INTEGER | No | Reference to `probe_configs.id`. |
| `checked_at` | DATETIME | No | Execution timestamp in UTC. |
| `status` | TEXT | No | Execution result status. |
| `duration_ms` | INTEGER | No | Total execution duration in milliseconds. |
| `latency_ms` | REAL | Yes | Measured latency when available. |
| `packet_loss_percent` | REAL | Yes | Packet loss percentage when applicable. |
| `response_code` | INTEGER | Yes | Protocol response code when applicable. |
| `resolved_address` | TEXT | Yes | Resolved IP address when applicable. |
| `error` | TEXT | Yes | Sanitized error description when applicable. |
| `details_json` | TEXT | No | Serialized probe-specific result details. |
| `effective_config_json` | TEXT | No | Immutable execution configuration snapshot without secrets. |
| `created_at` | DATETIME | No | Record creation timestamp in UTC. |

Constraints and behavior:

- `id` is the primary key.
- `execution_id` must be unique.
- `probe_config_id` references `probe_configs.id`.
- Allowed statuses:
  - `success`
  - `failure`
  - `timeout`
  - `error`
  - `skipped`
- `effective_config_json` records the effective parameters used by the execution, including applicable defaults.
- The execution snapshot must not contain secrets.
- Probe results are retained for 30 days.
- Retention cleanup must not modify incident records or Event Engine state.

### 5.4 incidents

Stores detected incidents and their lifecycle for each probe configuration.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Primary key. |
| `probe_config_id` | INTEGER | No | Reference to `probe_configs.id`. |
| `started_at` | DATETIME | No | Timestamp of the first failure in the incident sequence. |
| `last_failure_at` | DATETIME | No | Timestamp of the most recent qualifying failure. |
| `resolved_at` | DATETIME | Yes | Timestamp when recovery is confirmed. |
| `last_success_at` | DATETIME | Yes | Timestamp of the most recent successful probe. |
| `status` | TEXT | No | Incident lifecycle status. |
| `cause` | TEXT | No | Factual description of the observed failure condition. |
| `failed_probe_count` | INTEGER | No | Number of qualifying failures recorded for the incident. |
| `recovery_probe_count` | INTEGER | No | Consecutive successful probes recorded during recovery. |
| `duration_seconds` | REAL | Yes | Confirmed incident duration when resolved. |
| `closed_at` | DATETIME | Yes | Timestamp of administrative closure. |
| `closure_reason` | TEXT | Yes | Reason for administrative closure. |
| `created_at` | DATETIME | No | Record creation timestamp in UTC. |
| `updated_at` | DATETIME | No | Last modification timestamp in UTC. |

Constraints and behavior:

- `id` is the primary key.
- `probe_config_id` references `probe_configs.id`.
- Incidents are maintained independently for each probe configuration.
- Allowed statuses:
  - `open`
  - `resolved`
  - `closed`
- Only one open incident may exist per probe configuration.
- Resolved incidents represent confirmed recovery.
- Closed incidents represent administrative closure, not confirmed recovery.
- Resolved incidents have `resolved_at` set and `closed_at` NULL.
- Closed incidents have `closed_at` set, `resolved_at` NULL, and a non-null `closure_reason`.
- Open incidents have both `resolved_at` and `closed_at` NULL.
- `duration_seconds` is populated only for resolved incidents.
- Administrative closure caused by target soft deletion uses `closure_reason = 'target_deleted'`.
- Resolved and closed incidents are retained for 12 months.
- Open incidents do not expire through retention cleanup.

### 5.5 routers

Stores router integration records.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Primary key. |
| `name` | TEXT | No | Administrative router name. |
| `vendor` | TEXT | No | Router vendor identifier. |
| `host` | TEXT | No | Router hostname or IP address. |
| `api_port` | INTEGER | No | Router API port. |
| `credential_ref` | TEXT | Yes | Logical reference to a secret file. |
| `enabled` | BOOLEAN | No | Indicates whether the integration is enabled. |
| `created_at` | DATETIME | No | Record creation timestamp in UTC. |
| `updated_at` | DATETIME | No | Last modification timestamp in UTC. |

Constraints and behavior:

- `id` is the primary key.
- `credential_ref` identifies a secret managed outside the database.
- Router credentials must never be stored directly in SQLite.
- Physical deletion is restricted while dependent WAN links exist.
- Router integration is read-only in V1.0.
- Disabling the integration does not delete router or WAN link records.

### 5.6 wan_links

Defines WAN interfaces associated with router records.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Primary key. |
| `router_id` | INTEGER | No | Reference to `routers.id`. |
| `name` | TEXT | No | Administrative WAN link name. |
| `interface_name` | TEXT | No | Router interface identifier. |
| `routing_table` | TEXT | Yes | Optional routing table identifier. |
| `enabled` | BOOLEAN | No | Indicates whether the WAN link is enabled. |
| `created_at` | DATETIME | No | Record creation timestamp in UTC. |
| `updated_at` | DATETIME | No | Last modification timestamp in UTC. |

Constraints and behavior:

- `id` is the primary key.
- `router_id` references `routers.id`.
- Physical deletion is restricted while dependent monitored targets exist.
- Deleting a WAN link sets the associated `monitored_targets.wan_link_id` reference to NULL.
- WAN link records do not represent probe results or incidents.

### 5.7 settings

Stores application functional settings.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `id` | INTEGER | No | Primary key. |
| `key` | TEXT | No | Unique setting identifier. |
| `value` | TEXT | No | Serialized JSON setting value. |
| `created_at` | DATETIME | No | Record creation timestamp in UTC. |
| `updated_at` | DATETIME | No | Last modification timestamp in UTC. |

Constraints and behavior:

- `id` is the primary key.
- `key` must be unique.
- `value` contains serialized JSON.
- Functional application settings are stored in this table.
- Deployment configuration is managed separately through environment configuration.
- Secret values must not be stored in this table.

### 5.8 probe_event_states

Maintains persistent Event Engine processing state for each probe configuration.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `probe_config_id` | INTEGER | No | Primary key and reference to `probe_configs.id`. |
| `failure_count` | INTEGER | No | Current consecutive failure counter. |
| `recovery_count` | INTEGER | No | Current consecutive recovery counter. |
| `last_processed_sequence` | INTEGER | No | Highest accepted execution sequence processed. |
| `last_processed_execution_id` | TEXT | Yes | UUID of the last processed execution. |
| `last_processed_checked_at` | DATETIME | Yes | Timestamp of the last processed execution in UTC. |
| `last_success_at` | DATETIME | Yes | Timestamp of the last successful execution in UTC. |

Constraints and behavior:

- `probe_config_id` is the primary key.
- `probe_config_id` references `probe_configs.id`.
- Each probe configuration has exactly one Event Engine state record during its operational lifecycle.
- The record is created when the probe configuration is initialized.
- Failure and recovery counters are maintained independently for each configuration.
- Accepted `error` and `skipped` events advance the processed sequence without changing failure or recovery counters.
- Duplicate and out-of-order events must not modify the state.
- Event state survives application restarts.
- Disabling or reactivating a probe configuration does not reset its state.
- Retention cleanup must never delete this record.
- Physical deletion is restricted while the probe configuration exists.

### 5.9 probe_execution_sequences

Maintains persistent execution sequence allocation for each probe configuration.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `probe_config_id` | INTEGER | No | Primary key and reference to `probe_configs.id`. |
| `last_issued_sequence` | INTEGER | No | Highest execution sequence reserved by the Scheduler. |

Constraints and behavior:

- `probe_config_id` is the primary key.
- `probe_config_id` references `probe_configs.id`.
- Each probe configuration has exactly one execution sequence record during its operational lifecycle.
- The Scheduler is the exclusive owner of sequence allocation.
- Sequence reservation must be atomic.
- Initial `last_issued_sequence` value is `-1`, indicating that no sequence has been reserved.
- The first reservation increments the value to `0`.
- Each subsequent reservation increments the sequence by one.
- Sequence values must never be reused.
- Sequence gaps are acceptable.
- Sequence state survives application restarts.
- Disabling or reactivating a probe configuration does not reset its sequence.
- Retention cleanup must never delete this record.
- Physical deletion is restricted while the probe configuration exists.
## 6. Foreign Key Rules

The following foreign key deletion behaviors must be enforced:

| Parent table | Child table | Foreign key | On delete |
|---|---|---|---|
| `monitored_targets` | `probe_configs` | `target_id` | RESTRICT |
| `probe_configs` | `probe_results` | `probe_config_id` | RESTRICT |
| `probe_configs` | `incidents` | `probe_config_id` | RESTRICT |
| `probe_configs` | `probe_event_states` | `probe_config_id` | RESTRICT |
| `probe_configs` | `probe_execution_sequences` | `probe_config_id` | RESTRICT |
| `routers` | `wan_links` | `router_id` | RESTRICT |
| `wan_links` | `monitored_targets` | `wan_link_id` | SET NULL |

These rules preserve historical and operational data.

Physical deletion of a monitored target, probe configuration, or router must not silently delete dependent records.

## 7. Database Indexes

The following indexes are required to support normal application queries and integrity rules.

| Table | Index | Columns or condition |
|---|---|---|
| `monitored_targets` | `ix_targets_enabled_deleted` | `(enabled, deleted_at)` |
| `monitored_targets` | `ix_targets_wan_link` | `(wan_link_id)` |
| `probe_configs` | `ix_probe_configs_target_enabled` | `(target_id, enabled)` |
| `probe_results` | `ix_probe_results_config_checked` | `(probe_config_id, checked_at)` |
| `probe_results` | `ix_probe_results_checked` | `(checked_at)` |
| `incidents` | `ix_incidents_config_started` | `(probe_config_id, started_at)` |
| `incidents` | `ix_incidents_status_started` | `(status, started_at)` |
| `wan_links` | `ix_wan_links_router_enabled` | `(router_id, enabled)` |

### 7.1 Unique Indexes

The following uniqueness rules must be enforced:

- `probe_results.execution_id` must be unique.
- `settings.key` must be unique.
- Only one incident with `status = 'open'` may exist for each `probe_config_id`.

The last rule must be implemented using a partial unique index:

`UNIQUE INDEX` on `incidents(probe_config_id) WHERE status = 'open'`.

## 8. Incident Integrity Rules

Incident status and timestamps must remain consistent.

| Status | `resolved_at` | `closed_at` | `closure_reason` |
|---|---|---|---|
| `open` | NULL | NULL | NULL |
| `resolved` | NOT NULL | NULL | NULL |
| `closed` | NULL | NOT NULL | NOT NULL |

Additional rules:

- `duration_seconds` is populated only for resolved incidents.
- Open incidents have no confirmed duration.
- Administrative closure must not be interpreted as confirmed recovery.
- Target soft deletion closes its open incidents administratively.
- The closure reason for this operation is `target_deleted`.
- Soft deletion must preserve historical probe results and incident records.

These constraints must be enforced through database constraints where practical and validated by application logic.

## 9. Probe Execution Integrity

### 9.1 Execution Identity

- Every probe execution has a unique UUID.
- The UUID is stored in canonical text representation.
- An execution identity must remain unchanged during persistence retries.
- A persistence retry must never trigger a new network probe.

### 9.2 Execution Ordering

- Execution sequences are maintained independently for each probe configuration.
- The Scheduler exclusively reserves execution sequences.
- Sequence reservation must be atomic.
- The Event Engine uses sequence numbers to identify duplicate and out-of-order events.
- An accepted event advances `last_processed_sequence`.
- Duplicate and out-of-order events must not modify persisted results, counters, or incidents.
- An event with the same execution UUID but different content is an integrity error.

### 9.3 Transactional Consistency

The following operations must be committed atomically for an accepted execution event:

- Insert the probe result.
- Update the Event Engine state.
- Create, update, or resolve the corresponding incident when applicable.

If any operation fails, the transaction must be rolled back.

Sequence reservation occurs separately before probe execution and is not rolled back when result persistence fails.

## 10. Data Retention

The following retention policies apply:

| Data | Retention |
|---|---|
| `probe_results` | 30 days |
| Resolved incidents | 12 months |
| Closed incidents | 12 months |
| Open incidents | Indefinite |
| `probe_event_states` | Lifetime of probe configuration |
| `probe_execution_sequences` | Lifetime of probe configuration |

Retention rules:

- Cleanup must execute in batches.
- Expired probe results may be deleted independently of incidents.
- Deleting probe results must not alter incident records.
- Deleting probe results must not reset Event Engine counters or sequence state.
- Open incidents must never be deleted by normal retention cleanup.
- Event state and execution sequence records must remain available while their probe configuration exists.
- Historical records must not be deleted through cascading foreign key actions.

## 11. Data Model Implementation Notes

This document defines the logical database model.

The actual SQLAlchemy models and Alembic migrations must implement the approved columns, relationships, constraints, indexes, and retention rules.

The database implementation must be tested for:

- Foreign key enforcement.
- Unique constraints and partial indexes.
- Incident state consistency.
- Execution identity and ordering.
- Transaction rollback behavior.
- Retention integrity.
- Persistence across application restarts.
