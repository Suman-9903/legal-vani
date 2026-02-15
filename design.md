# Design Document: Legal-Vani

## Overview

Legal-Vani is a voice-first legal assistance platform built on AWS infrastructure, designed to provide accessible legal guidance to Indian citizens regardless of literacy level or connectivity constraints. The system uses AI-powered analysis to understand legal issues, provide simplified explanations of rights, and generate actionable guidance with supporting documentation.

The architecture follows a three-tier model:
- **Frontend**: React-based progressive web application optimized for voice interaction and low bandwidth
- **Backend**: Node.js/Express REST API handling business logic and orchestration
- **AWS Services**: Managed services for AI (Bedrock), voice processing (Transcribe, Polly), storage (S3, RDS), and monitoring (CloudWatch)

Key design principles:
- Voice-first interaction with text fallback
- Progressive enhancement for varying connectivity
- Stateless API design for horizontal scalability
- Structured AI responses for consistent user experience
- Security by default with encryption and minimal data retention

## Architecture

### System Components

```mermaid
graph TB
    subgraph "Client Layer"
        UI[React Frontend]
        WSA[Web Speech API]
    end
    
    subgraph "API Layer"
        API[Express REST API]
        Auth[Authentication Middleware]
        RateLimit[Rate Limiter]
    end
    
    subgraph "AWS Services"
        Transcribe[AWS Transcribe]
        Bedrock[AWS Bedrock]
        Polly[AWS Polly]
        S3[AWS S3]
        RDS[(RDS PostgreSQL)]
    end
    
    UI --> API
    WSA --> UI
    API --> Auth
    Auth --> RateLimit
    RateLimit --> Transcribe
    RateLimit --> Bedrock
    RateLimit --> Polly
    RateLimit --> S3
    RateLimit --> RDS
```

### Data Flow

**Voice Input Flow:**
1. User speaks into microphone (Web Speech API or native recording)
2. Frontend sends audio blob to backend API
3. Backend uploads audio to AWS Transcribe
4. Transcribe returns text transcription
5. Backend returns transcription to frontend for user confirmation

**AI Analysis Flow:**
1. User confirms transcribed text or submits text input
2. Frontend sends text + user context to backend API
3. Backend constructs prompt with legal context and sends to AWS Bedrock
4. Bedrock (Claude/Titan) analyzes issue and returns structured JSON
5. Backend validates JSON schema and stores in RDS
6. Backend returns formatted response to frontend
7. Frontend displays rights, steps, and authorities

**Document Generation Flow:**
1. User requests complaint draft
2. Frontend sends case ID to backend API
3. Backend retrieves case data from RDS
4. Backend generates PDF using template engine
5. Backend uploads PDF to S3 with encryption
6. Backend stores S3 URL in RDS
7. Backend returns signed download URL to frontend

### Deployment Architecture

```mermaid
graph LR
    subgraph "User Devices"
        Mobile[Mobile Browser]
        Desktop[Desktop Browser]
    end
    
    subgraph "Vercel CDN"
        Frontend[React App]
    end
    
    subgraph "AWS Cloud"
        ALB[Application Load Balancer]
        EC2_1[EC2 Instance 1]
        EC2_2[EC2 Instance 2]
        RDS[(RDS PostgreSQL)]
        S3[S3 Bucket]
        Bedrock[Bedrock API]
        Transcribe[Transcribe API]
        Polly[Polly API]
    end
    
    Mobile --> Frontend
    Desktop --> Frontend
    Frontend --> ALB
    ALB --> EC2_1
    ALB --> EC2_2
    EC2_1 --> RDS
    EC2_2 --> RDS
    EC2_1 --> S3
    EC2_2 --> S3
    EC2_1 --> Bedrock
    EC2_2 --> Bedrock
    EC2_1 --> Transcribe
    EC2_2 --> Transcribe
    EC2_1 --> Polly
    EC2_2 --> Polly
```

## Components and Interfaces

### Frontend Components

