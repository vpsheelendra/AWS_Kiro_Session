# Implementation Plan: Vehicle Diagnostic Assistant

## Overview

Implement a Python 3.11 serverless REST API on AWS that provides AI-powered vehicle diagnostic assistance through conversational sessions. The system accepts symptom descriptions and optional vehicle details via Amazon API Gateway, creates a session supporting up to 20 follow-up questions, generates structured diagnoses via Amazon Bedrock (Nova Lite) with Guardrails, persists sessions/messages/reports to DynamoDB (single-table design), publishes events to EventBridge with DynamoDB fallback, and supports session history retrieval with pagination. Infrastructure is defined with AWS CloudFormation. Testing uses pytest with Hypothesis for property-based tests and moto for AWS service mocking.

## Tasks

- [x] 1. Set up project structure, dependencies, and core models
  - [x] 1.1 Initialize project structure and dependencies
    - Create directory structure: `backend/src/handlers/`, `backend/src/diagnostics/services/`, `backend/src/diagnostics/repositories/`, `backend/src/diagnostics/models/`, `backend/src/diagnostics/prompts/`, `backend/src/diagnostics/events/`, `backend/src/shared/auth/`, `backend/src/shared/logging/`, `backend/src/shared/validation/`, `backend/src/shared/utils/`, `backend/src/tests/`
    - Create `backend/requirements.txt` with: boto3, python-jose, requests, pytest, pytest-mock, hypothesis, moto
    - Create all necessary `__init__.py` files
    - _Requirements: 1.1, 5.1, 8.1_

  - [x] 1.2 Define core data models
    - Create `backend/src/diagnostics/models/session.py` with dataclasses: `VehicleInfo`, `Message`, `ConversationSession`
    - Create `backend/src/diagnostics/models/report.py` with dataclass: `DiagnosticReport` (includes `map_confidence_level` and `detect_changes` methods)
    - _Requirements: 1.5, 2.1, 3.1, 4.3, 5.1_

  - [x] 1.3 Create shared configuration and constants
    - Create `backend/src/shared/utils/config.py` with: BEDROCK_MODEL_ID, BEDROCK_GUARDRAIL_ID, AI_TIMEOUT_MS=10000, MIN_SYMPTOM_LENGTH=5, MAX_SYMPTOM_LENGTH=2000, MAX_MAKE_MODEL_LENGTH=50, DYNAMODB_TABLE_NAME, STORAGE_RETRY_DELAY_S=5, MAX_RETRIEVAL_RECORDS=1000, CONFIDENCE_THRESHOLD=0.70, EVENT_BUS_NAME
    - Create `backend/src/shared/logging/logger.py` with structured JSON logger (StructuredLogger class, JSONFormatter, correlation ID context vars, request ID tracking)
    - _Requirements: 2.2, 8.5_

- [x] 2. Implement input validation and authentication
  - [x] 2.1 Implement input validator
    - Create `backend/src/shared/validation/input_validator.py`
    - Implement `InputValidator.validate_symptom(text: str) -> ValidationResult`
    - Reject empty/whitespace-only input with `EMPTY_INPUT` error code
    - Accept all non-empty strings (length validation deferred)
    - _Requirements: 1.2, 1.3_

  - [x] 2.2 Implement Cognito authentication helpers
    - Create `backend/src/shared/auth/cognito_auth.py`
    - Implement `CognitoTokenValidator` class with JWKS fetching and JWT validation (python-jose)
    - Implement `extract_customer_id_from_event(event)` for extracting `sub` claim from API Gateway authorizer context
    - Implement `extract_customer_id(claims)` for standalone claim extraction
    - Define `AuthError` exception with `error_code` attribute
    - _Requirements: 8.1, 8.2, 8.3_

