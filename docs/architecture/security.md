
# Security Architecture

## 1. Purpose

This document defines the security architecture and baseline security requirements for Chrysalis LinkWatch.

Its purpose is to protect application access, credentials, monitoring configuration, stored results, and the underlying deployment environment.

Security controls must remain consistent with the project's lightweight, modular, local-first architecture.

## 2. Security Principles

Chrysalis LinkWatch follows these security principles:

- **Least privilege:** application processes operate with only the permissions required.
- **Authentication by default:** access to the dashboard and API requires authentication.
- **Secret isolation:** passwords, tokens, and credentials must not be stored in application configuration or source code.
- **Secure defaults:** deployment and application defaults must avoid unnecessary exposure.
- **Input validation:** user-provided configuration must be validated before execution.
- **Data minimization:** sensitive information must not be exposed through logs, API responses, or stored configuration snapshots.
- **Operational transparency:** security-relevant events must be recorded without exposing credentials or other secrets.
- **Defense in depth:** application, database, container, and network controls complement each other.

## 3. Security Scope

The V1.0 security architecture covers:

- Administrator authentication and account protection.
- Password storage and password management.
- Session creation, validation, expiration, and revocation.
- Protection against cross-site request forgery.
- Login attempt rate limiting.
- Secret storage and access.
- Secure application logging.
- Validation of monitoring targets and probe configuration.
- Database access and stored data protection.
- Container and deployment security.
- Network exposure and administrative access.

Security controls must not introduce unnecessary infrastructure or dependencies outside the approved V1.0 scope.


## 4. Administrator Authentication

### 4.1 Account Model

V0.1 supports a single administrator account.

- Only one administrator account is supported.
- Role-based access control (RBAC) is outside the V0.1 scope.
- All dashboard and API access requires successful authentication.
- Unauthenticated requests must not access protected application resources.
- The application must not provide default administrator credentials.

### 4.2 Initial Administrator Provisioning

The initial administrator account must be created through an interactive local console command.

- The administrator must explicitly provide the initial credentials.
- Password input must not be displayed in the terminal.
- Initial credentials must not be stored in source code, environment examples, or deployment defaults.
- The application must not create an administrator account automatically with predefined credentials.

### 4.3 Password Storage

Administrator passwords must be protected using Argon2id.

- Passwords must never be stored in plaintext.
- Password hashes must not be exposed through application endpoints.
- Passwords and password hashes must never be written to application logs.
- Password verification must use the password hashing library rather than custom cryptographic implementations.

### 4.4 Password Management

The administrator must be able to change the account password through the authenticated dashboard.

The password change operation must require:

- Current password.
- New password.
- Confirmation of the new password.

Password recovery is restricted to a local console command.

After a password change or password reset, all existing administrator sessions must be invalidated.

## 5. Session Management

### 5.1 Session Model

Chrysalis LinkWatch uses server-side sessions.

- Session identifiers must be generated using a cryptographically secure random source.
- Session identifiers must be opaque and must not contain user information.
- Session records must be persisted in SQLite.
- The application should store a hash of each session identifier instead of its plaintext value.
- Session validation must be performed on the server for every authenticated request.

### 5.2 Session Cookie

The session identifier must be transmitted through a secure cookie.

The cookie must use the following attributes:

- `HttpOnly`: prevents JavaScript access to the session identifier.
- `SameSite=Lax`: provides a baseline protection against cross-site requests.
- `Secure`: must be enabled when the application is accessed through HTTPS.

The session identifier must not be stored in URLs or exposed through application responses.

### 5.3 Session Lifecycle

The application must support:

- Session creation after successful authentication.
- Session identifier rotation after login.
- Configurable inactivity expiration.
- Configurable absolute expiration.
- Explicit session invalidation during logout.
- Server-side session revocation.

Expired or revoked sessions must no longer grant access to protected resources.

### 5.4 Session Invalidation

All active administrator sessions must be invalidated after:

