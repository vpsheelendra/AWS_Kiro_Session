# Design Document: Vehicle Diagnostic Assistant

## Overview

The Vehicle Diagnostic Assistant is a serverless, event-driven backend service built on AWS that provides an AI-powered conversational diagnostic experience. Customers describe vehicle symptoms through a REST API (Amazon API Gateway), optionally provide vehicle context (make, model, year), and receive a structured diagnosis. Each diagnosis creates a conversational session supporting up to 20 follow-up questions for iterative refinement.

The system is designed as a session-based API layer backed by:
- **Amazon Bedrock** (Nova Lite) for AI diagnosis generation with guardrails
- **Amazon DynamoDB** (single-table design) for session, message, and report persistence
- **Amazon Cognito** for OAuth2/JWT authentication
- **Amazon EventBridge** for async event processing with DynamoDB fallback
- **AWS Lambda** (Python 3.11) for compute with structured JSON logging and correlation IDs
- **Amazon SQS** for event consumption with idempotent processing
- **AWS CloudFormation** for infrastructure as code

### Key Design Decisions

1. **Conversational Sessions**: Each diagnosis creates a session that supports follow-up questions (max 20), enabling iterative diagnosis refinement without starting over.
2. **Python 3.11 with Boto3**: Provides native AWS SDK integration, type hints via `dict[str, Any]` syntax, and dataclass-based models.
3. **AWS Serverless Architecture**: Lambda + API Gateway provides auto-scaling, pay-per-use, and zero infrastructure management.
4. **Amazon Bedrock with Circuit Breaker**: 30-second timeout, 3 retries with exponential backoff + jitter, circuit breaker (5 failures, 30s cooldown).
5. **DynamoDB Single-Table Design**: Session-based PK/SK patterns with GSIs for customer and date queries. TTL for 12-month retention.
6. **Event-Driven with Fallback**: EventBridge for async events, synchronous DynamoDB fallback when EventBridge is unavailable.
7. **AI Governance**: Confidence scoring, Bedrock Guardrails, escalation flagging, prompt injection sanitization, standard disclaimer on every report.
8. **Idempotent Processing**: SQS consumer uses conditional DynamoDB writes for deduplication.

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

    FollowupLambda -->|Get Session Context| DynamoDB
    FollowupLambda -->|Process Follow-up| DiagService
    FollowupLambda -->|Publish Event| EventBridge

    HistoryLambda -->|Query Sessions| DynamoDB

    DiagService -->|Build Prompt| PromptBuilder[Prompt Builder]
    DiagService -->|Invoke Model| BedrockClient[Bedrock Client]
    BedrockClient -->|Circuit Breaker| CircuitBreaker[Circuit Breaker]
    BedrockClient -->|Guardrails| Bedrock[Amazon Bedrock Nova Lite]

    EventBridge -->|Route Events| SQS[Amazon SQS]
    SQS -->|Consume| StorageLambda[Storage Handler Lambda]
    StorageLambda -->|Idempotent Write| DynamoDB
    StorageLambda -->|Dedup Check| IdempotencyTable[(Idempotency Table)]

    EventBridge -.->|Fallback on Failure| DynamoDB

    subgraph Resilience
        CircuitBreaker
        DLQ[Dead Letter Queue]
    end

    SQS -->|On Failure| DLQ
```

### Component Interaction Flow — Initial Diagnosis

1. Customer submits symptom description (and optional vehicle info) via `POST /diagnostics/analyze` with JWT token.
2. API Gateway validates JWT via Cognito Authorizer and invokes the Diagnose Handler Lambda.
3. Handler extracts `customer_id` from `requestContext.authorizer.claims.sub`.
4. Input Validator checks for empty input (returns 400 `EMPTY_INPUT` on failure).
5. Handler creates a new `ConversationSession` in DynamoDB with UUID session_id.
6. Handler stores the customer's symptom as `MSG#00001` in the session.
7. Diagnostic Service builds a sanitized prompt via `diagnosis_prompt.build_diagnosis_prompt()`.
8. Bedrock Client invokes the model with guardrails (30s timeout, 3 retries, circuit breaker).
9. Diagnostic Service parses the AI JSON response into a `DiagnosticReport`, maps confidence level, checks for escalation.
10. Handler stores the report as `REPORT#<timestamp>` and the assistant response as `MSG#00002`.
11. Handler publishes `DiagnosisCompleted` event to EventBridge (with DynamoDB fallback).
12. Handler returns the formatted response with `sessionId`, `diagnosticReport`, and `status`.

### Component Interaction Flow — Follow-Up

1. Customer submits follow-up via `POST /diagnostics/sessions/{sessionId}/followup` with `{"message": "..."}`.
2. Handler retrieves session from DynamoDB, verifies customer ownership.
3. Handler checks follow-up count (max 20, returns 429 if exceeded).
4. Handler retrieves all session messages and the latest report for context.
5. Diagnostic Service builds a follow-up prompt with full conversation history.
6. Bedrock Client invokes the model; response is either `"answer"` or `"revised_report"`.
7. Handler persists customer message and assistant response, increments follow-up count.
8. If revised report, stores new report and detects changed sections.
9. Handler publishes `FollowUpCompleted` event to EventBridge.
10. Handler returns `{sessionId, responseType, content, revisedReport?, changedSections?}`.

## Components and Interfaces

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

