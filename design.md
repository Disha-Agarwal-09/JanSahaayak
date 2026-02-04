# Design Document: Government Schemes Chatbot

## Overview

The Government Schemes Chatbot is a WhatsApp-based conversational AI system that helps citizens discover relevant government welfare schemes and civic services. The system combines natural language processing for user interaction with rule-based eligibility matching to ensure accurate and transparent recommendations.

The architecture follows a microservices pattern with clear separation between communication, processing, and data layers. The system prioritizes reliability, scalability, and accessibility while maintaining low bandwidth requirements for users with limited connectivity.

Key design principles:
- **Accessibility First**: Multilingual support and low-bandwidth operation
- **Transparency**: Rule-based eligibility decisions with clear explanations
- **Privacy**: Minimal data collection with strong encryption
- **Reliability**: Graceful error handling and fallback mechanisms
- **Scalability**: Microservices architecture supporting high concurrent users

## Architecture

The system follows a layered microservices architecture with the following high-level components:

```mermaid
graph TB
    subgraph "External"
        WA[WhatsApp Business API]
        User[Citizens]
    end
    
    subgraph "Communication Layer"
        WG[WhatsApp Gateway]
        MQ[Message Queue]
    end
    
    subgraph "Processing Layer"
        CM[Conversation Manager]
        QP[Query Processor]
        MH[Multilingual Handler]
        EE[Eligibility Engine]
    end
    
    subgraph "Data Layer"
        SD[Scheme Database]
        UP[User Profiles]
        CS[Conversation State]
        AL[Audit Logs]
    end
    
    User <--> WA
    WA <--> WG
    WG <--> MQ
    MQ <--> CM
    CM <--> QP
    CM <--> MH
    CM <--> EE
    QP <--> MH
    EE <--> SD
    CM <--> UP
    CM <--> CS
    CM --> AL
```

### Communication Flow

1. **Inbound Messages**: WhatsApp → WhatsApp Gateway → Message Queue → Conversation Manager
2. **Processing**: Conversation Manager coordinates with Query Processor, Multilingual Handler, and Eligibility Engine
3. **Outbound Messages**: Conversation Manager → Message Queue → WhatsApp Gateway → WhatsApp
4. **Data Persistence**: All interactions logged to Audit Logs, user profiles and conversation state maintained

## Components and Interfaces

### WhatsApp Gateway

**Purpose**: Handles all communication with WhatsApp Business API, including message sending, receiving, and media handling.

**Key Responsibilities**:
- Webhook management for incoming messages
- Message formatting and delivery
- Media compression and optimization
- Rate limiting and retry logic
- Connection health monitoring

**Interface**:
```typescript
interface WhatsAppGateway {
  sendMessage(phoneNumber: string, message: Message): Promise<MessageResult>
  sendTemplate(phoneNumber: string, template: Template): Promise<MessageResult>
  handleWebhook(payload: WebhookPayload): void
  getMediaUrl(mediaId: string): Promise<string>
  compressMedia(media: MediaFile): Promise<CompressedMedia>
}

interface Message {
  type: 'text' | 'image' | 'document' | 'interactive'
  content: string | MediaContent | InteractiveContent
  replyTo?: string
}
```

### Conversation Manager

**Purpose**: Orchestrates conversation flow, maintains context, and coordinates between all processing components.

**Key Responsibilities**:
- Session management and context tracking
- Conversation flow control
- Component coordination
- Error handling and recovery
- Response generation

**Interface**:
```typescript
interface ConversationManager {
  processMessage(userId: string, message: IncomingMessage): Promise<Response>
  getConversationState(userId: string): Promise<ConversationState>
  updateConversationState(userId: string, state: ConversationState): Promise<void>
  handleError(userId: string, error: Error): Promise<Response>
}

interface ConversationState {
  userId: string
  currentFlow: ConversationFlow
  context: ConversationContext
  language: string
  lastActivity: Date
  userProfile?: UserProfile
}
```

### Query Processor

**Purpose**: Processes natural language queries to extract intent, entities, and context using AI/NLP capabilities.

**Key Responsibilities**:
- Intent classification
- Entity extraction
- Query understanding and disambiguation
- Context-aware processing
- Fallback to structured menus when NLP fails

