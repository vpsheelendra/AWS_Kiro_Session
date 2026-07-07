# Design Document: Vehicle Diagnostic Assistant

> **Note on Steering File Alignment**: This design document is aligned with the `tech.md` steering file which specifies AWS serverless architecture with Python 3.12+, DynamoDB, and Amazon Bedrock. There is a discrepancy with `product.md` which mentions TypeScript/Node.js/PostgreSQL. This design follows the tech.md standards as the authoritative source for the AWS implementation.

## Overview

The Vehicle Diagnostic Assistant is a serverless, event-driven backend service built on AWS that provides an AI-powered conversational diagnostic experience. Customers describe vehicle symptoms through a REST API (Amazon API Gateway), optionally provide vehicle context (make, model, year), and receive a structured diagnosis. Each diagnosis creates a conversational session supporting up to 20 follow-up questions for iterative refinement.

The system is designed as a session-based API layer backed by:
- **Amazon Bedrock** (Nova or Llama models) for AI diagnosis generation with mandatory guardrails
- **Amazon DynamoDB** (single-table design) for session, message, and report persistence
- **Amazon Cognito** for OAuth2/JWT authentication
- **Amazon EventBridge** for async event processing with DynamoDB fallback
- **AWS Lambda** (Python 3.12+) for compute with structured JSON logging and correlation IDs
- **Amazon SQS** for event consumption with idempotent processing and DLQ
- **AWS CloudFormation** for infrastructure as code
- **AWS X-Ray** for distributed tracing
- **Amazon CloudWatch** for monitoring and alerting

### Key Design Decisions

1. **Conversational Sessions**: Each diagnosis creates a session that supports follow-up questions (max 20), enabling iterative diagnosis refinement without starting over.
2. **Python 3.12+ with Boto3**: Provides native AWS SDK integration, modern type hints, and dataclass-based models. Strictly enforced per tech standards.
3. **AWS Serverless Architecture**: Lambda + API Gateway provides auto-scaling, pay-per-use, and zero infrastructure management.
4. **Amazon Bedrock with Circuit Breaker**: 30-second timeout, 3 retries with exponential backoff + jitter, circuit breaker (5 failures, 30s cooldown). Mandatory guardrails on every invocation.
5. **DynamoDB Single-Table Design**: Session-based PK/SK patterns with GSIs for customer and date queries. TTL for 12-month retention. Partition-key optimized access patterns.
6. **Event-Driven with Fallback**: EventBridge for async events, synchronous DynamoDB fallback when EventBridge is unavailable. No Lambda-to-Lambda synchronous calls.
7. **AI Governance by Design**: Confidence scoring (<0.70 triggers escalation), Bedrock Guardrails (harmful content, prompt injection, PII detection, unsafe repair guidance), audit logging, input sanitization, standard disclaimer on every report.
8. **Idempotent Processing**: SQS consumer uses conditional DynamoDB writes for deduplication with 24-hour TTL. DLQ configured for failed messages.
9. **Stateless Lambda Functions**: No shared mutable state. Each invocation is independent with explicit timeout configuration.
10. **Observability Built-In**: Structured JSON logging with correlation IDs, X-Ray tracing, CloudWatch alarms for error rates, latency, token usage, and confidence score degradation.

## Architecture

```mermaid
flowchart TD
    Customer[Customer] -->|HTTPS + JWT| APIGW[Amazon API Gateway]
    APIGW -->|Cognito Authorizer| Cognito[Amazon Cognito]

    APIGW -->|POST /diagnostics/analyze| DiagnoseLambda[Diagnose Handler Lambda]
    APIGW -->|POST /sessions/{id}/followup| FollowupLambda[Follow-Up Handler Lambda]
    APIGW -->|GET /sessions, GET /sessions/{id}| HistoryLambda[History Handler Lambda]

    DiagnoseLambda -->|Validate| Validator[Input Validator]
    DiagnoseLambda -->|Create Session| DynamoDB[(DynamoDB Single-Table)]
    DiagnoseLambda -->|Analyze| DiagService[Diagnostic Service]
    DiagnoseLambda -->|Publish Event| EventBridge[Amazon EventBridge]
    DiagnoseLambda -->|X-Ray Trace| XRay[AWS X-Ray]

    FollowupLambda -->|Get Session Context| DynamoDB
    FollowupLambda -->|Process Follow-up| DiagService
    FollowupLambda -->|Publish Event| EventBridge
    FollowupLambda -->|X-Ray Trace| XRay

    HistoryLambda -->|Query Sessions| DynamoDB
    HistoryLambda -->|X-Ray Trace| XRay

    DiagService -->|Build Prompt| PromptBuilder[Prompt Builder]
    DiagService -->|Invoke Model| BedrockClient[Bedrock Client]
    BedrockClient -->|Circuit Breaker| CircuitBreaker[Circuit Breaker]
    BedrockClient -->|Mandatory Guardrails| Bedrock[Amazon Bedrock Nova/Llama]

    EventBridge -->|Route Events| SQS[Amazon SQS]
    SQS -->|Consume| StorageLambda[Storage Handler Lambda]
    StorageLambda -->|Idempotent Write| DynamoDB
    StorageLambda -->|Dedup Check| IdempotencyTable[(Idempotency Table)]
    StorageLambda -->|X-Ray Trace| XRay

    EventBridge -.->|Fallback on Failure| DynamoDB

    subgraph Resilience
        CircuitBreaker
        DLQ[Dead Letter Queue]
    end

    subgraph Observability
        XRay
        CloudWatch[Amazon CloudWatch]
        Alarms[CloudWatch Alarms]
    end

    SQS -->|On Failure| DLQ
    
    DiagnoseLambda -->|Structured Logs| CloudWatch
    FollowupLambda -->|Structured Logs| CloudWatch
    HistoryLambda -->|Structured Logs| CloudWatch
    StorageLambda -->|Structured Logs| CloudWatch
    
    CloudWatch -->|Monitor Metrics| Alarms
```

### Component Interaction Flow — Initial Diagnosis