- Administrator password change.
- Administrator password reset.

Session invalidation must take effect on subsequent authenticated requests.

### 5.5 Cross-Site Request Forgery Protection

State-changing authenticated requests must be protected against Cross-Site Request Forgery (CSRF).

- The application must implement CSRF token validation for state-changing requests.
- Authentication cookies alone must not be considered sufficient CSRF protection.
- Invalid or missing CSRF tokens must cause the request to be rejected.

## 6. Login Protection

### 6.1 Login Attempt Rate Limiting

The authentication system must implement rate limiting for login attempts.

- Repeated failed login attempts must trigger progressively longer delays.
- The system must support temporary login restrictions after repeated failures.
- Rate limiting must be enforced by the application and must not depend exclusively on client-side controls.
- Successful authentication must not bypass existing security restrictions that remain active.

### 6.2 Authentication Error Responses

- Login failures must return generic error messages.
- Responses must not disclose whether a particular username or account exists.
- Authentication errors must not expose password information, password hashes, or internal security mechanisms.

### 6.3 Security Logging

The application must record relevant authentication security events, including:

- Successful administrator authentication.
- Failed authentication attempts.
- Temporary login restrictions.
- Session invalidation events.

Authentication logs must never contain passwords, password hashes, session identifiers, or other authentication secrets.

## 7. Secret Management

### 7.1 Secret Storage

Sensitive credentials and application secrets must be stored as individual files under the deployment `secrets/` directory.

- Each secret must have its own file.
- The `secrets/` directory must be excluded from version control.
- Secret files must never be included in container build contexts or application source code.
- Secrets must not be stored in `.env` files or environment variable examples.
- The application must access secrets through explicitly configured file references.

### 7.2 Database References

The application database must store only logical references to external secrets.

- Database records must never contain plaintext router credentials or application secrets.
- Secret references must identify the corresponding secret file without exposing its contents.
- Missing or inaccessible secret files must be handled as configuration or integration errors.

### 7.3 Container Access

Secret files must be mounted into the application container as read-only.

The deployment must enforce the following initial permissions:

- Secret directory ownership: `root:10001`.
- Secret directory permissions: `0750`.
- Secret file ownership: `root:10001`.
- Secret file permissions: `0440`.

The application process runs as UID/GID `10001` and receives read access through its group membership.

### 7.4 Secret Usage

- Secrets must only be read by components that require them.
- Secret contents must not be exposed through API responses.
- Secret contents must never be written to logs.
- Secrets must not be included in `effective_config_json` or monitoring result snapshots.
- Secret values must not be copied into application configuration records.

### 7.5 Initial Secret Examples

Examples of logical secret files include:

- `secrets/session_secret`
- `secrets/mikrotik_router_01`

These names are illustrative references, not credentials or files that must be created at this stage.

## 8. Secure Logging

### 8.1 Logging Format and Output

Chrysalis LinkWatch must use structured JSON logging.

- Application logs must be written to standard output and standard error.
- Log records must include an appropriate severity level and timestamp.
- Logging must support operational diagnosis without exposing sensitive information.
- Production logging must not expose internal stack traces to users.

### 8.2 Sensitive Information Protection

The application must never write the following information to logs:

- Plaintext passwords.
- Password hashes.
- Session identifiers.
- Authentication tokens.
- Authorization headers.
- Secret values.
- Router credentials.
- Other sensitive authentication material.

### 8.3 Data Sanitization

- URLs must be sanitized before being written to logs.
- Embedded credentials, tokens, and sensitive query parameters must not appear in log records.
- Error messages originating from external services must be reviewed and sanitized before logging.
- Logging must not expose secret file contents or sensitive filesystem information.

### 8.4 Security Event Recording

The application must record relevant security and operational events while preserving confidentiality.

Log records should provide enough context to identify the affected component and understand the event without exposing credentials, secrets, or authentication material.