**Interface**:
```typescript
interface QueryProcessor {
  processQuery(query: string, context: ConversationContext): Promise<QueryResult>
  extractEntities(text: string): Promise<Entity[]>
  classifyIntent(text: string): Promise<Intent>
  generateClarification(ambiguousQuery: string): Promise<string>
}

interface QueryResult {
  intent: Intent
  entities: Entity[]
  confidence: number
  needsClarification: boolean
  suggestedResponses?: string[]
}
```

### Multilingual Handler

**Purpose**: Manages language detection, translation, and localized content delivery.

**Key Responsibilities**:
- Automatic language detection
- Content translation
- Localized response generation
- Cultural adaptation of content
- Language preference management

**Interface**:
```typescript
interface MultilingualHandler {
  detectLanguage(text: string): Promise<Language>
  translate(text: string, targetLanguage: Language): Promise<string>
  localizeContent(content: Content, language: Language): Promise<LocalizedContent>
  getSupportedLanguages(): Language[]
}

interface Language {
  code: string
  name: string
  region?: string
  confidence?: number
}
```

### Eligibility Engine

**Purpose**: Implements rule-based logic to determine scheme eligibility and generate explanations.

**Key Responsibilities**:
- Rule evaluation against user profiles
- Eligibility determination
- Ranking and prioritization
- Explanation generation
- Rule validation and consistency checking

**Interface**:
```typescript
interface EligibilityEngine {
  evaluateEligibility(userProfile: UserProfile, schemes?: Scheme[]): Promise<EligibilityResult[]>
  explainEligibility(userProfile: UserProfile, scheme: Scheme): Promise<Explanation>
  rankSchemes(eligibleSchemes: EligibilityResult[]): EligibilityResult[]
  validateRules(scheme: Scheme): Promise<ValidationResult>
}

interface EligibilityResult {
  scheme: Scheme
  eligible: boolean
  confidence: number
  explanation: string
  missingCriteria?: string[]
  benefitAmount?: number
}
```

## Data Models

### User Profile

```typescript
interface UserProfile {
  userId: string
  phoneNumber: string
  demographics: {
    age: number
    gender?: 'male' | 'female' | 'other'
    location: Location
    familySize: number
    occupation: OccupationCategory
    incomeRange: IncomeRange
  }
  preferences: {
    language: Language
    communicationStyle: 'detailed' | 'concise'
    notificationPreferences: NotificationPreferences
  }
  eligibilityCache: {
    lastUpdated: Date
    results: EligibilityResult[]
  }
  createdAt: Date
  updatedAt: Date
  consentGiven: boolean
}

interface Location {
  state: string
  district: string
  pincode?: string
  urban: boolean
}

enum OccupationCategory {
  FARMER = 'farmer',
  STUDENT = 'student',
  UNEMPLOYED = 'unemployed',
  SELF_EMPLOYED = 'self_employed',
  PRIVATE_EMPLOYEE = 'private_employee',
  GOVERNMENT_EMPLOYEE = 'government_employee',
  RETIRED = 'retired',
  OTHER = 'other'
}

enum IncomeRange {
  BELOW_POVERTY_LINE = 'below_poverty_line',
  LOW_INCOME = 'low_income',
  MIDDLE_INCOME = 'middle_income',
  HIGH_INCOME = 'high_income'
}
```

### Scheme

```typescript
interface Scheme {
  schemeId: string
  name: string
  description: string
  department: string
  category: SchemeCategory
  eligibilityRules: EligibilityRule[]
  benefits: Benefit[]
  applicationProcess: ApplicationProcess
  requiredDocuments: Document[]
  timeline: ProcessingTimeline
  contactInfo: ContactInfo
  isActive: boolean
  lastUpdated: Date
  multilingual: {
    [languageCode: string]: LocalizedScheme
  }
}

interface EligibilityRule {
  ruleId: string
  field: string
  operator: 'equals' | 'greater_than' | 'less_than' | 'in_range' | 'contains'
  value: any
  weight: number
  mandatory: boolean
  description: string
}

interface Benefit {
  type: 'financial' | 'service' | 'subsidy' | 'training'
  amount?: number
  description: string
  frequency?: 'one_time' | 'monthly' | 'yearly'
}

enum SchemeCategory {
  EDUCATION = 'education',
  HEALTHCARE = 'healthcare',
  EMPLOYMENT = 'employment',
  HOUSING = 'housing',
  AGRICULTURE = 'agriculture',
  SOCIAL_SECURITY = 'social_security',
  WOMEN_CHILD = 'women_child',
  SENIOR_CITIZEN = 'senior_citizen'
}
```

### Conversation Context