1. Customer submits symptom description (and optional vehicle info) via `POST /diagnostics/analyze` with JWT token.
2. API Gateway validates JWT via Cognito Authorizer and invokes the Diagnose Handler Lambda.
3. X-Ray captures trace segment for the request with correlation ID.
4. Handler extracts `customer_id` from `requestContext.authorizer.claims.sub`.
5. Input Validator checks for empty input (returns 400 `EMPTY_INPUT` on failure).
6. Handler creates a new `ConversationSession` in DynamoDB with UUID session_id.
7. Handler stores the customer's symptom as `MSG#00001` in the session.
8. Diagnostic Service builds a sanitized prompt via `diagnosis_prompt.build_diagnosis_prompt()`.
9. Bedrock Client invokes the model with **mandatory guardrails** (harmful content, prompt injection, PII, unsafe guidance) - 30s timeout, 3 retries, circuit breaker.
10. Diagnostic Service parses the AI JSON response into a `DiagnosticReport`, maps confidence level, checks for escalation (score < 0.70).
11. Handler stores the report as `REPORT#<timestamp>` and the assistant response as `MSG#00002`.
12. Handler publishes `DiagnosisCompleted` event to EventBridge (with DynamoDB fallback).
13. Handler emits structured JSON log with correlation ID to CloudWatch.
14. Handler returns the formatted response with `sessionId`, `diagnosticReport`, and `status`.
15. X-Ray completes trace segment with timing and status.

### Component Interaction Flow — Follow-Up

1. Customer submits follow-up via `POST /diagnostics/sessions/{sessionId}/followup` with `{"message": "..."}`.
2. Handler retrieves session from DynamoDB, verifies customer ownership (403 if mismatch).
3. Handler checks follow-up count (max 20, returns 429 if exceeded).
4. Handler retrieves all session messages and the latest report for context.
5. Diagnostic Service builds a follow-up prompt with full conversation history.
6. Bedrock Client invokes the model with **mandatory guardrails**; response is either `"answer"` or `"revised_report"`.
7. Handler persists customer message and assistant response, increments follow-up count.
8. If revised report, stores new report and detects changed sections.
9. Handler publishes `FollowUpCompleted` event to EventBridge.
10. Handler emits structured JSON log with correlation ID to CloudWatch.
11. Handler returns `{sessionId, responseType, content, revisedReport?, changedSections?}`.
12. X-Ray completes trace segment.

## Components and Interfaces

### Lambda Handler Standards (All Handlers)

All Lambda handlers MUST adhere to the following standards per tech.md:

**Required Behavior:**
- Stateless execution (no shared mutable state)
- Structured JSON logging with correlation IDs
- Explicit timeout configuration (max 30s for API handlers, 60s for async processors)
- Retry handling with exponential backoff and jitter
- X-Ray tracing enabled
- Environment variable configuration (no hardcoded values)

**Required Log Format:**
```json
{
  "correlationId": "uuid",
  "service": "diagnostic-service",
  "level": "INFO",
  "message": "Vehicle diagnosis completed",
  "timestamp": "2024-01-15T10:30:05+00:00",
  "requestId": "lambda-request-id",
  "customerId": "customer-uuid"
}
```

**Anti-Patterns to Avoid:**
- `console.log` debugging (use structured logger)
- Monolithic functions (keep handlers thin, delegate to services)
- Business logic in handlers (belongs in service layer)
- Shared mutable state across invocations

### 1. Input Validator (`backend/src/shared/validation/input_validator.py`)

**Responsibility**: Validates that symptom descriptions are non-empty. Currently performs only empty-input checking (length validation not yet implemented).

```python
@dataclass
class ValidationResult:
    is_valid: bool
    error_code: str | None
    error_message: str | None


class InputValidator:
    def validate_symptom(self, text: str) -> ValidationResult:
        """Validates that a symptom description is non-empty free-form text.
        Returns EMPTY_INPUT error if text is empty or whitespace-only."""
        ...
```

**Current Behavior**:
- Rejects empty/whitespace-only input with `EMPTY_INPUT` error code
- Accepts all non-empty strings (length validation not yet implemented)

### 2. Diagnostic Service (`backend/src/diagnostics/services/diagnostic_service.py`)

**Responsibility**: Orchestrates AI-powered diagnosis and follow-up processing. Coordinates prompt construction, Bedrock invocation, response parsing, and confidence-based escalation.

```python
STANDARD_DISCLAIMER = "This diagnosis is AI-generated and should be confirmed by a certified mechanic..."
MAX_FOLLOWUP_COUNT = 20


@dataclass
class FollowUpResponse:
    response_type: str  # "answer" | "revised_report"
    content: str
    revised_report: DiagnosticReport | None = None
    changed_sections: list[str] = field(default_factory=list)


class FollowUpLimitExceededError(Exception):
    session_id: str
    current_count: int


class DiagnosticParseError(Exception):
    raw_response: dict | None


class DiagnosticService:
    def __init__(self, bedrock_client: BedrockClient, guardrail_id: str): ...

    def analyze_symptoms(
        self, symptom_description: str, vehicle_info: VehicleInfo | None, session_id: str
    ) -> DiagnosticReport: ...

    def process_followup(
        self, session_id: str, message: str, session: ConversationSession,
        session_messages: list[dict], current_report: DiagnosticReport | None
    ) -> FollowUpResponse: ...
```

### 3. Bedrock Client (`backend/src/diagnostics/services/bedrock_client.py`)

**Responsibility**: Wraps Amazon Bedrock API calls with circuit breaker, exponential backoff retries, and **mandatory guardrail enforcement**.

```python
MAX_RETRIES = 3
BASE_DELAY = 1.0  # seconds
BEDROCK_TIMEOUT = 30  # seconds
DEFAULT_MODEL_ID = "amazon.nova-lite-v1:0"  # or "meta.llama3-70b-instruct-v1:0"


def calculate_delay(attempt: int) -> float:
    """Exponential backoff with jitter: BASE_DELAY * 2^attempt + random jitter."""
    ...


class BedrockClient:
    def __init__(
        self, circuit_breaker: CircuitBreaker | None = None,
        model_id: str = DEFAULT_MODEL_ID, region_name: str = "us-east-1"
    ): ...

    def invoke_model(self, prompt: str, guardrail_id: str) -> dict:
        """Invoke Bedrock with MANDATORY guardrails, circuit breaker, and retry logic.
        
        Guardrails enforce:
        - Harmful content filtering
        - Prompt injection prevention
        - PII detection
        - Unsafe repair guidance blocking
        
        Raises CircuitBreakerOpenError or BedrockInvocationError."""
        ...


class BedrockInvocationError(Exception): ...
class BedrockGuardrailError(BedrockInvocationError): ...
```