## 9. Monitoring Target Validation

### 9.1 General Requirements

All monitoring targets and probe configurations must be validated before execution.

- Only authenticated administrators may create, modify, enable, or delete monitoring targets and probe configurations.
- Input validation must be performed by the application.
- Invalid configurations must be rejected before reaching the Probe Engine.
- Validation must be consistent across the dashboard and API.

### 9.2 Supported Target Types

The application must validate targets according to their probe type.

Supported target formats include:

- **ICMP:** IPv4 addresses, IPv6 addresses, and valid hostnames.
- **TCP:** IPv4 addresses, IPv6 addresses, and valid hostnames, with an explicitly configured destination port.
- **DNS:** valid domain names and explicitly configured DNS server addresses.
- **HTTP/HTTPS:** valid URLs using only the HTTP or HTTPS schemes, including supported custom ports.

### 9.3 Network Address Restrictions

Public, private, and loopback addresses are valid monitoring destinations.

- The application must not assume that all private or loopback destinations are unsafe.
- Destination validation must preserve the intended monitoring use cases.
- Network restrictions must not silently rewrite or replace configured destinations.

### 9.4 Prohibited Input and Execution

The application must reject configurations that attempt to:

- Execute arbitrary operating system commands.
- Access arbitrary local filesystem paths.
- Embed credentials in monitoring URLs.
- Use unsupported URL schemes.
- Bypass the defined probe execution interfaces.

Monitoring targets must never be interpreted as executable commands or filesystem instructions.

### 9.5 HTTP/HTTPS Redirect Handling

Automatic HTTP/HTTPS redirects must be disabled.

Redirect responses must be reported as received by the configured probe rather than automatically followed to another destination.

### 9.6 Configuration Ownership

Monitoring target and probe configuration management is restricted to the authenticated administrator.

The Probe Engine must execute only validated configurations provided through the application architecture.

## 10. Docker Container Security

### 10.1 Non-Root Execution

The application container must run as a dedicated non-root user.

- Application UID: `10001`.
- Application GID: `10001`.
- The container must not run application processes as root.
- Persistent application data must be accessible to the application user.

### 10.2 Linux Capabilities

The container must drop all Linux capabilities by default.

- Docker capability configuration must use `cap_drop: ALL`.
- No additional capabilities are granted initially.
- `NET_RAW` must not be enabled in the initial deployment.
- The application must not require privileged container execution.

### 10.3 Filesystem Restrictions

The container root filesystem must be read-only.

- Temporary writable storage must be provided through a `tmpfs` mount at `/tmp`.
- Persistent application data must use an explicitly configured Docker volume.
- Secret files must be mounted read-only.
- The application must not depend on unrestricted writes to the container filesystem.

### 10.4 Container Isolation

The deployment must not use:

- Privileged containers.
- Host network mode.
- Docker socket mounts.
- Unnecessary host filesystem mounts.

Application access to persistent data and secrets must be limited to the required paths.

### 10.5 Image Compatibility

The application image must support both:

- `linux/arm64`
- `linux/amd64`

Multi-platform images must be published using a compatible Docker image manifest.

### 10.6 Container Health

The container must define a Docker HEALTHCHECK.

The health check must use the application's lightweight liveness endpoint and must not depend on external WAN connectivity.

Container health monitoring must not expose credentials, secrets, or sensitive application information.

## 11. Network Exposure and Deployment Access

### 11.1 Network Deployment

Chrysalis LinkWatch is designed for local network deployment.

- The application must be accessible through an explicitly configured LAN address.
- The deployment should use a stable LAN IP address.
- Network access must be controlled through appropriate VLAN and firewall access control policies where available.
- The application must not require public Internet exposure for normal operation.

### 11.2 Application Binding

The application container port must be published using the configured deployment bind address.

- The host bind address must be configurable through `LINKWATCH_BIND_ADDRESS`.
- The application must not be restricted to localhost-only access by default.
- The deployment must not expose the application indiscriminately to public networks.

