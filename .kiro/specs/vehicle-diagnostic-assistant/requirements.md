# Requirements Document

## Introduction

The Vehicle Diagnostic Assistant is an AI-powered conversational session system that helps customers identify possible vehicle problems. Customers describe their vehicle symptoms through a REST API, and the system uses Amazon Bedrock to analyze those symptoms and generate a structured diagnostic report. Each diagnosis starts a conversational session that supports up to 20 follow-up questions, allowing customers to refine their diagnosis through iterative conversation. All sessions and messages are stored in DynamoDB for analytics and future reference.

## Glossary

- **Diagnostic_Assistant**: The AI-powered conversational system that receives vehicle symptom descriptions and produces diagnoses and repair recommendations via Amazon Bedrock.
- **Customer**: An authenticated user (via Cognito JWT) who interacts with the Diagnostic_Assistant to describe vehicle symptoms and receive diagnostic information.
- **Symptom_Description**: A natural language input from the Customer describing the vehicle problem or behavior observed.
- **Diagnostic_Report**: The structured output from the AI containing probable issue, repair recommendation, urgency level, confidence score, estimated cost range, and disclaimer.
- **Conversation_Session**: A persistent session (identified by UUID) that groups an initial diagnosis and up to 20 follow-up interactions. Stored with PK `SESSION#<id>` in DynamoDB.
- **Follow_Up**: A subsequent question within an existing Conversation_Session that provides additional context or requests clarification about the diagnosis.
- **Session_Store**: The DynamoDB single-table design that persists all Conversation_Sessions, Messages, and Diagnostic_Reports.
- **Vehicle_Info**: Optional vehicle context (make, model, year) provided by the Customer to improve diagnosis accuracy.
- **Event_Bus**: Amazon EventBridge bus that receives DiagnosisCompleted and FollowUpCompleted events for async processing.

## Requirements

### Requirement 1: Conversational Symptom Input

**User Story:** As a Customer, I want to describe my vehicle symptoms in natural language and start a diagnostic session, so that I can get AI-powered diagnostic help and ask follow-up questions.

#### Acceptance Criteria

1. WHEN a Customer submits a POST request to `/diagnostics/analyze` with a `symptomDescription` field, THE Diagnostic_Assistant SHALL create a new Conversation_Session, store the symptom as the first message, invoke Bedrock for analysis, and return a Diagnostic_Report with a `sessionId`.
2. WHEN a `symptomDescription` is empty or contains only whitespace, THE Diagnostic_Assistant SHALL reject the request with a 400 status code and error code `EMPTY_INPUT`.
3. WHEN the request body is missing the `symptomDescription` field, THE Diagnostic_Assistant SHALL reject the request with a 400 status code and error code `MISSING_FIELD`.
4. WHEN the request body is not valid JSON, THE Diagnostic_Assistant SHALL reject the request with a 400 status code and error code `INVALID_JSON`.
5. THE Diagnostic_Assistant SHALL assign a unique UUID to each new Conversation_Session and return it as `sessionId` in the response.

### Requirement 2: AI-Powered Diagnosis Generation

**User Story:** As a Customer, I want to receive a structured AI-generated diagnosis based on my symptom description, so that I can understand what might be wrong with my vehicle.

#### Acceptance Criteria