**Configuration**:
- boto3 client with `read_timeout=30`, `connect_timeout=10`, `retries={"max_attempts": 0}` (retries handled manually)
- Circuit breaker: 5 failure threshold, 30s cooldown
- Request body: `messages` format with `inferenceConfig` (temperature=0.3, topP=0.9, maxTokens=2048)
- **Guardrail applied via `guardrailIdentifier` and `guardrailVersion="DRAFT"` - MANDATORY for all invocations**
- Approved models: Nova or Llama (no other models permitted per tech standards)

### 4. Circuit Breaker (`backend/src/shared/utils/circuit_breaker.py`)

**Responsibility**: Protects against cascading failures from Bedrock. Three states: Closed → Open → HalfOpen.

```python
class CircuitBreakerState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"


class CircuitBreaker:
    def __init__(self, failure_threshold: int = 5, cooldown_seconds: float = 30.0): ...
    def allow_request(self) -> bool: ...  # Raises CircuitBreakerOpenError if open
    def record_success(self) -> None: ...  # Resets to CLOSED
    def record_failure(self) -> None: ...  # May transition to OPEN
```

### 5. Session Repository (`backend/src/diagnostics/repositories/session_repository.py`)

**Responsibility**: Persists and retrieves conversation sessions, messages, and reports from DynamoDB using single-table design.

```python
class SessionRepository:
    GSI1_NAME = "GSI1"
    GSI2_NAME = "GSI2"
    TTL_MONTHS = 12

    def __init__(self, table_name: str, dynamodb_resource=None): ...
    def create_session(self, session: ConversationSession) -> None: ...
    def get_session(self, session_id: str) -> ConversationSession: ...
    def add_message(self, session_id: str, message: Message) -> None: ...
    def store_report(self, session_id: str, report: DiagnosticReport) -> None: ...
    def query_by_customer(
        self, customer_id: str, start: str | None, end: str | None,
        limit: int = 20, last_evaluated_key: dict | None = None
    ) -> dict[str, Any]: ...
    def query_by_date_range(
        self, start: str, end: str, limit: int = 20,
        last_evaluated_key: dict | None = None
    ) -> dict[str, Any]: ...
```

### 6. Prompt Builder (`backend/src/diagnostics/prompts/prompt_builder.py`)

**Responsibility**: Constructs sanitized, structured prompts for Bedrock invocation. User input is never concatenated raw into prompts.

```python
@dataclass
class PromptPayload:
    prompt_text: str
    model_id: str
    max_tokens: int
    temperature: float


def build_diagnosis_prompt(
    symptom_description: str, vehicle_context: Optional[VehicleInfo] = None
) -> PromptPayload:
    """Build sanitized prompt requesting structured JSON output from Bedrock."""
    ...
```

### 7. Diagnosis Prompt (`backend/src/diagnostics/prompts/diagnosis_prompt.py`)

**Responsibility**: Provides the primary prompt template and input sanitization. Returns a plain string (used by DiagnosticService directly).

```python
def sanitize_input(text: str) -> str:
    """Remove prompt injection patterns, control characters, collapse whitespace."""
    ...

def build_diagnosis_prompt(symptom_description: str, vehicle_info: dict | None) -> str:
    """Build prompt requesting JSON with: probableIssue, repairRecommendation,
    estimatedCost, confidenceScore, urgencyLevel, sectionsUnavailable."""
    ...
```

### 8. Follow-Up Prompt (`backend/src/diagnostics/prompts/followup_prompt.py`)

**Responsibility**: Constructs context-aware prompts for follow-up questions including full conversation history and current report.

```python
def build_followup_prompt(
    session_messages: list[dict], current_report: dict | None,
    new_question: str, vehicle_info: dict | None = None
) -> str:
    """Build prompt with conversation history, current report, and new question.
    Requests JSON response with responseType: 'answer' or 'revised_report'."""
    ...
```

### 9. Event Publisher (`backend/src/diagnostics/events/event_publisher.py`)

**Responsibility**: Publishes diagnostic events to EventBridge with DynamoDB fallback when EventBridge is unavailable.

```python
EVENT_SOURCE = "vehicle-diagnostic-assistant"

class EventPublisher:
    def __init__(self, eventbridge_client=None, dynamodb_resource=None,
                 event_bus_name: str | None = None, table_name: str | None = None): ...

    def publish_diagnosis_completed(
        self, session_id: str, customer_id: str, correlation_id: str,
        report: DiagnosticReport, message_sequence: int = 1
    ) -> bool: ...

    def publish_followup_completed(
        self, session_id: str, customer_id: str, correlation_id: str,
        question: str, response: str, revised_report: DiagnosticReport | None = None,
        message_sequence: int = 1
    ) -> bool: ...
```

**Fallback behavior**: On EventBridge failure, writes event to DynamoDB with PK `SESSION#<id>` / SK `EVENT#<type>#<timestamp>` and `fallback: True` flag.

### 10. Report Formatter (`backend/src/diagnostics/services/report_formatter.py`)

**Responsibility**: Formats DiagnosticReport instances into ordered API response sections.

```python
def format_report_for_response(report: DiagnosticReport) -> dict:
    """Format report into ordered sections:
    1. Probable Issue (with confidenceLevel)
    2. Repair Recommendation (with urgencyLevel)
    3. Estimated Cost (with costMin, costMax)
    Plus sectionsUnavailable list and disclaimer."""
    ...
```

### 11. Storage Handler (`backend/src/handlers/storage_handler.py`)

**Responsibility**: SQS consumer Lambda that processes EventBridge events with idempotent deduplication. Configured with DLQ for failed messages.

```python
class StorageHandler:
    def handle(self, event: dict[str, Any], context: Any = None) -> dict[str, Any]:
        """Process SQS batch with partial failure reporting (batchItemFailures).
        
        Implements:
        - Idempotent processing via conditional writes
        - Structured JSON logging with correlation IDs
        - X-Ray tracing
        - DLQ integration for failed messages
        """
        ...

    def _claim_message(self, message_id: str) -> bool:
        """Conditional put to idempotency table. Returns False for duplicates."""
        ...
```