```typescript
interface ConversationContext {
  sessionId: string
  userId: string
  currentIntent: Intent
  extractedEntities: Entity[]
  conversationHistory: ConversationTurn[]
  pendingQuestions: Question[]
  collectedData: Partial<UserProfile>
  flowState: FlowState
  errorCount: number
  lastSuccessfulInteraction: Date
}

interface ConversationTurn {
  timestamp: Date
  userMessage: string
  botResponse: string
  intent: Intent
  entities: Entity[]
  successful: boolean
}

enum FlowState {
  GREETING = 'greeting',
  PROFILE_COLLECTION = 'profile_collection',
  QUERY_PROCESSING = 'query_processing',
  SCHEME_RECOMMENDATION = 'scheme_recommendation',
  APPLICATION_GUIDANCE = 'application_guidance',
  FEEDBACK_COLLECTION = 'feedback_collection',
  ERROR_RECOVERY = 'error_recovery'
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, I need to analyze the acceptance criteria from the requirements to determine which ones are testable as properties.

### Property 1: Message Round-trip Reliability
*For any* message sent by a citizen to the chatbot, the WhatsApp Gateway should receive, process, and deliver a response back to the citizen
**Validates: Requirements 1.1, 1.2**

### Property 2: Message Queue Resilience  
*For any* message when WhatsApp connection is temporarily unavailable, the system should queue the message and successfully deliver it when connection is restored
**Validates: Requirements 1.3**

### Property 3: Media Type Support
*For any* supported message type (text, image, document), the WhatsApp Gateway should be able to process and handle it correctly
**Validates: Requirements 1.4**

### Property 4: Response Time Compliance
*For any* citizen-initiated contact under normal conditions, the chatbot should respond within 30 seconds
**Validates: Requirements 1.5**

### Property 5: Query Processing Completeness
*For any* text query from a citizen, the Query Processor should extract intent and relevant entities or request clarification if ambiguous
**Validates: Requirements 2.1, 2.2**

### Property 6: Language Robustness
*For any* colloquial language or regional terms in supported languages, the Query Processor should understand the meaning or provide helpful guidance
**Validates: Requirements 2.3, 2.4, 2.5**

### Property 7: Language Consistency
*For any* message in a supported language, the Multilingual Handler should detect the language and respond in the same language
**Validates: Requirements 3.1, 3.3**

### Property 8: Translation Accuracy Preservation
*For any* scheme eligibility criteria, translating to different supported languages should preserve the logical meaning and accuracy
**Validates: Requirements 3.4**

### Property 9: Profile Collection Completeness
*For any* new citizen, the chatbot should collect exactly the necessary profile information (age, location, income bracket, family size, occupation category) with explanations for sensitive data
**Validates: Requirements 4.1, 4.2, 4.3**

### Property 10: Data Security Compliance
*For any* user profile data, it should be stored with encryption and only collected when necessary for scheme matching
**Validates: Requirements 4.4, 9.1, 9.2**

### Property 11: Profile Update Capability
*For any* citizen with an existing profile, they should be able to modify their information through conversational interaction
**Validates: Requirements 4.5**

### Property 12: Comprehensive Eligibility Evaluation
*For any* citizen with a complete profile, the Eligibility Engine should evaluate all schemes using rule-based logic and provide clear explanations for decisions
**Validates: Requirements 5.1, 5.2, 5.4**

### Property 13: Scheme Ranking Consistency
*For any* set of matching schemes for a citizen, they should be ranked by relevance and benefit amount in a consistent manner
**Validates: Requirements 5.3**

### Property 14: Dynamic Re-evaluation
*For any* change in eligibility criteria, existing user profiles should be re-evaluated against the updated rules
**Validates: Requirements 5.5**

### Property 15: Database Integrity and Completeness
*For any* scheme in the database, it should contain all required fields (eligibility criteria, benefits, application process, required documents) and proper categorization
**Validates: Requirements 6.1, 6.4, 6.5**

### Property 16: Version History Maintenance
*For any* scheme information update, the system should maintain a complete version history
**Validates: Requirements 6.2**

### Property 17: Rule Structure Compatibility
*For any* eligibility rule in the database, it should be in a format that can be processed by the Eligibility Engine
**Validates: Requirements 6.3**

### Property 18: Conversational Context Management
*For any* multi-turn conversation, the chatbot should maintain context and understand follow-up questions in relation to previous messages
**Validates: Requirements 7.2, 7.3**

### Property 19: Guidance and Navigation
*For any* citizen query about schemes, the chatbot should provide relevant options, clear menus when choices are needed, and summarize when conversations become lengthy
**Validates: Requirements 7.1, 7.4, 7.5**

### Property 20: Bandwidth Optimization
*For any* response, the chatbot should prioritize text-based communication, use concise structured format for scheme information, and compress media before sending
**Validates: Requirements 8.1, 8.2, 8.3**

### Property 21: Network Resilience
*For any* poor network conditions, the chatbot should provide essential information first and function effectively with message delays up to 60 seconds
**Validates: Requirements 8.4, 8.5**

### Property 22: Data Privacy Protection
*For any* user information, it should not be shared with third parties without explicit consent and should be deletable within 24 hours upon request
**Validates: Requirements 9.3, 9.4**

### Property 23: Application Guidance Completeness
*For any* scheme a citizen expresses interest in, the chatbot should provide detailed application instructions, required documents, contact information, processing timeline, and online links where available
**Validates: Requirements 10.1, 10.2, 10.3, 10.4, 10.5**

### Property 24: Feedback and Analytics Collection
*For any* completed conversation, the system should request optional feedback, log interaction patterns, handle error reports, track successful applications, and generate regular performance reports
**Validates: Requirements 11.1, 11.2, 11.3, 11.4, 11.5**

### Property 25: Error Handling and Recovery
*For any* system error, the chatbot should provide helpful error messages with alternatives, communicate service unavailability with recovery estimates, fall back to menu-driven interaction when AI fails, retry operations up to 3 times, and alert administrators for critical errors
**Validates: Requirements 12.1, 12.2, 12.3, 12.4, 12.5**

## Error Handling

The system implements comprehensive error handling at multiple levels:

### Communication Layer Errors
- **WhatsApp API Failures**: Automatic retry with exponential backoff, message queuing during outages
- **Network Timeouts**: Graceful degradation with cached responses where possible
- **Rate Limiting**: Intelligent throttling and priority queuing for critical messages

### Processing Layer Errors
- **NLP Failures**: Fallback to menu-driven interaction with predefined options
- **Translation Errors**: Fallback to original language with apology message
- **Eligibility Engine Errors**: Return cached results if available, otherwise provide general guidance

### Data Layer Errors
- **Database Unavailability**: Serve from cache, inform users of temporary limitations
- **Data Corruption**: Automatic validation and repair procedures
- **Consistency Errors**: Transaction rollback and administrator alerts

### User Experience Errors
- **Conversation Timeouts**: Graceful session resumption with context preservation
- **Misunderstood Queries**: Progressive clarification with examples
- **Dead-end Conversations**: Proactive suggestions and human handoff options

## Testing Strategy

The testing approach combines unit testing for specific scenarios with property-based testing for comprehensive coverage of system behaviors.

### Unit Testing Focus
- **Integration Points**: WhatsApp API integration, database connections, external service calls
- **Edge Cases**: Empty profiles, malformed messages, unsupported languages
- **Error Conditions**: Network failures, service unavailability, invalid data
- **Specific Examples**: Known good/bad eligibility scenarios, sample conversations

### Property-Based Testing Configuration
- **Framework**: Use Hypothesis (Python) or fast-check (TypeScript) for property-based testing
- **Test Iterations**: Minimum 100 iterations per property test to ensure comprehensive coverage
- **Data Generation**: Custom generators for user profiles, schemes, messages, and conversation contexts
- **Shrinking**: Automatic test case minimization to find simplest failing examples

### Property Test Implementation
Each correctness property must be implemented as a property-based test with the following structure:
- **Test Tag**: **Feature: government-schemes-chatbot, Property {number}: {property_text}**
- **Generator Strategy**: Define appropriate data generators for the property domain
- **Assertion Logic**: Implement the universal quantification as test assertions
- **Failure Analysis**: Include detailed logging for property violations

### Test Environment Requirements
- **Isolated Database**: Separate test database with controlled scheme data
- **Mock External Services**: WhatsApp API simulator, translation service mocks
- **Performance Monitoring**: Response time measurement and analysis
- **Multilingual Testing**: Automated testing across all supported languages

### Continuous Testing
- **Regression Testing**: Full property test suite on every deployment
- **Performance Testing**: Regular load testing with realistic user patterns
- **Security Testing**: Automated vulnerability scanning and penetration testing
- **Accessibility Testing**: Multilingual functionality and low-bandwidth simulation