
# Contributing to Chrysalis LinkWatch

Thank you for your interest in contributing to Chrysalis LinkWatch.

Chrysalis LinkWatch is an open-source project developed by Chrysalis Network Solutions.

Our goal is to build a lightweight, modular, and reliable WAN connectivity monitoring and diagnostics tool.

Contributions are welcome, provided they follow the project's architecture, security requirements, and development principles.

## Before Contributing

Before submitting changes:

1. Review the project README.
2. Understand the current project architecture.
3. Check existing issues and discussions.
4. Avoid introducing functionality outside the approved project scope.
5. Discuss significant architectural changes before implementing them.

## Development Principles

Contributions should prioritize:

- Simplicity and maintainability.
- Modular architecture.
- Separation of responsibilities.
- Security by design.
- ARM64 and AMD64 compatibility.
- Low resource consumption.
- Automated testing.
- Clear technical documentation.

Avoid unnecessary dependencies and infrastructure complexity.

## Branching Strategy

The main branch is `main`.

Create working branches using the following prefixes:

- `feature/` for new functionality.
- `fix/` for bug fixes.
- `docs/` for documentation changes.

Example:

`feature/dns-probe`

## Commit Messages

Use Conventional Commits.

Examples:

- `feat: add DNS probe`
- `fix: correct probe timeout handling`
- `docs: update architecture overview`
- `test: add scheduler unit tests`
- `refactor: simplify event processing`

## Code Quality

Contributions should:

- Follow the project's Python configuration.
- Use type hints where appropriate.
- Keep functions and modules focused.
- Avoid unnecessary code duplication.
- Include tests for new behavior.
- Update documentation when required.

Ruff and pytest are the planned tools for code quality and automated testing.

## Testing

New functionality should include appropriate tests.

Depending on the change, these may include:

- Unit tests.
- Integration tests.
- API tests.
- Deployment validation.

Do not claim that functionality is validated unless the corresponding tests have been executed successfully.

## Security

Never commit:

- Passwords.
- API tokens.
- Private keys.
- Real environment files.
- Database files containing operational data.
- Sensitive customer or infrastructure information.

Report security vulnerabilities privately to the project maintainers rather than publishing sensitive details in public issues.

## Architectural Changes

Changes affecting architecture, data models, security, dependencies, or project scope should be discussed before implementation.

Approved architectural decisions must remain consistent with the project documentation.

## Pull Requests

Pull requests should include:

- A clear description of the change.
- The reason for the change.
- Relevant tests.
- Documentation updates when necessary.
- Any known limitations.

Keep changes focused and avoid combining unrelated modifications.

## License

By contributing to Chrysalis LinkWatch, you agree that your contributions will be distributed under the project's MIT License.

Copyright (c) 2026 Chrysalis Network Solutions.