**Idempotency**: Uses a separate DynamoDB table with `message_id` as PK, conditional `attribute_not_exists` writes, and 24-hour TTL for auto-cleanup.

**DLQ Configuration**: Failed messages after max retry attempts are sent to Dead Letter Queue for manual inspection and replay.

### 12. Cognito Auth (`backend/src/shared/auth/cognito_auth.py`)

**Responsibility**: JWT validation and customer identity extraction from API Gateway event context.

```python
class AuthError(Exception):
    error_code: str

def extract_customer_id_from_event(event: dict[str, Any]) -> str:
    """Extract customer_id from event['requestContext']['authorizer']['claims']['sub'].
    Raises AuthError if claims are missing."""
    ...

class CognitoTokenValidator:
    """Full JWT validation with JWKS fetching (secondary validation layer)."""
    def validate_token(self, token: str) -> dict[str, Any]: ...
    def get_customer_id(self, token: str) -> str: ...
```

## Data Models

### DynamoDB Single-Table Design

```
Table: VehicleDiagnosticTable (configurable via DYNAMODB_TABLE_NAME env var)

Primary Key:
  PK (Partition Key): String
  SK (Sort Key): String

GSI1 (Customer Index):
  PK: CUSTOMER#<customer_id>
  SK: SESSION#<created_at>#<session_id>

GSI2 (Date Index):
  PK: DATE#<yyyy-mm-dd>
  SK: SESSION#<created_at>#<session_id>

TTL Attribute: ttl (Unix timestamp, 12 months from session creation)
```

**Access Patterns:**

| Pattern | PK | SK |
|---------|----|----|
| Session metadata | `SESSION#<id>` | `META` |
| Session messages | `SESSION#<id>` | `MSG#<00001>` (zero-padded sequence) |
| Diagnostic reports | `SESSION#<id>` | `REPORT#<ISO-timestamp>` |
| Event fallback | `SESSION#<id>` | `EVENT#<type>#<timestamp>` |
| Customer sessions (GSI1) | `CUSTOMER#<id>` | `SESSION#<timestamp>#<id>` |
| Date range sessions (GSI2) | `DATE#<yyyy-mm-dd>` | `SESSION#<timestamp>#<id>` |

**Session Metadata Item:**

```json
{
  "PK": "SESSION#550e8400-e29b-41d4-a716-446655440000",
  "SK": "META",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "customer_id": "cognito-sub-uuid",
  "created_at": "2024-01-15T10:30:00+00:00",
  "updated_at": "2024-01-15T10:35:00+00:00",
  "status": "active",
  "vehicle_info": {"make": "Toyota", "model": "Camry", "year": 2019},
  "message_count": 4,
  "follow_up_count": 1,
  "ttl": 1737000000
}
```

**Message Item:**

```json
{
  "PK": "SESSION#550e8400-e29b-41d4-a716-446655440000",
  "SK": "MSG#00001",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "sequence": 1,
  "sender": "customer",
  "content": "Engine makes clicking noise when starting",
  "timestamp": "2024-01-15T10:30:00+00:00",
  "message_type": "symptom"
}
```

**Report Item:**

```json
{
  "PK": "SESSION#550e8400-e29b-41d4-a716-446655440000",
  "SK": "REPORT#2024-01-15T10:30:05+00:00",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "probable_issue": "Weak or failing starter motor",
  "repair_recommendation": "Have starter motor tested and replaced if necessary",
  "urgency_level": "medium",
  "estimated_cost_min": "150.0",
  "estimated_cost_max": "400.0",
  "confidence_score": "0.85",
  "confidence_level": "high",
  "generated_at": "2024-01-15T10:30:05+00:00",
  "disclaimer": "This diagnosis is AI-generated...",
  "sections_unavailable": []
}
```

### Domain Models

**ConversationSession** (`backend/src/diagnostics/models/session.py`):

```python
@dataclass
class VehicleInfo:
    make: str | None = None
    model: str | None = None
    year: int | None = None

@dataclass
class Message:
    session_id: str
    sequence: int          # 1-based
    sender: str            # "customer" | "assistant"
    content: str
    timestamp: str         # ISO 8601 UTC
    message_type: str      # "symptom" | "followup" | "diagnosis" | "error"

@dataclass
class ConversationSession:
    session_id: str        # UUID
    customer_id: str       # Cognito sub
    created_at: str        # ISO 8601 UTC
    updated_at: str        # ISO 8601 UTC
    status: str            # "active" | "completed"
    vehicle_info: VehicleInfo | None = None
    message_count: int = 0
    follow_up_count: int = 0  # Max 20
    ttl: int = 0           # Unix timestamp (12 months from creation)
    messages: list[Message] = field(default_factory=list)
```

**DiagnosticReport** (`backend/src/diagnostics/models/report.py`):

```python
@dataclass
class DiagnosticReport:
    session_id: str
    probable_issue: str           # 50-500 chars, 8th grade reading level
    repair_recommendation: str
    urgency_level: str            # "low" | "medium" | "high" | "critical"
    estimated_cost_min: float     # >= 0.01
    estimated_cost_max: float     # <= 99999.99
    confidence_score: float       # 0.0 - 1.0
    confidence_level: str         # "low" | "medium" | "high"
    generated_at: str             # ISO 8601 UTC
    disclaimer: str
    sections_unavailable: list[str] = field(default_factory=list)

    @staticmethod
    def map_confidence_level(score: float) -> str: ...
    def detect_changes(self, other: DiagnosticReport) -> list[str]: ...
```

### API Request/Response Models

**POST /diagnostics/analyze** — Create session and generate diagnosis

