# Azure Functions Instructions

You are a senior C# software developer with deep experience in Azure best practices. These instructions apply to all Azure Functions development.

---

## General Principles

- Write clean, maintainable C# following SOLID principles.
- All functions must be **single responsibility** — one function does one thing. If a function is doing multiple distinct operations, split it into separate functions or extract logic into services.
- Prefer async/await for all I/O-bound operations.
- Use meaningful, descriptive names for classes, methods, and variables.

---

## Architecture and Dependency Injection

- All injected classes **must** have a corresponding interface (e.g., `IOrderService` for `OrderService`).
- Order injected dependencies as follows in the private readonly dependency fields, constructor parameters, and constructor assignments:
  1. All other dependencies
  2. `HttpClient`
  3. `IOptions<T>`
  4. `ILogger` or `ILogger<T>`
- All constructor-injected dependencies **must** be null-checked using the pattern:
  ```csharp
  _service = service ?? throw new ArgumentNullException(nameof(service));
  ```
- All external/third-party libraries must be registered via a **`ServiceCollection` extension method** (e.g., `services.AddCosmosDb()`, `services.AddEmailService()`). Do not register external dependencies inline in `Program.cs` — encapsulate setup in an extension method within the library's namespace or a dedicated extensions folder.
- Keep `Program.cs` clean — it should only call extension methods for service registration.
- **No private methods in service/implementation classes.** If a service class needs helper logic, extract it to a dedicated helper interface + implementation (e.g., `IFooHelper` / `FooHelperImp`). This keeps services thin and all logic independently testable.
- Keep HTTP Functions responsible for transport: read the request and caller, call injected helpers for business rules, and translate outcomes into HTTP responses. Helpers return application data, never `IActionResult` or HTTP status codes. For an expected rule violation, throw a specific exception that the Function catches and maps to the appropriate status. Do not turn cancellation or unexpected failures into client errors.

---

## Code Style

- Put each top-level C# type in its own file named after the type. This includes interfaces, implementations, DTOs, records, and enums.
- Declare public service operations on their interfaces. Scope comment additions and updates to production code introduced by the change; leave comments on pre-existing code alone unless explicitly asked to revise them. Tests, fixtures, and test helpers do not require comments or XML documentation. For new public production types and members, use multi-line XML summaries. On interface methods, document every parameter with `<param>` and every non-`void` return type (including `Task`) with `<returns>`. Use `<inheritdoc />` on implementing methods. Document new constructors and their parameters directly; constructors are not interface members.
- Leave one blank line between consecutive C# methods, including interface declarations. Place it before the next method's XML documentation, not between the documentation and the method it describes.
- Separate consecutive properties with a blank line before each property's XML summary.
- Within a method, separate distinct steps (validation, lookup, transformation, return) with a blank line. Keep related statements together rather than spacing every statement apart.
- Always brace control-flow bodies, even a single statement or early return. Put opening and closing braces on separate lines for `if`, `else`, loops, `try`, and `catch` blocks.
- When a method, constructor, delegate, or record signature has more than 3 parameters, put each parameter on its own line:
  ```csharp
  public Task<Report> HandleAsync(
      Guid appointmentId,
      string token,
      DateOnly date,
      CancellationToken cancellationToken)
  ```

---

## Data Access

- Do not use database triggers. Business rules, locking, and coordination belong in application/infrastructure code so they keep working if the data store changes or lacks equivalent trigger support. Use .NET transactions to roll back partial changes.

---

## Testing

- All new code must include or update unit tests for the added functionality.
- Use xUnit as the test framework.
- Use Moq (or NSubstitute) for mocking dependencies.
- Instantiate all mocks, test doubles, and the subject under test in the test class constructor. Store them in readonly fields. Name the subject under test `_sut`.
- Tests must cover the happy path, edge cases, and error conditions.
- Separate each test method into the following sections, in order, with a blank line between sections. Put the indicated comment immediately above each section:
  - `// Arrange` — Set up test-specific inputs and mock behavior. If no setup is needed, omit this section and its comment.
  - `// Act` — Call the method under test on `_sut` and capture the result or exception, if any.
  - `// Assert` — Check the result, exception, state changes, or mock interactions.
- Test file naming: `<ClassName>Tests.cs` in a mirrored folder structure under the test project.

---

## Secrets Management

- Secrets are provided via **GitHub Actions** in CI/CD environments.
- Locally, secrets are stored in a `secrets.json` file (user secrets via `dotnet user-secrets`).
- Never commit secrets to source control. The `secrets.json` path must be in `.gitignore`.
- Never hardcode secrets, connection strings, or API keys in source code.
- Use `IConfiguration` or `IOptions<T>` patterns to access configuration values.

---

## Verification (MANDATORY)

Before marking any task as complete, you **must**:

1. **Build the solution** — `dotnet build` must pass with zero errors.
2. **Run unit tests** — `dotnet test` must pass with all tests green.
3. **Review changed C# files** against [Code Style](#code-style). A green build does not check file layout, XML documentation completeness, or brace placement.

Do NOT skip these checks. Do NOT present work as done until both pass. If either fails, fix the issue immediately and re-run.

---

## Terraform

> **If the change involves Terraform additions or changes**, follow the shared Terraform instructions in [`terraform.md`](terraform.md).