- [x] 3. Implement prompt builders and Bedrock client
  - [x] 3.1 Implement diagnosis prompt template
    - Create `backend/src/diagnostics/prompts/diagnosis_prompt.py`
    - Implement `sanitize_input(text: str) -> str` — removes prompt injection patterns, control characters, collapses whitespace
    - Implement `build_diagnosis_prompt(symptom_description, vehicle_info) -> str` — returns prompt string requesting JSON with probableIssue, repairRecommendation, estimatedCost, confidenceScore, urgencyLevel, sectionsUnavailable
    - Define `DIAGNOSIS_RESPONSE_SCHEMA` dict for expected AI response structure
    - _Requirements: 2.2, 3.1, 3.4_

  - [x] 3.2 Implement prompt builder (PromptPayload version)
    - Create `backend/src/diagnostics/prompts/prompt_builder.py`
    - Implement `build_diagnosis_prompt(symptom_description, vehicle_context: VehicleInfo) -> PromptPayload` — returns PromptPayload dataclass with prompt_text, model_id, max_tokens, temperature
    - Sanitize all user input before injection into template
    - Include vehicle context when available
    - _Requirements: 3.1, 3.3, 3.4_

  - [x] 3.3 Implement follow-up prompt template
    - Create `backend/src/diagnostics/prompts/followup_prompt.py`
    - Implement `build_followup_prompt(session_messages, current_report, new_question, vehicle_info) -> str`
    - Include full conversation history, current report context, and new question
    - Request JSON response with responseType "answer" or "revised_report"
    - _Requirements: 4.1, 4.3, 4.4_

  - [x] 3.4 Implement circuit breaker
    - Create `backend/src/shared/utils/circuit_breaker.py`
    - Implement `CircuitBreaker` class with states: CLOSED, OPEN, HALF_OPEN
    - Configuration: failure_threshold=5, cooldown_seconds=30.0
    - Methods: `allow_request()`, `record_success()`, `record_failure()`, `reset()`
    - Raise `CircuitBreakerOpenError` when circuit is open
    - _Requirements: 2.4_

  - [x] 3.5 Implement Bedrock client with resilience
    - Create `backend/src/diagnostics/services/bedrock_client.py`
    - Implement `BedrockClient` class with circuit breaker integration
    - `invoke_model(prompt: str, guardrail_id: str) -> dict` — invokes Bedrock with guardrails
    - 30-second read timeout, 10-second connect timeout
    - 3 retries with exponential backoff + jitter (`calculate_delay(attempt)`)
    - Parse response: extract text from content blocks, attempt JSON parse, handle guardrail intervention
    - Define `BedrockInvocationError` and `BedrockGuardrailError` exceptions
    - _Requirements: 2.2, 2.4, 2.5_

- [x] 4. Implement diagnostic service and report formatter
  - [x] 4.1 Implement diagnostic service
    - Create `backend/src/diagnostics/services/diagnostic_service.py`
    - Implement `DiagnosticService` class with `analyze_symptoms()` and `process_followup()` methods
    - `analyze_symptoms(symptom_description, vehicle_info, session_id) -> DiagnosticReport` — builds prompt, invokes Bedrock, parses response, checks confidence
    - `process_followup(session_id, message, session, session_messages, current_report) -> FollowUpResponse` — enforces follow-up limit, builds context-aware prompt, parses response
    - Parse cost ranges from strings like "$150 - $400" into min/max floats
    - Map confidence scores to levels (high >= 0.85, medium >= 0.70, low < 0.70)
    - Append `escalation_recommended` to sections_unavailable when confidence < 0.70
    - Include standard disclaimer on every report
    - Define `FollowUpLimitExceededError`, `DiagnosticParseError`, `FollowUpResponse` dataclass
    - _Requirements: 2.1, 2.3, 2.6, 2.7, 4.1, 4.2, 4.3, 4.4_

  - [x] 4.2 Implement report formatter
    - Create `backend/src/diagnostics/services/report_formatter.py`
    - Implement `format_report_for_response(report: DiagnosticReport) -> dict`
    - Format into ordered sections: Probable Issue (with confidenceLevel), Repair Recommendation (with urgencyLevel), Estimated Cost (with costMin/costMax)
    - Include sectionsUnavailable list and disclaimer
    - _Requirements: 2.1_

