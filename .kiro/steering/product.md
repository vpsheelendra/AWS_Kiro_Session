---
inclusion: always
---

# FleetMate — Product & Engineering Guidelines

## Product Overview

FleetMate is an AI-powered vehicle diagnostic assistant. Customers describe vehicle symptoms via a REST API, optionally provide vehicle context (make, model, year), and receive a structured diagnosis with a probable issue and repair recommendation. All interactions are persisted for analytics.

## Tech Stack

- **Language**: TypeScript (strict mode)
- **Runtime**: Node.js
- **Database**: PostgreSQL
- **AI Integration**: LLM provider abstracted behind an interface (provider-agnostic)
- **Testing**: fast-check for property-based tests, example-based unit and integration tests

## Architecture Principles

- Stateless API layer — no server-side session state between requests
- AI provider abstraction — all LLM calls go through a common interface so providers can be swapped without changing business logic
- Non-blocking storage — persistence failures never block the customer response
- Fail-fast validation — reject invalid input immediately with clear error messages
- Structured diagnosis output — AI responses are always parsed into `probableIssue` and `repairRecommendation` fields

## Code Style

- Use strict TypeScript with explicit interface definitions for all data contracts
- Prefer `interface` over `type` for object shapes
- Use descriptive error codes as string literal unions (e.g., `'TOO_SHORT' | 'TOO_LONG'`)
- All timestamps in ISO 8601 UTC format
- UUIDs (v4) for interaction identifiers
- Keep functions small and single-purpose; orchestration logic lives in dedicated service layers
- Use async/await for all asynchronous operations — no raw Promise chains

## API Conventions

- REST endpoints under `/api/` prefix
- Validation errors return 422 with a `code` and `suggestion` field
- AI/service failures return 503 with a user-friendly `suggestion`
- Retrieval errors return 400 (bad request) or 404 (not found) as appropriate
- All responses include a `timestamp` field in ISO 8601 UTC

## Error Handling

- Log all errors with correlation IDs
- Retry storage failures once within 5 seconds; on second failure, log and continue
- AI timeouts (>10 seconds) are treated as failures — never hang indefinitely
- Never expose internal error details to customers

## Testing

- Property-based tests use fast-check with a minimum of 100 iterations per property
- Tag property tests with feature and property name for traceability
- Unit tests cover edge cases and timing behavior
- Integration tests verify end-to-end flows including database interactions
- All validation boundaries must have corresponding property tests

## Database

- PostgreSQL with indexed `created_at` for efficient date-range queries
- Interaction records retained for a minimum of 12 months
- Vehicle year stored as integer with CHECK constraint (1900–2100)
- Make and model stored as VARCHAR(50)

## Input Validation Rules

- Symptom descriptions: 5–2000 characters
- Vehicle year: 4-digit integer, 1900 to current year inclusive
- Vehicle make/model: 1–50 characters each
- Partial vehicle details are accepted — only provided fields are validated
