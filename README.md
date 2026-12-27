
# Chrysalis LinkWatch

**Lightweight, modular and open-source WAN connectivity monitoring and diagnostics tool.**

Chrysalis LinkWatch is an open-source project developed by **Chrysalis Network Solutions**.

Its goal is to provide network engineers, infrastructure administrators, and small and medium-sized businesses with a practical tool for monitoring and diagnosing WAN connectivity.

The project follows a lightweight, modular, local-first approach, prioritizing objective measurements, clear evidence, and operational simplicity.

## Project Goals

Chrysalis LinkWatch aims to provide:

- Continuous WAN connectivity monitoring.
- Network service availability checks.
- Objective incident detection and recovery tracking.
- Historical measurement records.
- A web-based monitoring dashboard.
- Exportable operational reports.
- Read-only integration with MikroTik RouterOS 7.

## Planned Features — V1.0

The initial release is planned to include:

- ICMP connectivity monitoring.
- TCP connection tests.
- DNS queries.
- HTTP and HTTPS checks.
- Configurable monitoring scheduler.
- Persistent measurement history.
- Incident detection and recovery tracking.
- Web dashboard.
- CSV and HTML reports.
- Initial read-only integration with MikroTik RouterOS 7.
- Docker Compose deployment.

Features will be implemented and validated incrementally.

## Architecture

Chrysalis LinkWatch is designed as a modular monolithic application.

Its planned logical components include:

1. Web Interface
2. Application Layer
3. Probe Engine
4. Scheduler
5. Event Engine
6. Integration Layer
7. Report Engine
8. Persistence Layer

The architecture prioritizes separation of responsibilities, maintainability, security, and low resource consumption.

## Technology Stack

The planned technology stack includes:

| Component | Technology |
|---|---|
| Language | Python 3.12+ |
| API | FastAPI |
| Data validation | Pydantic |
| ORM | SQLAlchemy 2 |
| Database | SQLite |
| Migrations | Alembic |
| Asynchronous execution | asyncio |
| HTTP testing | HTTPX |
| DNS testing | dnspython |
| Web templates | Jinja2 |
| Frontend | HTMX, Bootstrap, Chart.js |
| Deployment | Docker Compose |
| Testing | pytest |

## Deployment

The intended deployment model is Docker Compose on Linux systems.

The project targets both ARM64 and AMD64 architectures.

Deployment instructions will be published after the corresponding implementation and validation stages are complete.

## Development Status

**Status: Initial repository setup and architecture development.**

Chrysalis LinkWatch is under active development.

The architecture and initial repository structure are being established before implementation of the monitoring modules.

Planned features should not be considered implemented or production-ready unless explicitly documented as validated.

## Project Principles

- Lightweight and modular design.
- Open-source development.
- Local-first operation.
- Vendor-independent monitoring.
- Security by design.
- Objective, evidence-based diagnostics.
- Reproducible deployment.
- Minimal operational complexity.

## Scope Limitations

The initial version does not aim to provide:

- Centralized multi-tenant management.
- Mobile applications.
- AI-based predictive failure analysis.
- Automatic router configuration changes.
- General-purpose network discovery.
- Mandatory cloud infrastructure.

## Contributing

Contribution guidelines will be documented in [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Chrysalis LinkWatch is distributed under the MIT License.

See [LICENSE](LICENSE) for the complete license text.

Copyright (c) 2026 Chrysalis Network Solutions.