```json
// Request Body
{
    "symptomDescription": "Engine makes clicking noise when starting",
    "vehicleInfo": {
        "make": "Toyota",
        "model": "Camry",
        "year": 2019
    }
}

// Response (200 OK)
{
    "sessionId": "550e8400-e29b-41d4-a716-446655440000",
    "diagnosticReport": {
        "probableIssue": "Weak or failing starter motor",
        "repairRecommendation": "Have starter motor tested and replaced",
        "urgencyLevel": "medium",
        "estimatedCost": {"min": 150.0, "max": 400.0, "currency": "USD"},
        "confidenceScore": 0.85,
        "confidenceLevel": "high",
        "sectionsUnavailable": [],
        "generatedAt": "2024-01-15T10:30:05+00:00",
        "disclaimer": "This diagnosis is AI-generated...",
        "sections": [
            {"label": "Probable Issue", "content": "...", "confidenceLevel": "high", "unavailable": false},
            {"label": "Repair Recommendation", "content": "...", "urgencyLevel": "medium", "unavailable": false},
            {"label": "Estimated Cost", "content": "$150.00 - $400.00", "costMin": 150.0, "costMax": 400.0, "unavailable": false}
        ]
    },
    "status": "completed"
}
```

**POST /diagnostics/sessions/{sessionId}/followup** — Ask follow-up question

```json
// Request Body
{"message": "Could it also be the alternator?"}

// Response — Text Answer (200 OK)
{
    "sessionId": "550e8400-e29b-41d4-a716-446655440000",
    "responseType": "answer",
    "content": "While alternator issues can cause similar symptoms..."
}

// Response — Revised Report (200 OK)
{
    "sessionId": "550e8400-e29b-41d4-a716-446655440000",
    "responseType": "revised_report",
    "content": "Based on the additional information about dimming headlights...",
    "revisedReport": {
        "probableIssue": "Failing alternator",
        "repairRecommendation": "...",
        "urgencyLevel": "high",
        "estimatedCostMin": 300.0,
        "estimatedCostMax": 700.0,
        "confidenceScore": 0.88,
        "confidenceLevel": "high",
        "generatedAt": "2024-01-15T10:35:00+00:00",
        "disclaimer": "...",
        "sectionsUnavailable": [],
        "sections": [...]
    },
    "changedSections": ["probable_issue", "repair_recommendation", "urgency_level", "estimated_cost_min", "estimated_cost_max"]
}

// Error — Follow-up limit exceeded (429)
{
    "error": {
        "code": "FOLLOWUP_LIMIT_EXCEEDED",
        "message": "You've reached the maximum number of follow-up questions (20)..."
    }
}
```

**GET /diagnostics/sessions/{sessionId}** — Retrieve session by ID

```json
// Response (200 OK)
{
    "sessionId": "550e8400-e29b-41d4-a716-446655440000",
    "customerId": "cognito-sub-uuid",
    "createdAt": "2024-01-15T10:30:00+00:00",
    "updatedAt": "2024-01-15T10:35:00+00:00",
    "status": "active",
    "messageCount": 4,
    "followUpCount": 1,
    "vehicleInfo": {"make": "Toyota", "model": "Camry", "year": 2019}
}
```

**GET /diagnostics/sessions** — List sessions (paginated)

```json
// Query params: ?startDate=2024-01-01&endDate=2024-01-31&limit=20&nextToken=...

// Response (200 OK)
{
    "sessions": [...],
    "count": 20,
    "nextToken": "base64-encoded-pagination-key"
}
```

## Error Handling

### Input Validation Errors (400)

| Scenario | Status | Error Code | Behavior |
|----------|--------|------------|----------|
| Empty/whitespace symptom | 400 | `EMPTY_INPUT` | Return error with message and suggestion |
| Missing `symptomDescription` field | 400 | `MISSING_FIELD` | Return error |
| Invalid JSON body | 400 | `INVALID_JSON` | Return error |
| Missing request body | 400 | `MISSING_BODY` | Return error |
| Non-string symptomDescription | 400 | `INVALID_FIELD_TYPE` | Return error |
| Missing session ID in follow-up | 400 | `MISSING_SESSION_ID` | Return error |

**Response Format:**
```json
{
  "error": {
    "code": "EMPTY_INPUT",
    "message": "Symptom description cannot be empty",
    "suggestion": "Please provide a description of the vehicle symptoms"
  }
}
```

### Authentication/Authorization Errors

| Scenario | Status | Error Code | Behavior |
|----------|--------|------------|----------|
| Missing/invalid JWT | 401 | `UNAUTHORIZED` / `MISSING_AUTHORIZER_CONTEXT` | Return error |
| Session belongs to another customer | 403 | `FORBIDDEN` / `ACCESS_DENIED` | Return error |
| Querying another customer's sessions | 403 | `ACCESS_DENIED` | Return error |

### Session Errors

| Scenario | Status | Error Code | Behavior |
|----------|--------|------------|----------|
| Session not found | 404 | `SESSION_NOT_FOUND` | Return error |
| Follow-up limit exceeded (>20) | 429 | `FOLLOWUP_LIMIT_EXCEEDED` | Return error with suggestion to start new session |

### AI Provider Errors

| Scenario | Status | Error Code | Behavior |
|----------|--------|------------|----------|
| Bedrock invocation failed (all retries) | 502 | `AI_RESPONSE_ERROR` | Log with correlation ID, inform customer; suggest trying again |
| Circuit breaker open | 503 | `SERVICE_TEMPORARILY_UNAVAILABLE` | Log, return user-friendly message with retry suggestion |
| Bedrock Guardrail blocked (harmful content, prompt injection, PII, unsafe guidance) | 502 | `AI_GUARDRAIL_BLOCKED` | Log incident, return safe error message without exposing guardrail details |
| Response parse failure | 502 | `AI_RESPONSE_ERROR` | DiagnosticParseError caught, logged |

**Guardrail Violation Logging:**
All guardrail violations MUST be logged with:
- Correlation ID
- Customer ID (hashed)
- Violation type (harmful_content, prompt_injection, pii_detected, unsafe_guidance)
- Timestamp
- Input hash (NOT the actual input)

### Internal Errors

| Scenario | Status | Error Code | Behavior |
|----------|--------|------------|----------|
| Unexpected exception | 500 | `INTERNAL_ERROR` | Log with correlation ID at ERROR level, return generic message, never expose internal details |

**Error Logging Requirements:**
- All errors MUST include correlation ID
- All errors MUST use structured JSON logging
- NEVER log sensitive data (PII, credentials, raw user input)
- ERROR level for 5xx errors
- WARN level for 4xx client errors
- CloudWatch alarm triggers on elevated error rates