**Responsibility**: Wraps Amazon Bedrock API calls with circuit breaker, exponential backoff retries, and guardrail enforcement.

```python
MAX_RETRIES = 3
BASE_DELAY = 1.0  # seconds
BEDROCK_TIMEOUT = 30  # seconds
DEFAULT_MODEL_ID = "amazon.nova-lite-v1:0"


def calculate_delay(attempt: int) -> float:
    """Exponential backoff with jitter: BASE_DELAY * 2^attempt + random jitter."""
    ...


class BedrockClient:
    def __init__(
        self, circuit_breaker: CircuitBreaker | None = None,
        model_id: str = DEFAULT_MODEL_ID, region_name: str = "us-east-1"
    ): ...

    def invoke_model(self, prompt: str, guardrail_id: str) -> dict:
        """Invoke Bedrock with guardrails, circuit breaker, and retry logic.
        Raises CircuitBreakerOpenError or BedrockInvocationError."""
        ...


class BedrockInvocationError(Exception): ...
class BedrockGuardrailError(BedrockInvocationError): ...
```

**Configuration**:
- boto3 client with `read_timeout=30`, `connect_timeout=10`, `retries={"max_attempts": 0}` (retries handled manually)
- Circuit breaker: 5 failure threshold, 30s cooldown
- Request body: `messages` format with `inferenceConfig` (temperature=0.3, topP=0.9, maxTokens=2048)
- Guardrail applied via `guardrailIdentifier` and `guardrailVersion="DRAFT"`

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

**Responsibility**: SQS consumer Lambda that processes EventBridge events with idempotent deduplication.

```python
class StorageHandler:
    def handle(self, event: dict[str, Any], context: Any = None) -> dict[str, Any]:
        """Process SQS batch with partial failure reporting (batchItemFailures)."""
        ...

    def _claim_message(self, message_id: str) -> bool:
        """Conditional put to idempotency table. Returns False for duplicates."""
        ...
```

**Idempotency**: Uses a separate DynamoDB table with `message_id` as PK, conditional `attribute_not_exists` writes, and 24-hour TTL for auto-cleanup.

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
| Empty/whitespace symptom | 400 | `EMPTY_INPUT` | Return error with message |
| Missing `symptomDescription` field | 400 | `MISSING_FIELD` | Return error |
| Invalid JSON body | 400 | `INVALID_JSON` | Return error |
| Missing request body | 400 | `MISSING_BODY` | Return error |
| Non-string symptomDescription | 400 | `INVALID_FIELD_TYPE` | Return error |
| Missing session ID in follow-up | 400 | `MISSING_SESSION_ID` | Return error |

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
| Bedrock invocation failed (all retries) | 502 | `AI_RESPONSE_ERROR` | Inform customer; suggest trying again |
| Circuit breaker open | 502 | `AI_RESPONSE_ERROR` | Same as above (caught as general exception) |
| Bedrock Guardrail blocked | 502 | `AI_RESPONSE_ERROR` | Same as above |
| Response parse failure | 502 | `AI_RESPONSE_ERROR` | DiagnosticParseError caught |

### Internal Errors

| Scenario | Status | Error Code | Behavior |
|----------|--------|------------|----------|
| Unexpected exception | 500 | `INTERNAL_ERROR` | Log with correlation ID, return generic message |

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
| `confidenceScore < 0.70` (confidence_level == "low") | Append `escalation_recommended` to `sections_unavailable` |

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

| Property | Test Description |
|----------|-----------------|
| Property 1 | Generate random non-empty strings, verify session creation returns valid UUID |
| Property 2 | Generate random valid AI responses, verify parsed DiagnosticReport has all required fields in valid ranges |
| Property 3 | Generate random floats in [0.0, 1.0], verify confidence level mapping |
| Property 4 | Generate random scores < 0.70, verify escalation_recommended in sections_unavailable |
| Property 5 | Generate random sessions with follow_up_count >= 20, verify FollowUpLimitExceededError |
| Property 6 | Generate random VehicleInfo, verify all provided fields appear in prompt text |
| Property 7 | Generate random ConversationSessions, store and retrieve from mocked DynamoDB, verify equality |
| Property 8 | Generate random sessions for multiple customers, verify query isolation |
| Property 9 | Generate random message sequences, verify ordering and count |
| Property 10 | Generate strings with injection patterns, verify sanitize_input removes them |
| Property 11 | Mock EventBridge failure, verify DynamoDB fallback write occurs |

### Unit Tests (pytest — Example-Based)

- 319 tests currently passing
- Handler tests: diagnose_handler, followup_handler, history_handler, storage_handler
- Service tests: diagnostic_service, bedrock_client, report_formatter
- Repository tests: session_repository (with moto)
- Auth tests: cognito_auth
- Utility tests: circuit_breaker, input_validator, logger
- Prompt tests: diagnosis_prompt, prompt_builder, followup_prompt
- Model tests: report, session

### Test Infrastructure

- **pytest** as the test runner
- **Hypothesis** for property-based testing
- **moto** for mocking AWS services (DynamoDB, EventBridge, SQS, Bedrock)
- **pytest-mock** for general mocking
- **boto3** for AWS SDK
- Tests located in `backend/src/tests/`

### Dependencies (`backend/requirements.txt`)

```
boto3
python-jose
requests
pytest
pytest-mock
hypothesis
moto
```