**VoiceInputComponent**
- Manages microphone access and audio recording
- Provides visual feedback during recording
- Handles audio blob creation and compression
- Implements fallback to text input on error

```typescript
interface VoiceInputProps {
  onTranscriptionComplete: (text: string) => void;
  onError: (error: Error) => void;
  language: string;
}

interface AudioRecording {
  blob: Blob;
  duration: number;
  sampleRate: number;
}
```

**LegalCategorySelector**
- Displays legal categories as large icon buttons
- Handles category selection and navigation
- Provides category-specific guidance prompts

```typescript
interface LegalCategory {
  id: string;
  name: string;
  icon: string;
  description: string;
  promptTemplate: string;
}
```

**AIResponseDisplay**
- Renders structured AI response with clear hierarchy
- Displays rights explanation, steps, authorities, documents
- Highlights emergency information when flagged
- Provides audio playback controls for each section

```typescript
interface AIResponse {
  issue_category: string;
  rights_explanation: string;
  step_by_step_actions: string[];
  authority_to_approach: string;
  documents_required: string[];
  emergency_flag: boolean;
}
```

**DocumentDownloadComponent**
- Triggers PDF generation request
- Displays generation progress
- Provides download link when ready
- Handles download errors with retry

### Backend API Endpoints

**POST /api/transcribe**
- Accepts audio file upload
- Validates audio format and size
- Sends to AWS Transcribe
- Returns transcribed text

```typescript
Request: {
  audio: File (multipart/form-data)
  language: string
}

Response: {
  text: string
  confidence: number
}
```

**POST /api/analyze**
- Accepts legal issue description
- Constructs Bedrock prompt with context
- Validates AI response schema
- Stores case in database
- Returns structured analysis

```typescript
Request: {
  text: string
  category?: string
  userId: string
  language: string
}

Response: {
  caseId: string
  analysis: AIResponse
}
```

**POST /api/generate-document**
- Accepts case ID
- Retrieves case data
- Generates PDF complaint draft
- Uploads to S3
- Returns download URL

```typescript
Request: {
  caseId: string
}

Response: {
  documentId: string
  downloadUrl: string
  expiresAt: string
}
```

**GET /api/cases**
- Returns user's case history
- Supports pagination
- Filters by category and date

```typescript
Request: {
  userId: string
  page?: number
  limit?: number
  category?: string
}

Response: {
  cases: Case[]
  total: number
  page: number
}
```

**POST /api/text-to-speech**
- Accepts text for audio conversion
- Sends to AWS Polly
- Returns audio URL or stream

```typescript
Request: {
  text: string
  language: string
}

Response: {
  audioUrl: string
  duration: number
}
```

### AWS Service Integration

**AWS Transcribe Integration**
- Use StartTranscriptionJob API for async processing
- Support Hindi, English, and regional Indian languages
- Configure custom vocabulary for legal terms
- Handle job polling and result retrieval

**AWS Bedrock Integration**
- Use Claude 3 or Titan model for legal analysis
- Implement structured prompt engineering:
  - System context: Indian legal system, accessibility focus
  - User input: Issue description, category, language
  - Output format: Strict JSON schema
- Configure temperature and token limits for consistent output
- Implement response validation and retry logic

**AWS Polly Integration**
- Use SynthesizeSpeech API for text-to-speech
- Support Indian language voices (Hindi, Tamil, Telugu, etc.)
- Configure speech rate for clarity
- Stream audio for faster playback start

**AWS S3 Integration**
- Store generated PDF documents with encryption (AES-256)
- Generate pre-signed URLs with 24-hour expiration
- Implement lifecycle policies for document retention
- Use separate buckets for different data sensitivity levels

**AWS RDS PostgreSQL Integration**
- Use pgvector extension for future semantic search
- Implement connection pooling for scalability
- Configure automated backups with 7-day retention
- Use read replicas for analytics queries

## Data Models

### Database Schema

**users table**
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  phone_or_email VARCHAR(255) UNIQUE NOT NULL,
  preferred_language VARCHAR(10) NOT NULL DEFAULT 'hi',
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
  last_login_at TIMESTAMP
);