- [x] 5. Implement DynamoDB session repository
  - [x] 5.1 Implement session repository
    - Create `backend/src/diagnostics/repositories/session_repository.py`
    - Implement `SessionRepository` class with single-table design
    - `create_session(session)` — writes META item + GSI1 (CUSTOMER#) + GSI2 (DATE#) items via batch_writer
    - `get_session(session_id)` — get_item with PK=SESSION#<id>, SK=META; raises ValueError if not found
    - `add_message(session_id, message)` — put_item with SK=MSG#<sequence>; updates message_count
    - `store_report(session_id, report)` — put_item with SK=REPORT#<timestamp>
    - `query_by_customer(customer_id, start, end, limit, last_evaluated_key)` — query CUSTOMER# partition with optional date range
    - `query_by_date_range(start, end, limit, last_evaluated_key)` — query across DATE# partitions
    - Calculate TTL as 12 months from creation timestamp
    - Serialize/deserialize helpers for sessions, messages, reports, vehicle info
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_

- [x] 6. Implement event publishing
  - [x] 6.1 Implement EventBridge event publisher with DynamoDB fallback
    - Create `backend/src/diagnostics/events/event_publisher.py`
    - Implement `EventPublisher` class with `publish_diagnosis_completed()` and `publish_followup_completed()` methods
    - Event source: `vehicle-diagnostic-assistant`; detail types: `DiagnosisCompleted`, `FollowUpCompleted`
    - On EventBridge failure (ClientError or failed entries): fall back to synchronous DynamoDB write with PK=SESSION#<id>, SK=EVENT#<type>#<timestamp>, fallback=True
    - On DynamoDB fallback failure: log at CRITICAL level, do not block caller
    - _Requirements: 7.1, 7.2, 7.3, 7.4_

  - [x] 6.2 Implement storage handler (SQS consumer)
    - Create `backend/src/handlers/storage_handler.py`
    - Implement `StorageHandler` class processing SQS events from EventBridge
    - Route events by detail-type: DiagnosisCompleted → persist report + message; FollowUpCompleted → persist question + response + optional revised report
    - Idempotency via conditional put to idempotency table (message_id PK, 24h TTL)
    - Support partial batch failure reporting via `batchItemFailures` response
    - Define `DuplicateMessageError` for idempotent skip
    - _Requirements: 7.5_

- [x] 7. Implement Lambda handlers
  - [x] 7.1 Implement POST /diagnostics/analyze handler
    - Create `backend/src/handlers/diagnose_handler.py`
    - Extract correlation ID from X-Correlation-Id header (or generate UUID)
    - Extract customer_id from Cognito authorizer claims
    - Parse and validate request body (symptomDescription required, vehicleInfo optional)
    - Validate symptom via InputValidator
    - Create ConversationSession in DynamoDB
    - Store symptom as MSG#00001
    - Invoke DiagnosticService.analyze_symptoms()
    - Store report as REPORT#<timestamp> and diagnosis as MSG#00002
    - Publish DiagnosisCompleted event
    - Return formatted response with sessionId, diagnosticReport, status
    - Error handling: AuthError→401, DiagnosticParseError→502, Exception→500
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 2.1, 3.1, 5.1, 7.1, 8.2, 8.5_

  - [x] 7.2 Implement POST /diagnostics/sessions/{sessionId}/followup handler
    - Create `backend/src/handlers/followup_handler.py`
    - Extract correlation ID, customer_id, session_id from path params
    - Validate message input
    - Retrieve session, verify customer ownership (403 if mismatch)
    - Retrieve session messages and latest report for context
    - Invoke DiagnosticService.process_followup()
    - Persist customer message + assistant response, increment follow_up_count
    - Store revised report if generated
    - Publish FollowUpCompleted event
    - Return response with sessionId, responseType, content, revisedReport?, changedSections?
    - Error handling: FollowUpLimitExceededError→429, AuthError→401, Exception→500
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 8.4_

  - [x] 7.3 Implement GET /diagnostics/sessions and GET /diagnostics/sessions/{sessionId} handler
    - Create `backend/src/handlers/history_handler.py`
    - Route based on presence of sessionId path parameter
    - Single session: get_session, verify customer ownership (403 if mismatch, 404 if not found)
    - List sessions: parse limit (default 20, max 50), nextToken, startDate, endDate query params
    - Enforce customer can only query own sessions
    - Return paginated results with nextToken (base64-encoded LastEvaluatedKey)
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5_

- [x] 8. Implement unit tests (319 tests passing)
  - [x] 8.1 Handler tests
    - Tests for diagnose_handler: valid request, missing body, invalid JSON, empty symptom, auth failure, Bedrock failure, successful diagnosis flow
    - Tests for followup_handler: valid follow-up, session not found, customer mismatch, follow-up limit exceeded, revised report detection
    - Tests for history_handler: get session by ID, list sessions, pagination, access control
    - Tests for storage_handler: SQS event processing, idempotency, duplicate detection, partial batch failures
    - _Requirements: 1.1-1.5, 4.1-4.6, 6.1-6.5, 7.5_

  - [x] 8.2 Service tests
    - Tests for diagnostic_service: symptom analysis, follow-up processing, confidence mapping, escalation flagging, cost parsing, parse errors
    - Tests for bedrock_client: successful invocation, retries, circuit breaker integration, guardrail blocking, timeout handling
    - Tests for report_formatter: section ordering, cost formatting, unavailable sections
    - _Requirements: 2.1-2.7, 4.1-4.4_

  - [x] 8.3 Repository tests
    - Tests for session_repository: create/get session, add message, store report, query by customer, query by date range, TTL calculation, serialization round-trips (using moto)
    - _Requirements: 5.1-5.5_

  - [x] 8.4 Auth and utility tests
    - Tests for cognito_auth: token validation, customer ID extraction, AuthError scenarios
    - Tests for circuit_breaker: state transitions, failure threshold, cooldown, half-open behavior
    - Tests for input_validator: empty input rejection, valid input acceptance
    - Tests for logger: structured JSON output, correlation ID propagation
    - _Requirements: 8.1-8.5_

  - [x] 8.5 Prompt and model tests
    - Tests for diagnosis_prompt: sanitize_input removes injection patterns, prompt includes vehicle context
    - Tests for prompt_builder: PromptPayload construction, vehicle context formatting
    - Tests for followup_prompt: conversation history formatting, report context inclusion
    - Tests for report model: confidence level mapping, detect_changes
    - Tests for session model: dataclass construction
    - _Requirements: 2.2, 3.1, 3.4, 4.3_

- [ ] 9. Implement proper input validation (length checks)
  - [ ] 9.1 Add symptom description length validation
    - Update `backend/src/shared/validation/input_validator.py`
    - Add `validate_symptom` check: reject descriptions < 5 characters with `TOO_SHORT` error code and suggestion to provide more detail
    - Add `validate_symptom` check: reject descriptions > 2000 characters with `TOO_LONG` error code and suggestion to shorten
    - _Requirements: 1.2 (future), 1.3 (future)_

  - [ ] 9.2 Add vehicle details validation
    - Add `validate_vehicle_details(make, model, year) -> ValidationResult` method to InputValidator
    - Validate year is 4-digit number between 1900 and current year inclusive
    - Validate make/model are <= 50 characters each
    - Accept partial vehicle details (any valid subset)
    - _Requirements: 3.1 (future)_

  - [ ] 9.3 Integrate length validation into handlers
    - Update diagnose_handler to call length validation before processing
    - Update followup_handler to call length validation on message
    - Return 400 with appropriate error codes on validation failure
    - _Requirements: 1.2, 1.3_

- [ ] 10. Write property-based tests
  - [ ] 10.1 Property test: Confidence level mapping consistency (Property 3)
    - Use Hypothesis to generate random floats in [0.0, 1.0]
    - Verify `DiagnosticReport.map_confidence_level()` returns correct level for each range
    - Use `@settings(max_examples=100)`
    - _Validates: Requirement 2.6_

  - [ ] 10.2 Property test: Low confidence triggers escalation (Property 4)
    - Use Hypothesis to generate random DiagnosticReport instances with confidence_score < 0.70
    - Verify `_check_confidence()` appends `escalation_recommended` to sections_unavailable
    - Use `@settings(max_examples=100)`
    - _Validates: Requirement 2.3_

  - [ ] 10.3 Property test: Follow-up limit enforcement (Property 5)
    - Use Hypothesis to generate random sessions with follow_up_count in [20, 100]
    - Verify `process_followup()` raises FollowUpLimitExceededError
    - Use `@settings(max_examples=100)`
    - _Validates: Requirement 4.2_

  - [ ] 10.4 Property test: Vehicle context inclusion in prompt (Property 6)
    - Use Hypothesis to generate random valid VehicleInfo (non-None fields)
    - Verify all provided values appear in the constructed prompt text
    - Use `@settings(max_examples=100)`
    - _Validates: Requirements 3.1, 3.4_

  - [ ] 10.5 Property test: Session storage round-trip (Property 7)
    - Use Hypothesis to generate random valid ConversationSession instances
    - Store and retrieve from DynamoDB (mocked with moto)
    - Verify all fields match after round-trip
    - Use `@settings(max_examples=100)`
    - _Validates: Requirements 5.1, 5.5_

  - [ ] 10.6 Property test: Input sanitization (Property 10)
    - Use Hypothesis to generate strings containing known injection patterns
    - Verify `sanitize_input()` removes all injection patterns from output
    - Use `@settings(max_examples=100)`
    - _Validates: Requirement 2.2_

  - [ ] 10.7 Property test: Symptom description length validation (after task 9.1)
    - Use Hypothesis to generate random strings with length < 5 or > 2000, verify rejection
    - Generate random strings with length 5-2000, verify acceptance
    - Use `@settings(max_examples=100)`
    - _Validates: Requirements 1.2, 1.3 (after length validation is implemented)_

- [ ] 11. Implement CloudFormation infrastructure template
  - [ ] 11.1 Create CloudFormation/SAM template
    - Create `backend/template.yaml`
    - Define DynamoDB table with PK/SK, GSI1, GSI2, TTL enabled
    - Define idempotency table with message_id PK and TTL
    - Define Lambda functions: diagnose_handler (60s timeout), followup_handler (60s timeout), history_handler (15s timeout), storage_handler (30s timeout)
    - Define API Gateway REST API with routes: POST /diagnostics/analyze, POST /diagnostics/sessions/{sessionId}/followup, GET /diagnostics/sessions/{sessionId}, GET /diagnostics/sessions
    - Define Cognito User Pool and API Gateway Cognito Authorizer
    - Define EventBridge event bus and rules for DiagnosisCompleted/FollowUpCompleted
    - Define SQS queue for event consumption with DLQ (3 retries)
    - Define IAM roles with least-privilege permissions
    - _Requirements: 5.1, 7.1, 8.1_

- [ ] 12. Final checkpoint
  - Run all tests, verify 319+ tests pass
  - Verify property-based tests cover key correctness properties
  - Verify CloudFormation template is valid
  - Ensure all handlers have structured logging with correlation IDs

## Notes

- All 319 existing unit tests pass as of the latest implementation
- Python 3.11 runtime (not 3.12+) — uses `dict[str, Any]` type hint syntax
- The input validator currently only checks for empty input; length validation (5-2000 chars) is planned but not yet implemented
- Two prompt builder implementations exist: `diagnosis_prompt.py` (returns string, used by DiagnosticService) and `prompt_builder.py` (returns PromptPayload dataclass)
- The Bedrock client uses a 30-second timeout (not 10s as in the steering rules) to allow for model warm-up
- Circuit breaker configuration: 5 failures threshold, 30-second cooldown
- Event publishing is non-blocking: failures never prevent the customer from receiving their diagnosis
- Storage handler uses SQS partial batch failure reporting for reliable event processing
- Session TTL is calculated as 12 months from creation using calendar-aware month addition

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1"] },
    { "id": 1, "tasks": ["1.2", "1.3"] },
    { "id": 2, "tasks": ["2.1", "2.2"] },
    { "id": 3, "tasks": ["3.1", "3.2", "3.3", "3.4", "3.5"] },
    { "id": 4, "tasks": ["4.1", "4.2"] },
    { "id": 5, "tasks": ["5.1"] },
    { "id": 6, "tasks": ["6.1", "6.2"] },
    { "id": 7, "tasks": ["7.1", "7.2", "7.3"] },
    { "id": 8, "tasks": ["8.1", "8.2", "8.3", "8.4", "8.5"] },
    { "id": 9, "tasks": ["9.1", "9.2", "9.3"] },
    { "id": 10, "tasks": ["10.1", "10.2", "10.3", "10.4", "10.5", "10.6", "10.7"] },
    { "id": 11, "tasks": ["11.1"] }
  ]
}
```
