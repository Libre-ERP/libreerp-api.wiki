# Code Standards - .NET 8 API Contribution Guide

This document outlines the coding and contribution standards for the **libreerp-api** project built with **.NET 8**. All contributors must follow these guidelines to ensure consistency, maintainability, and high code quality.

---

##  Commit Guidelines

Every commit must be:

- **Atomic** – One logical change per commit.
- **Descriptive** – Clear and concise explanation of the change.
- **Linked to an Issue** – Reference a GitHub issue whenever possible.

###  Commit Message Format

```
[TYPE] #[ISSUE_ID] - Short summary

Optional longer description, reasoning, or notes.
```

#### Accepted Types:
- `feat` – New feature or endpoint
- `fix` – Bug fix
- `refactor` – Code restructuring or cleanup
- `docs` – Documentation updates
- `test` – Unit or integration test additions or fixes
- `chore` – Build system, configs, or minor adjustments

#### Example:
```
[feat] #12 - Add authentication middleware

Implements JWT-based authentication using custom middleware.
```

---

##  Pull Request (PR) Guidelines

All pull requests must:

- Target the `develop` branch.
- Be linked to an issue.
- Include a clear title and body.
- Include tests if applicable.
- Be approved by at least one reviewer.

### PR Title Format

```
[TYPE] #[ISSUE_ID] - Description
```

### PR Body Requirements

- What was changed and why.
- Affected files, classes, or modules.
- Confirmations (tested locally, no breaking changes, etc.)

---

##  .NET Coding Standards

- Use **PascalCase** for class, method, and property names.
- Use **camelCase** for private fields (with `_` prefix) and variables.
- Use **dependency injection** instead of static service access.
- Keep **controllers lean**, delegate logic to services.
- Validate **all inputs** using DTOs and data annotations.
- Return **standardized error responses** (e.g. using ProblemDetails or custom `ApiResponse` objects).
- Follow **C# 12 / .NET 8 best practices**, including minimal APIs where appropriate.

---

##  Testing

- Place tests under `tests/LibreERP.API.Tests/`.
- Use xUnit for testing.
- Use mock dependencies via Moq or similar.
- Cover edge cases and error handling paths.
- Include integration tests for HTTP endpoints if possible.

---

##  Security Standards

- Use **JWT** authentication for secured endpoints.
- Protect sensitive endpoints with `Authorize` attributes.
- Avoid logging sensitive information (passwords, tokens).
- Validate all input coming from users or external sources.

---

##  Project Structure Example

```
LibreERP.API/
├── Controllers/
├── Services/
├── Models/
├── DTOs/
├── Middleware/
├── Program.cs
└── appsettings.json
```

---

##  What Will Be Rejected

- PRs targeting `main` directly.
- Commits without issue references or clear messages.
- Code without null checks or exception handling.
- Code violating naming conventions or structure.
- Contributions missing relevant unit tests.

---

For questions, refer to the project maintainer or open a discussion in the community space.

Together we build maintainable, secure, and scalable APIs.