### 11.3 Administrative Access

- Authentication is mandatory for dashboard and API access.
- Network-level restrictions should limit access to authorized administrative networks.
- LAN accessibility does not replace application authentication.
- Unauthenticated requests must not access protected resources.

### 11.4 Deployment Configuration

Deployment configuration must remain separate from functional application settings.

- Environment variables define deployment-level configuration.
- Functional application settings are stored in SQLite.
- Deployment environment variables must not silently override functional settings.
- Deployment configuration is loaded at application startup and remains immutable during that process lifetime.

## 12. Database and Data Protection

### 12.1 Database Access

The application database must be accessed through the Persistence Layer.

- Application components must not bypass the defined persistence interfaces to modify database records.
- Database access must use SQLAlchemy 2 async and the approved SQLite configuration.
- Database sessions must be scoped to individual units of work.
- Concurrent tasks must not share the same database session.

### 12.2 Data Integrity

- Foreign key enforcement must remain enabled.
- Database transactions must preserve the atomicity of probe result persistence and Event Engine state changes.
- Failed transactions must not leave partially applied incident or execution state updates.
- Database constraints and application validation must work together to preserve data integrity.

### 12.3 Sensitive Data

- Passwords and external credentials must not be stored in plaintext.
- Secret values must remain outside the application database.
- `effective_config_json` must not contain passwords, tokens, or secret contents.
- API responses must expose only information required by the authenticated application interface.

### 12.4 Data Retention

Database retention policies must follow the approved data model:

- Detailed probe results: 30 days.
- Resolved and closed incidents: 12 months.
- Open incidents: retained indefinitely.
- Probe event states and execution sequences: retained for the lifetime of their probe configuration.

Retention operations must not alter incident state, execution counters, or sequence integrity.

### 12.5 Database Backup and Recovery

Database backup and recovery procedures must preserve SQLite consistency.

- Backups must account for SQLite Write-Ahead Logging (WAL) mode.
- Backup procedures must not rely on copying only the main database file while uncheckpointed WAL data may exist.
- Recovery procedures must preserve foreign key relationships and application data integrity.

## 13. Security Verification

Security requirements must be verified through automated tests and deployment validation.

The following areas require verification:

### 13.1 Authentication Tests

- Unauthenticated access to protected resources is rejected.
- Administrator passwords are stored using Argon2id.
- Password changes require the current password and confirmation.
- Password recovery is restricted to the local console.

### 13.2 Session Security Tests

- Session identifiers are generated securely and rotated after login.
- Expired and revoked sessions cannot access protected resources.
- Logout invalidates the corresponding session.
- Password changes and resets invalidate all active sessions.
- Invalid or missing CSRF tokens are rejected for state-changing requests.

### 13.3 Login Protection Tests

- Repeated failed login attempts trigger progressive delays.
- Temporary login restrictions are enforced.
- Authentication errors do not disclose sensitive account information.
- Authentication logs do not contain passwords or session identifiers.

### 13.4 Secret Protection Tests

- Secret files are excluded from version control and container build contexts.
- Secret files are mounted read-only.
- The application can read authorized secrets without running as root.
- Secret values are absent from database records, API responses, and logs.

### 13.5 Input Validation Tests

- Supported target formats are accepted.
- Invalid addresses, domains, URLs, ports, and schemes are rejected.
- Public, private, and loopback destinations remain valid.
- Arbitrary commands and local filesystem paths are rejected.
- HTTP/HTTPS redirects are not followed automatically.

### 13.6 Deployment Security Tests

- The application runs as UID/GID `10001`.
- All Linux capabilities are dropped.
- The container root filesystem is read-only.
- Temporary storage uses the configured `tmpfs`.
- Secret mounts are read-only.
- The deployment does not use privileged mode, host networking, or Docker socket mounts.
- ARM64 and AMD64 image compatibility is verified independently.