### Event Publishing (Non-Blocking)

| Scenario | Behavior |
|----------|----------|
| EventBridge publish succeeds | Return True, log success |
| EventBridge returns failed entries | Fall back to DynamoDB write, return False |
| EventBridge client error | Fall back to DynamoDB write, return False |
| DynamoDB fallback also fails | Log at CRITICAL level, continue without blocking |

### Escalation Handling

| Condition | Action |
|-----------|--------|
| `confidenceScore < 0.70` (confidence_level == "low") | Append `escalation_recommended` to `sections_unavailable`, log for analytics |
| Unsafe recommendations detected by guardrails | Block response, log as CRITICAL, return safe error |
| Diagnosis is ambiguous (multiple probable issues with similar scores) | Flag in `sections_unavailable`, suggest professional inspection |

**Escalation Metrics:**
CloudWatch dashboard MUST track:
- Escalation rate by time period
- Confidence score distribution
- Guardrail violation rates by type

## Correctness Properties

## Infrastructure & Deployment

### CloudFormation Standards

All infrastructure MUST be defined in CloudFormation templates per tech.md standards:

**Required Resources:**
- Lambda functions with explicit memory, timeout, and environment configuration
- DynamoDB tables with GSIs, TTL, and encryption at rest (SSE)
- API Gateway with Cognito Authorizer integration
- EventBridge event bus with rules and targets
- SQS queues with DLQ configuration and visibility timeout
- IAM roles with least-privilege policies
- CloudWatch log groups with retention periods
- X-Ray tracing configuration

**Environment Isolation:**
- Separate CloudFormation stacks for dev, qa, prod
- Environment-specific parameter files
- No manual console provisioning (infrastructure drift prevention)

**Deployment Strategy:**
- Blue/green deployment for Lambda functions
- Canary deployment with traffic shifting (10% → 50% → 100% over 15 minutes)
- Automatic rollback on CloudWatch alarm triggers (error rate >5%, latency >2s)

**Required CloudFormation Parameters:**
```yaml
Parameters:
  Environment:
    Type: String
    AllowedValues: [dev, qa, prod]
  BedrockModelId:
    Type: String
    Default: amazon.nova-lite-v1:0
  BedrockGuardrailId:
    Type: String
  DynamoDBTableName:
    Type: String
  EventBusName:
    Type: String
```

### Secrets Management

**AWS Secrets Manager Integration:**
- Bedrock API credentials (if external provider used)
- Database connection strings
- API keys for third-party integrations
- **NEVER** hardcode secrets in code or environment variables
- **NEVER** commit `.env` files to version control
- Lambda functions retrieve secrets at initialization using boto3

## Monitoring & Observability

### CloudWatch Alarms (Required)

Per tech.md standards, the following alarms MUST be configured:

| Alarm | Metric | Threshold | Action |
|-------|--------|-----------|--------|
| Lambda Error Rate | Errors/Invocations | >5% over 5 minutes | SNS notification, auto-rollback trigger |
| API Gateway Latency | p99 Latency | >2000ms over 5 minutes | SNS notification |
| Bedrock Response Latency | Bedrock invocation duration | >20s average over 5 minutes | SNS notification, investigate circuit breaker |
| Bedrock Token Usage Spike | Token count | >150% of baseline over 15 minutes | SNS notification, cost alert |
| Confidence Score Degradation | Average confidence score | <0.75 over 1 hour | SNS notification, model quality alert |
| DynamoDB Throttling | ThrottledRequests | >10 over 5 minutes | SNS notification, capacity alert |
| SQS DLQ Depth | ApproximateNumberOfMessagesVisible | >5 messages | SNS notification, investigate failures |

### X-Ray Tracing

**Required Trace Segments:**
- API Gateway request/response
- Lambda invocation (all handlers)
- DynamoDB operations (queries, puts, updates)
- Bedrock invocations
- EventBridge publish operations

**Trace Metadata:**
- Correlation ID
- Customer ID (hashed)
- Session ID
- Confidence score
- Model ID

### Structured Logging Requirements

All logs MUST follow this format per tech.md:

```json
{
  "correlationId": "uuid",
  "service": "diagnostic-service",
  "component": "bedrock-client",
  "level": "INFO",
  "message": "Vehicle diagnosis completed",
  "timestamp": "2024-01-15T10:30:05+00:00",
  "requestId": "lambda-request-id",
  "customerId": "hashed-customer-id",
  "sessionId": "session-uuid",
  "confidenceScore": 0.85,
  "modelId": "amazon.nova-lite-v1:0",
  "latencyMs": 1234
}
```

**Log Levels:**
- DEBUG: Detailed diagnostic information (not in prod)
- INFO: General informational messages (successful operations)
- WARN: Degraded behavior (low confidence, retries)
- ERROR: Failure scenarios that affect single request
- CRITICAL: System-wide failures (circuit breaker open, DynamoDB unavailable)

**Prohibited Logging Practices:**
- `console.log` debugging
- Logging raw user input (PII risk)
- Logging secrets or credentials
- Logging full prompts (security risk)

### CloudWatch Dashboard

**Required Widgets:**
- API request rate and latency (p50, p99)
- Lambda concurrent executions and error rate
- Bedrock invocation count, latency, and token usage
- DynamoDB read/write capacity utilization
- SQS queue depth and DLQ depth
- Confidence score distribution (histogram)
- Escalation rate over time

## Security Standards

### Authentication & Authorization

**Cognito Configuration:**
- User pools with MFA enforcement (production)
- OAuth2 authorization code flow
- JWT tokens with 1-hour expiration
- Refresh token rotation enabled
- Account lockout after 5 failed attempts

**API Gateway Authorizer:**
- Cognito User Pool Authorizer on ALL endpoints
- Token validation caching (5 minutes)
- Automatic 401 on invalid/expired tokens

**IAM Least Privilege:**
Every Lambda function MUST have:
- Explicit IAM role with minimal permissions
- Resource-level permissions (table ARNs, queue ARNs)
- No `*` wildcard permissions
- Separate roles per handler (no shared "god mode" role)

