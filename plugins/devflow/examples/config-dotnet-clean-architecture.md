# devflow config

## Project
- Name: payments-api
- Description: REST API that registers accounts and charges, notifying an antifraud service.
- Default branch: main

## Task manager
- Tool: azure-boards
- Location: my-org/payments + area path payments\api
- Status mapping:
  - Backlog: New
  - Ready: Approved
  - In Progress: Committed
  - In Review: Committed (board column "In Review")
  - Done: Done
- Task text language: Português

## Product
- Users / audience: internal back-office and partner integrations
- Max task size: one PR, under one day of work
- Extra definition of done: OpenAPI updated; structured logs for new flows

## Stack
- Language: C# 13 / .NET 9
- Frameworks: ASP.NET Core Minimal APIs, EF Core, MediatR
- Data / messaging: PostgreSQL, Azure Service Bus
- Test framework: xUnit, NSubstitute, Testcontainers
- Build: `dotnet build -warnaserror`
- Test: `dotnet test`
- Lint/format: `dotnet format --verify-no-changes`

## Architecture
- Style: Clean Architecture
- Layout: src/Payments.Domain, src/Payments.Application, src/Payments.Infrastructure, src/Payments.Api; tests/ mirrors src/
- Dependency rule: Domain depends on nothing; Application on Domain; Infrastructure and Api on Application
- Patterns to use: CQRS with MediatR, Result<T> instead of exceptions for business errors, Repository per aggregate, Outbox for integration events, Options pattern for config
- Patterns to avoid: generic repository, static service locators, AutoMapper, business logic in endpoints
- ADR folder: docs/adr

## Conventions
- Naming: PascalCase types; commands end in Command, queries in Query, handlers in Handler
- Error handling: Result<T> in Application; ProblemDetails (RFC 9457) at the API edge
- Logging / observability: ILogger with structured templates, OpenTelemetry traces
- API style: /v1/ prefix, kebab-case routes, idempotency key on POST

## Agent notes
### product-owner
- Group tasks under a Feature per business capability.
### architect
- Any new NuGet package needs an ADR.
### developer
- Use CancellationToken on every async method.
### qa-reviewer
- Reject any endpoint without authorization unless the task says it is public.