CREATE INDEX idx_users_phone_email ON users(phone_or_email);
```

**cases table**
```sql
CREATE TABLE cases (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  issue_category VARCHAR(50) NOT NULL,
  raw_input TEXT NOT NULL,
  ai_response_json JSONB NOT NULL,
  emergency_flag BOOLEAN NOT NULL DEFAULT FALSE,
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_cases_user_id ON cases(user_id);
CREATE INDEX idx_cases_category ON cases(issue_category);
CREATE INDEX idx_cases_emergency ON cases(emergency_flag) WHERE emergency_flag = TRUE;
CREATE INDEX idx_cases_created_at ON cases(created_at DESC);
```

**documents table**
```sql
CREATE TABLE documents (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  case_id UUID NOT NULL REFERENCES cases(id) ON DELETE CASCADE,
  s3_url TEXT NOT NULL,
  document_type VARCHAR(50) NOT NULL DEFAULT 'complaint_draft',
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_documents_case_id ON documents(case_id);
```

### AI Response Schema

The AI must return responses in this exact JSON structure:

```json
{
  "issue_category": "string (one of: delayed_salary, domestic_violence, land_dispute, cyber_fraud, consumer_complaint, police_complaint, labour_rights, other)",
  "rights_explanation": "string (simplified explanation in user's language, max 500 words)",
  "step_by_step_actions": [
    "string (action 1)",
    "string (action 2)",
    "string (action 3)"
  ],
  "authority_to_approach": "string (name and contact info of relevant authority)",
  "documents_required": [
    "string (document 1)",
    "string (document 2)"
  ],
  "emergency_flag": "boolean (true if immediate action required)"
}
```

### Prompt Engineering Strategy

**System Prompt Template:**
```
You are a legal assistant for Indian citizens. Your role is to:
1. Understand legal issues described in simple language
2. Explain legal rights in simplified terms (8th grade reading level)
3. Provide actionable step-by-step guidance
4. Identify relevant authorities and required documents
5. Flag emergency situations requiring immediate action

Context:
- User language: {language}
- User location: India
- Legal system: Indian law
- Audience: May have low legal literacy

Output format: Strict JSON matching the provided schema
```

**User Prompt Template:**
```
Issue Category: {category}
User Description: {user_input}

Analyze this legal issue and provide:
1. Clear explanation of the user's legal rights
2. Step-by-step actions they should take
3. Which authority/office to approach
4. What documents they need
5. Whether this is an emergency requiring immediate action

Respond in {language} language.
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property Reflection

After analyzing all acceptance criteria, I've identified several areas of redundancy:

1. **Database round-trip properties** (2.3, 3.6, 5.6, 7.2): These all test that data is stored and retrievable. Can be combined into a single comprehensive property about data persistence.

2. **UI state management** (1.1, 1.2, 9.4, 9.5): Multiple properties test that UI reflects application state. Can be combined into properties about state-UI synchronization.

3. **Error handling with retry** (1.6, 6.6, 11.5): All test that errors trigger retry mechanisms. Can be combined into a general error recovery property.

4. **API integration triggers** (1.3, 3.1, 9.2): Multiple properties test that user actions trigger AWS service calls. Can be combined where they follow the same pattern.

5. **Content display properties** (4.2, 4.3, 4.4): All test that AI response components are displayed correctly. Can be combined into a single property about response rendering.

After reflection, I'll focus on unique, high-value properties that provide distinct validation coverage.

### Correctness Properties

**Property 1: Voice recording state synchronization**
*For any* voice input interaction, when the user starts recording, the UI recording state should be active, and when the user stops recording, the transcription API should be called with the audio data.
**Validates: Requirements 1.1, 1.3**

**Property 2: Transcription error recovery**
*For any* transcription failure, the system should display an error message and provide both retry and text input fallback options.
**Validates: Requirements 1.6, 6.3**

**Property 3: Language preference persistence**
*For any* language selection, storing the preference and then retrieving the user's data should return the same language preference.
**Validates: Requirements 2.3**

**Property 4: UI language consistency**
*For any* user with a language preference, all UI elements should be rendered in that language, and changing the preference should update all elements immediately.
**Validates: Requirements 2.4, 2.5**

**Property 5: AI response schema validation**
*For any* AI analysis response, the JSON output must contain exactly these fields: issue_category (valid enum value), rights_explanation (string), step_by_step_actions (array), authority_to_approach (string), documents_required (array), and emergency_flag (boolean).
**Validates: Requirements 3.2, 3.3**

**Property 6: Case data persistence round-trip**
*For any* case created with AI analysis, storing the case and then retrieving it by ID should return equivalent data including user association, category, input, and AI response.
**Validates: Requirements 3.6, 7.3**

**Property 7: AI response rendering completeness**
*For any* AI response, the displayed UI should contain all components: rights explanation, numbered action steps, authority information, and document checklist.
**Validates: Requirements 4.2, 4.3, 4.4**

**Property 8: Emergency flag conditional display**
*For any* case where emergency_flag is true, the UI should prominently display emergency indicators and urgent action information.
**Validates: Requirements 4.5**

**Property 9: PDF generation and storage**
*For any* case, requesting a complaint draft should generate a PDF containing the issue description and legal rights, upload it to S3, store the URL in the database, and return a valid download link.
**Validates: Requirements 5.1, 5.2, 5.4, 5.5, 5.6**

**Property 10: Audio compression**
*For any* voice recording, the transmitted audio data size should be smaller than the original recording size due to compression.
**Validates: Requirements 6.1**

**Property 11: Request caching behavior**
*For any* identical request made twice within the cache validity period, the second request should be served from cache without making an external API call.
**Validates: Requirements 6.5, 12.6**

**Property 12: Network retry logic**
*For any* failed network request, the system should automatically retry according to the retry policy before displaying an error to the user.
**Validates: Requirements 6.6**

**Property 13: User case history retrieval**
*For any* user with created cases, logging in and requesting case history should return all cases associated with that user, ordered by creation date.
**Validates: Requirements 7.4**

**Property 14: Case detail completeness**
*For any* case selection, the displayed details should include the original input, AI analysis (all fields), and all associated generated documents.
**Validates: Requirements 7.5**

**Property 15: Session timeout enforcement**
*For any* user session, after the configured timeout period of inactivity, the session should be invalidated and require re-authentication.
**Validates: Requirements 7.6**

**Property 16: Voice recording deletion**
*For any* voice transcription, after successful transcription completion, the raw audio file should be deleted from storage and not be retrievable.
**Validates: Requirements 8.2**

**Property 17: Rate limiting enforcement**
*For any* user making requests, when the request count exceeds the rate limit threshold within the time window, subsequent requests should be rejected with a 429 status code.
**Validates: Requirements 8.5**

**Property 18: Audit logging for sensitive operations**
*For any* access to sensitive data (user info, case details, documents), an audit log entry should be created with timestamp, user ID, operation type, and resource ID.
**Validates: Requirements 8.6**

**Property 19: Account deletion data removal**
*For any* user account deletion request, all associated personal data (user record, cases, documents) should be marked for deletion and removed within 30 days.
**Validates: Requirements 8.7**

**Property 20: Text-to-speech integration**
*For any* text content and user language preference, clicking the audio playback button should trigger AWS Polly API call with the text and language, and play the returned audio.
**Validates: Requirements 9.2**

**Property 21: Audio playback state management**
*For any* audio playback, the UI should show playing state during playback and reset to initial state when playback completes.
**Validates: Requirements 9.4, 9.5**

**Property 22: Category selection form population**
*For any* legal category selection, the issue category field should be pre-populated with the selected category value.
**Validates: Requirements 10.2**

**Property 23: Category-specific prompts**
*For any* legal category selection, the system should display prompts specific to that category to guide the user's issue description.
**Validates: Requirements 10.3**

**Property 24: Localized error messages**
*For any* error occurrence, the displayed error message should be in the user's preferred language.
**Validates: Requirements 11.1**

**Property 25: Error logging to CloudWatch**
*For any* error that occurs in the system, an error log entry should be sent to AWS CloudWatch with error details, timestamp, and context.
**Validates: Requirements 11.6**

**Property 26: Loading indicator display**
*For any* asynchronous operation (transcription, AI analysis, PDF generation), a loading indicator should be visible during processing and hidden when complete.
**Validates: Requirements 12.5**

## Error Handling

### Error Categories and Strategies

**1. AWS Service Errors**
- **Transcribe failures**: Retry with exponential backoff (3 attempts), then offer text input fallback
- **Bedrock failures**: Retry with exponential backoff (2 attempts), save user input for manual retry
- **Polly failures**: Silently fail audio playback, keep text display functional
- **S3 failures**: Retry upload (3 attempts), notify user if document generation fails

**2. Network Errors**
- **Timeout errors**: 30-second timeout for API calls, display timeout message with retry button
- **Connection errors**: Detect offline state, show offline indicator, queue requests when possible
- **Rate limit errors**: Display friendly message explaining rate limits, show retry timer

**3. Validation Errors**
- **Invalid audio format**: Reject upload immediately, show supported format message
- **Invalid AI response**: Log error, retry AI call with adjusted prompt, fallback to generic guidance
- **Missing required fields**: Show inline validation errors, prevent form submission

**4. Database Errors**
- **Connection failures**: Retry with connection pool, return 503 if database unavailable
- **Constraint violations**: Return 400 with specific error message
- **Query timeouts**: Set 10-second query timeout, log slow queries for optimization

### Error Response Format

All API errors follow this structure:

```typescript
interface ErrorResponse {
  error: {
    code: string;           // Machine-readable error code
    message: string;        // User-friendly message in user's language
    details?: any;          // Additional error context
    retryable: boolean;     // Whether client should retry
    retryAfter?: number;    // Seconds to wait before retry
  }
}
```

### Error Logging Strategy

**Log Levels:**
- **ERROR**: Service failures, database errors, unhandled exceptions
- **WARN**: Retry attempts, rate limit hits, validation failures
- **INFO**: Successful operations, user actions
- **DEBUG**: Detailed request/response data (non-production only)

**CloudWatch Log Groups:**
- `/legal-vani/api/errors` - All error logs
- `/legal-vani/api/access` - Access logs for audit
- `/legal-vani/api/performance` - Performance metrics

**Alerting:**
- Error rate > 5% over 5 minutes → Alert
- Database connection failures → Immediate alert
- S3 upload failures > 10 in 5 minutes → Alert
- AI service failures > 20% over 10 minutes → Alert

## Testing Strategy

### Dual Testing Approach

The testing strategy combines unit tests for specific examples and edge cases with property-based tests for universal correctness properties. Both approaches are complementary and necessary for comprehensive coverage.

**Unit Tests:**
- Focus on specific examples that demonstrate correct behavior
- Test edge cases and boundary conditions
- Test error conditions with specific inputs
- Test integration points between components
- Validate specific user flows (e.g., first-time user registration)

**Property-Based Tests:**
- Verify universal properties across randomized inputs
- Test invariants that should hold for all valid data
- Validate round-trip properties (serialize/deserialize, store/retrieve)
- Test state transitions and UI synchronization
- Generate diverse test cases automatically

### Property-Based Testing Configuration

**Framework Selection:**
- **Frontend (TypeScript)**: fast-check library
- **Backend (Node.js)**: fast-check library
- **Minimum iterations**: 100 runs per property test

**Test Tagging Convention:**
Each property test must include a comment tag referencing the design document:
```typescript
// Feature: legal-vani, Property 5: AI response schema validation
test('AI responses match required JSON schema', () => {
  fc.assert(fc.property(
    aiResponseGenerator(),
    (response) => validateAIResponseSchema(response)
  ), { numRuns: 100 });
});
```

### Test Coverage Requirements

**Frontend Components:**
- VoiceInputComponent: Properties 1, 2, 10
- LegalCategorySelector: Properties 22, 23
- AIResponseDisplay: Properties 7, 8, 21, 26
- DocumentDownloadComponent: Property 9
- LanguageSelector: Properties 3, 4

**Backend API Endpoints:**
- POST /api/transcribe: Properties 1, 2, 16
- POST /api/analyze: Properties 5, 6, 11, 25
- POST /api/generate-document: Property 9
- GET /api/cases: Properties 13, 14
- POST /api/text-to-speech: Property 20

**Integration Tests:**
- End-to-end voice input flow: Record → Transcribe → Analyze → Display
- Document generation flow: Request → Generate → Upload → Download
- User session flow: Register → Login → Create case → Retrieve cases → Logout
- Error recovery flows: Service failure → Retry → Fallback

**Security Tests:**
- Rate limiting: Property 17
- Session management: Property 15
- Audit logging: Property 18
- Data deletion: Property 19
- HTTPS enforcement: Verify all endpoints use HTTPS

### Test Data Generation

**Generators for Property Tests:**

```typescript
// Generate random legal issue descriptions
const legalIssueGenerator = fc.string({ minLength: 10, maxLength: 500 });

// Generate random legal categories
const categoryGenerator = fc.constantFrom(
  'delayed_salary', 'domestic_violence', 'land_dispute',
  'cyber_fraud', 'consumer_complaint', 'police_complaint',
  'labour_rights', 'other'
);

// Generate random language codes
const languageGenerator = fc.constantFrom('hi', 'en', 'ta', 'te', 'bn');

// Generate valid AI responses
const aiResponseGenerator = () => fc.record({
  issue_category: categoryGenerator,
  rights_explanation: fc.string({ minLength: 50, maxLength: 500 }),
  step_by_step_actions: fc.array(fc.string({ minLength: 10, maxLength: 100 }), { minLength: 1, maxLength: 10 }),
  authority_to_approach: fc.string({ minLength: 10, maxLength: 200 }),
  documents_required: fc.array(fc.string({ minLength: 5, maxLength: 50 }), { minLength: 0, maxLength: 10 }),
  emergency_flag: fc.boolean()
});

// Generate random user data
const userGenerator = () => fc.record({
  phone_or_email: fc.oneof(
    fc.emailAddress(),
    fc.string({ minLength: 10, maxLength: 10 }).map(s => s.replace(/\D/g, ''))
  ),
  preferred_language: languageGenerator
});
```

### Mocking Strategy

**AWS Service Mocks:**
- Mock AWS Transcribe for consistent transcription results
- Mock AWS Bedrock with predefined AI responses for testing
- Mock AWS Polly for audio generation testing
- Mock AWS S3 for document storage testing
- Use AWS SDK mock libraries (aws-sdk-mock) for integration tests

**Database Mocks:**
- Use in-memory PostgreSQL (pg-mem) for unit tests
- Use Docker PostgreSQL container for integration tests
- Reset database state between test runs

**External Service Mocks:**
- Mock HTTP clients for API testing
- Use MSW (Mock Service Worker) for frontend API mocking
- Implement test doubles for third-party integrations

### Continuous Integration

**Test Execution:**
- Run unit tests on every commit
- Run property tests (100 iterations) on every pull request
- Run integration tests on merge to main branch
- Run full test suite including 1000-iteration property tests nightly

**Coverage Targets:**
- Unit test coverage: > 80% line coverage
- Property test coverage: All 26 properties implemented
- Integration test coverage: All critical user flows
- E2E test coverage: MVP features (voice input, AI analysis, PDF generation)

### Performance Testing

While not part of unit/property testing, performance requirements should be validated through:
- Load testing with Apache JMeter or Artillery
- Stress testing AWS Bedrock integration
- Database query performance profiling
- Frontend performance audits with Lighthouse
- Monitor CloudWatch metrics for response times in production