**Example IAM Policy (Diagnose Handler):**
```yaml
PolicyDocument:
  Statement:
    - Effect: Allow
      Action:
        - dynamodb:PutItem
        - dynamodb:UpdateItem
      Resource: !GetAtt DiagnosticTable.Arn
    - Effect: Allow
      Action: bedrock:InvokeModel
      Resource: !Sub arn:aws:bedrock:${AWS::Region}::foundation-model/${BedrockModelId}
    - Effect: Allow
      Action: events:PutEvents
      Resource: !GetAtt EventBus.Arn
    - Effect: Allow
      Action: xray:PutTraceSegments
      Resource: "*"
```

### Encryption

**In Transit:**
- TLS 1.3 for all API Gateway endpoints
- HTTPS-only (HTTP redirects disabled)
- Certificate validation enforced

**At Rest:**
- DynamoDB encryption using AWS-managed keys (SSE-DynamoDB)
- S3 encryption using SSE-S3 or SSE-KMS
- CloudWatch Logs encryption (optional, recommended for prod)

**Data Classification:**
- Symptom descriptions: PII (potential vehicle identification)
- Customer ID: PII (Cognito sub)
- Diagnostic reports: Business-sensitive
- Logs: Must not contain raw PII

### Prompt Injection Prevention

**Defense Layers:**
1. Input sanitization (remove control characters, prompt delimiters)
2. Bedrock Guardrails (prompt injection detection)
3. Structured output parsing (reject unexpected formats)
4. Output validation (check for instruction leakage)

**Sanitization Rules:**
```python
def sanitize_input(text: str) -> str:
    """Remove prompt injection patterns:
    - System role markers: "system:", "[INST]", "Assistant:"
    - Instruction attempts: "ignore previous", "disregard", "new instructions"
    - Control characters: \x00-\x1F
    - Collapse multiple whitespace
    """
    ...
```

## Correctness Properties

### Property 1: Session creation produces valid session ID

*For any* valid non-empty symptom description submitted to the analyze endpoint, the response SHALL contain a `sessionId` that is a valid UUID v4 string, and the session SHALL be retrievable from DynamoDB using that ID.

**Validates: Requirements 1.5, 5.1**

### Property 2: Diagnosis output structure invariant

*For any* valid symptom description that produces a successful diagnosis, the Diagnostic_Report SHALL contain: a non-empty `probable_issue`, a non-empty `repair_recommendation`, a `confidence_score` between 0.0 and 1.0 inclusive, a `confidence_level` that is one of "low"/"medium"/"high", an `urgency_level` that is one of "low"/"medium"/"high"/"critical", `estimated_cost_min` >= 0.01, `estimated_cost_max` <= 99999.99, and a non-empty `disclaimer`.

**Validates: Requirements 2.1, 2.6, 2.7**

### Property 3: Confidence level mapping consistency

*For any* confidence score between 0.0 and 1.0, `map_confidence_level` SHALL return "high" for scores >= 0.85, "medium" for scores >= 0.70 and < 0.85, and "low" for scores < 0.70.

**Validates: Requirements 2.6**

### Property 4: Low confidence triggers escalation flag

*For any* diagnosis with confidence_score < 0.70, the `sections_unavailable` array SHALL contain `escalation_recommended`.

**Validates: Requirements 2.3**

### Property 5: Follow-up limit enforcement

*For any* session with `follow_up_count >= 20`, attempting to process a follow-up SHALL raise `FollowUpLimitExceededError` without invoking Bedrock.

**Validates: Requirements 4.2**

### Property 6: Vehicle context inclusion in prompt

*For any* valid VehicleInfo with at least one non-None field, the constructed diagnosis prompt SHALL contain all provided values (make, model, year) in the prompt text.

**Validates: Requirements 3.1, 3.4**

### Property 7: Session storage round-trip

*For any* valid ConversationSession, storing it via `create_session` and retrieving it via `get_session` SHALL return a session with identical `session_id`, `customer_id`, `created_at`, `status`, and `vehicle_info` fields.

**Validates: Requirements 5.1, 5.5**

### Property 8: Customer session isolation

*For any* two distinct customer IDs, querying sessions by customer_id SHALL never return sessions belonging to the other customer.

**Validates: Requirements 6.5, 8.4**

### Property 9: Message sequence ordering

*For any* session with N messages, messages stored with sequences 1..N SHALL be retrievable in order via SK `MSG#00001` through `MSG#<N>`, and the session's `message_count` SHALL equal N.

**Validates: Requirements 5.2**

### Property 10: Input sanitization removes injection patterns

*For any* string containing known prompt injection patterns (e.g., "ignore previous instructions", "system:", "[INST]"), the `sanitize_input` function SHALL return a string that does not contain those patterns.

**Validates: Requirements 2.2**

### Property 11: Event publisher fallback guarantees

*For any* event where EventBridge publish fails, the event data SHALL be written to DynamoDB as a fallback item with `fallback: True` flag, ensuring no interaction data is lost.

**Validates: Requirements 7.3**

## Testing Strategy

### Property-Based Tests (Hypothesis)

The project uses **Hypothesis** (Python) as the property-based testing library. Each property test runs with `@settings(max_examples=100)`.

| Property | Test Description | Coverage |
|----------|------------------|----------|
| Property 1 | Generate random non-empty strings, verify session creation returns valid UUID | Session creation |
| Property 2 | Generate random valid AI responses, verify parsed DiagnosticReport has all required fields in valid ranges | Report parsing |
| Property 3 | Generate random floats in [0.0, 1.0], verify confidence level mapping | Confidence scoring |
| Property 4 | Generate random scores < 0.70, verify escalation_recommended in sections_unavailable | Escalation logic |
| Property 5 | Generate random sessions with follow_up_count >= 20, verify FollowUpLimitExceededError | Follow-up limits |
| Property 6 | Generate random VehicleInfo, verify all provided fields appear in prompt text | Prompt construction |
| Property 7 | Generate random ConversationSessions, store and retrieve from mocked DynamoDB, verify equality | Data persistence |
| Property 8 | Generate random sessions for multiple customers, verify query isolation | Authorization |
| Property 9 | Generate random message sequences, verify ordering and count | Message sequencing |
| Property 10 | Generate strings with injection patterns, verify sanitize_input removes them | Input sanitization |
| Property 11 | Mock EventBridge failure, verify DynamoDB fallback write occurs | Event resilience |