1. WHEN a valid Symptom_Description is received, THE Diagnostic_Assistant SHALL generate a Diagnostic_Report containing: `probableIssue` (non-empty string), `repairRecommendation` (non-empty string), `urgencyLevel` (one of: low, medium, high, critical), `estimatedCost` (object with `min`, `max`, `currency` fields), `confidenceScore` (float 0.0-1.0), `confidenceLevel` (low, medium, high), `sectionsUnavailable` (array), `generatedAt` (ISO 8601 UTC), `disclaimer` (standard AI disclaimer), and `sections` (ordered array of formatted sections).
2. WHEN generating a Diagnostic_Report, THE Diagnostic_Assistant SHALL invoke Amazon Bedrock with a sanitized prompt that prevents prompt injection, applies Bedrock Guardrails, and requests structured JSON output.
3. IF the AI model returns a confidence score below 0.70, THEN THE Diagnostic_Assistant SHALL append `escalation_recommended` to the `sectionsUnavailable` array.
4. IF the AI model fails to generate a response after 3 retry attempts (with exponential backoff and jitter), THEN THE Diagnostic_Assistant SHALL return a 502 error with code `AI_RESPONSE_ERROR`.
5. IF the Bedrock Guardrail blocks the request, THEN THE Diagnostic_Assistant SHALL record the failure via the circuit breaker and raise a guardrail error.
6. THE Diagnostic_Assistant SHALL map confidence scores to levels: >= 0.85 is "high", >= 0.70 is "medium", < 0.70 is "low".
7. THE Diagnostic_Assistant SHALL include a standard disclaimer in every Diagnostic_Report stating the diagnosis is AI-generated and should be confirmed by a certified mechanic.

### Requirement 3: Vehicle Context Collection

**User Story:** As a Customer, I want to optionally provide my vehicle details, so that the Diagnostic_Assistant can give more accurate diagnoses.

#### Acceptance Criteria

1. WHEN a Customer includes a `vehicleInfo` object with `make`, `model`, and/or `year` fields in the analyze request, THE Diagnostic_Assistant SHALL include those details in the AI prompt and store them on the Conversation_Session.
2. IF the Customer does not provide `vehicleInfo` or provides an empty object, THEN THE Diagnostic_Assistant SHALL proceed with diagnosis generation using only the Symptom_Description.
3. IF the Customer provides only partial vehicle details (e.g., make without model or year), THEN THE Diagnostic_Assistant SHALL proceed using whatever vehicle details were provided as context for the diagnosis.
4. WHEN vehicle details are provided, THE Diagnostic_Assistant SHALL sanitize each field individually before including it in the AI prompt.
5. THE Diagnostic_Assistant SHALL store the Vehicle_Info on the Conversation_Session metadata in DynamoDB.

### Requirement 4: Follow-Up Questions

**User Story:** As a Customer, I want to ask follow-up questions about my diagnosis within the same session, so that I can get clarification or provide additional symptoms without starting over.

#### Acceptance Criteria

1. WHEN a Customer submits a POST request to `/diagnostics/sessions/{sessionId}/followup` with a `message` field, THE Diagnostic_Assistant SHALL retrieve the session context, invoke Bedrock with the full conversation history, and return either a text answer or a revised Diagnostic_Report.
2. THE Diagnostic_Assistant SHALL enforce a maximum of 20 follow-up questions per Conversation_Session. WHEN the limit is reached, THE Diagnostic_Assistant SHALL return a 429 status code with error code `FOLLOWUP_LIMIT_EXCEEDED`.
3. WHEN the AI determines that new information warrants a revised diagnosis, THE Diagnostic_Assistant SHALL return a response with `responseType: "revised_report"`, the revised report, and a list of `changedSections` compared to the previous report.
4. WHEN the AI provides a simple text answer, THE Diagnostic_Assistant SHALL return a response with `responseType: "answer"` and the text content.
5. THE Diagnostic_Assistant SHALL verify that the requesting Customer owns the session before processing the follow-up. IF the session belongs to a different customer, THEN THE Diagnostic_Assistant SHALL return a 403 status code.
6. WHEN a follow-up is processed, THE Diagnostic_Assistant SHALL persist both the customer's question and the assistant's response as Messages in the session, increment the follow-up count, and emit a `FollowUpCompleted` event.

### Requirement 5: Session Storage

**User Story:** As a system operator, I want all diagnostic sessions and messages stored persistently, so that I can perform analytics and reference past interactions.

#### Acceptance Criteria