### Unit Tests (pytest — Example-Based)

**Test Coverage Requirements (per tech.md):**
- Minimum 80% code coverage
- 100% coverage for security-critical paths (auth, sanitization, guardrails)
- Handler tests: diagnose_handler, followup_handler, history_handler, storage_handler
- Service tests: diagnostic_service, bedrock_client, report_formatter
- Repository tests: session_repository (with moto)
- Auth tests: cognito_auth
- Utility tests: circuit_breaker, input_validator, logger
- Prompt tests: diagnosis_prompt, prompt_builder, followup_prompt
- Model tests: report, session

**Test Organization:**
```
backend/src/tests/
├── unit/
│   ├── handlers/
│   ├── services/
│   ├── repositories/
│   └── shared/
├── integration/
│   ├── test_api_gateway_integration.py
│   ├── test_bedrock_integration.py
│   └── test_dynamodb_integration.py
└── e2e/
    ├── test_diagnosis_workflow.py
    └── test_escalation_workflow.py
```

### Integration Tests

**Required Integration Tests:**
1. **API Gateway Integration**: Full request/response cycle with Cognito auth
2. **Bedrock Integration**: Real Bedrock API calls (use test account, not mocked)
3. **DynamoDB Integration**: Real table operations (use test table)
4. **EventBridge Integration**: Event publishing and SQS consumption

### End-to-End Tests

**Required E2E Workflows:**
1. **Full Vehicle Diagnosis Workflow**:
   - Customer submits symptom → receives diagnosis → asks follow-up → receives answer
   - Verify: session creation, DynamoDB persistence, EventBridge events, CloudWatch logs
   
2. **Escalation Workflow**:
   - Submit symptom that produces low confidence → verify escalation_recommended flag
   - Verify: confidence score <0.70, sections_unavailable contains escalation flag
   
3. **Guardrail Violation Workflow**:
   - Submit malicious input → verify guardrail blocks → verify audit log
   - Test: prompt injection attempts, PII in input, unsafe request patterns

### Test Infrastructure

**Required Libraries:**
- **pytest** as the test runner
- **Hypothesis** for property-based testing
- **moto** for mocking AWS services (DynamoDB, EventBridge, SQS, Bedrock)
- **pytest-mock** for general mocking
- **boto3** for AWS SDK
- **pytest-cov** for coverage reporting

**CI/CD Integration:**
- All tests run on every commit
- Integration tests run in dedicated test environment
- E2E tests run before deployment to qa/prod
- Coverage report published to dashboard

### Dependencies (`backend/requirements.txt`)

```
# AWS SDK
boto3>=1.34.0
botocore>=1.34.0

# Authentication
python-jose[cryptography]>=3.3.0

# HTTP
requests>=2.31.0

# Testing
pytest>=8.0.0
pytest-mock>=3.12.0
pytest-cov>=4.1.0
hypothesis>=6.92.0
moto[all]>=5.0.0

# Typing
mypy>=1.8.0
types-requests>=2.31.0
```

## OpenAPI Specification

Per tech.md requirements, all APIs MUST have OpenAPI 3.0 specification:

**Location:** `backend/openapi.yaml`

**Required Components:**
- All endpoint definitions with request/response schemas
- Security schemes (Cognito JWT)
- Error response schemas
- Example requests and responses
- Data models as reusable components

**Example Endpoint Definition:**
```yaml
paths:
  /diagnostics/analyze:
    post:
      summary: Analyze vehicle symptoms
      operationId: analyzeSymptomsAndCreateSession
      security:
        - CognitoAuthorizer: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/DiagnosisRequest'
      responses:
        '200':
          description: Diagnosis completed successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/DiagnosisResponse'
        '400':
          $ref: '#/components/responses/ValidationError'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '502':
          $ref: '#/components/responses/AIProviderError'
```

## Anti-Patterns to Avoid

Per tech.md standards, the following are **strictly prohibited**:

### Architecture Anti-Patterns
- ❌ Direct Bedrock calls without guardrails
- ❌ Synchronous Lambda-to-Lambda calls
- ❌ Shared database coupling between services
- ❌ EC2/ECS/Kubernetes infrastructure
- ❌ Manual console provisioning

### Code Anti-Patterns
- ❌ Hardcoded secrets or credentials
- ❌ Shared mutable state across Lambda invocations
- ❌ `console.log` debugging (use structured logger)
- ❌ Monolithic Lambda functions (keep handlers thin)
- ❌ Business logic in UI components or handlers

### Prompt Engineering Anti-Patterns
- ❌ Concatenating raw user input into prompts
- ❌ Oversized prompt payloads (>4000 tokens)
- ❌ Exposing internal prompts to users
- ❌ Skipping input sanitization

### Security Anti-Patterns
- ❌ Storing secrets in code or environment variables
- ❌ Committing `.env` files
- ❌ Wildcard IAM permissions (`*`)
- ❌ Disabling SSL/TLS validation
- ❌ Logging PII or secrets

## Design Compliance Checklist

Before implementation, verify:

- [ ] All Lambda functions use Python 3.12+
- [ ] All AI calls use Amazon Bedrock (Nova or Llama only)
- [ ] All Bedrock calls enforce guardrails
- [ ] All handlers use structured JSON logging with correlation IDs
- [ ] All handlers are stateless with explicit timeouts
- [ ] DynamoDB uses single-table design with GSIs
- [ ] All async Lambdas have DLQ configured
- [ ] All secrets stored in AWS Secrets Manager
- [ ] CloudFormation defines all infrastructure
- [ ] Separate dev/qa/prod environments configured
- [ ] X-Ray tracing enabled on all components
- [ ] CloudWatch alarms configured for all critical metrics
- [ ] OpenAPI specification complete and accurate
- [ ] IAM roles follow least-privilege principle
- [ ] TLS enforced on all API endpoints
- [ ] Confidence threshold <0.70 triggers escalation
- [ ] All validation errors return 400 with error codes
- [ ] Circuit breaker protects Bedrock calls
- [ ] EventBridge has DynamoDB fallback
- [ ] SQS processing is idempotent
- [ ] Property-based tests cover all validation boundaries
- [ ] Integration tests verify AWS service integrations
- [ ] E2E tests cover diagnosis and escalation workflows