1. WHEN a Conversation_Session is created, THE Session_Store SHALL persist a session metadata item with PK `SESSION#<id>` / SK `META` containing: session_id, customer_id, created_at, updated_at, status, vehicle_info, message_count, follow_up_count, and ttl.
2. WHEN a Message is added to a session, THE Session_Store SHALL persist it with PK `SESSION#<id>` / SK `MSG#<sequence>` and update the session's message_count and updated_at fields.
3. WHEN a Diagnostic_Report is generated, THE Session_Store SHALL persist it with PK `SESSION#<id>` / SK `REPORT#<timestamp>`.
4. THE Session_Store SHALL set a TTL attribute on all session items calculated as 12 months from the session creation timestamp.
5. THE Session_Store SHALL create GSI entries for customer queries (PK `CUSTOMER#<id>` / SK `SESSION#<timestamp>#<id>`) and date queries (PK `DATE#<yyyy-mm-dd>` / SK `SESSION#<timestamp>#<id>`).

### Requirement 6: Session History Retrieval

**User Story:** As a Customer, I want to retrieve my past diagnostic sessions, so that I can review previous diagnoses and continue conversations.

#### Acceptance Criteria

1. WHEN a GET request is made to `/diagnostics/sessions/{sessionId}`, THE Session_Store SHALL return the session metadata if the requesting Customer owns the session. IF the session does not exist, THEN return 404. IF the Customer does not own the session, THEN return 403.
2. WHEN a GET request is made to `/diagnostics/sessions` with optional `startDate`, `endDate`, and `limit` query parameters, THE Session_Store SHALL return a paginated list of the Customer's sessions sorted by most recent first.
3. THE Session_Store SHALL support pagination via a `nextToken` query parameter (base64-encoded DynamoDB LastEvaluatedKey) and return a `nextToken` in the response when more results are available.
4. THE Session_Store SHALL enforce a maximum page size of 50 and default to 20 results per page.
5. THE Diagnostic_Assistant SHALL enforce that Customers can only query their own sessions. IF a `customerId` query parameter is provided that differs from the authenticated user, THEN return 403.

### Requirement 7: Event Publishing

**User Story:** As a system operator, I want diagnostic events published asynchronously, so that downstream systems can process analytics and audit data without blocking the customer experience.

#### Acceptance Criteria

1. WHEN a diagnosis is completed, THE Diagnostic_Assistant SHALL publish a `DiagnosisCompleted` event to EventBridge containing: sessionId, customerId, correlationId, timestamp, diagnosticReport, and messageSequence.
2. WHEN a follow-up is completed, THE Diagnostic_Assistant SHALL publish a `FollowUpCompleted` event to EventBridge containing: sessionId, customerId, correlationId, timestamp, question, response, revisedReport (if any), and messageSequence.
3. IF EventBridge is unavailable or returns failed entries, THEN THE Diagnostic_Assistant SHALL fall back to a synchronous DynamoDB write (PK `SESSION#<id>` / SK `EVENT#<type>#<timestamp>`) to ensure no interaction data is lost.
4. IF both EventBridge and the DynamoDB fallback fail, THEN THE Diagnostic_Assistant SHALL log the failure at CRITICAL level but SHALL NOT block the customer response.
5. THE Storage_Handler SHALL process SQS events from EventBridge with idempotency (conditional writes using message_id) and support partial batch failure reporting.

### Requirement 8: Authentication & Authorization

**User Story:** As a system operator, I want all API endpoints secured with Cognito JWT authentication, so that only authorized customers can access diagnostic services and their own data.

#### Acceptance Criteria

1. THE Diagnostic_Assistant SHALL require a valid Cognito JWT token (validated by API Gateway Cognito Authorizer) on all API endpoints.
2. THE Diagnostic_Assistant SHALL extract the `customer_id` from the JWT `sub` claim in the API Gateway request context authorizer claims.
3. IF the JWT token is missing or invalid, THEN THE Diagnostic_Assistant SHALL return a 401 status code with error code `UNAUTHORIZED` or `MISSING_AUTHORIZER_CONTEXT`.
4. THE Diagnostic_Assistant SHALL scope all data access to the authenticated Customer's own sessions. No Customer SHALL be able to access, modify, or query another Customer's sessions.
5. THE Diagnostic_Assistant SHALL include correlation IDs (from `X-Correlation-Id` header or auto-generated UUID) in all log entries and response headers for end-to-end request tracing.
