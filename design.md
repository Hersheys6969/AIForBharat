# StudySathi Enterprise - System Design Document

## 1. Architecture Overview

### 1.1 High-Level Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   Next.js App   │    │   Amazon API     │    │  AWS Lambda     │
│  (App Router)   │◄──►│    Gateway       │◄──►│   Functions     │
│ AWS Amplify     │    │  (REST API)      │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
         │                        │                       │
         │                        │                       │
         ▼                        ▼                       ▼
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│  Amazon Cognito │    │   Amazon S3      │    │   DynamoDB      │
│  (User Pools)   │    │ (PDF Storage)    │    │ (Single Table)  │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                       │
                                │                       │
                                ▼                       ▼
                    ┌──────────────────┐    ┌─────────────────┐
                    │  Amazon Bedrock  │    │ Amazon Comprehend│
                    │ (Quiz Generation)│    │(Weakness Analysis)│
                    └──────────────────┘    └─────────────────┘
```

### 1.2 Technology Stack

**Frontend Layer:**
- **Framework:** Next.js 14+ with App Router
- **Authentication:** AWS Amplify Client v6
- **Styling:** Tailwind CSS
- **State Management:** React Context + useReducer
- **Deployment:** AWS Amplify Hosting

**API Layer:**
- **Gateway:** Amazon API Gateway (REST API)
- **Authentication:** Cognito User Pool Authorizer
- **CORS:** Configured for Next.js domain
- **Rate Limiting:** 1000 requests/minute per user

**Compute Layer:**
- **Runtime:** AWS Lambda (Node.js 20.x)
- **Architecture:** Serverless functions per domain
- **Memory:** 512MB - 3008MB based on function complexity
- **Timeout:** 30 seconds for API functions, 15 minutes for background processing

**Data Layer:**
- **Primary Database:** Amazon DynamoDB (Single Table Design)
- **File Storage:** Amazon S3 with user-specific prefixes
- **Caching:** DynamoDB DAX for read-heavy operations

**AI/ML Services:**
- **Content Generation:** Amazon Bedrock (Claude/Titan models)
- **NLP Analysis:** Amazon Comprehend
- **Text Extraction:** Amazon Textract (for PDF processing)

## 2. DynamoDB Single Table Schema

### 2.1 Table Configuration

**Table Name:** `StudySathi-Enterprise`
**Billing Mode:** On-Demand
**Partition Key:** `PK` (String)
**Sort Key:** `SK` (String)

### 2.2 Access Patterns & Schema Design

```typescript
// Base Item Structure
interface BaseItem {
  PK: string;           // Partition Key
  SK: string;           // Sort Key
  GSI1PK?: string;      // Global Secondary Index 1 PK
  GSI1SK?: string;      // Global Secondary Index 1 SK
  EntityType: string;   // Item type identifier
  CreatedAt: string;    // ISO timestamp
  UpdatedAt: string;    // ISO timestamp
  TTL?: number;         // Optional TTL for temporary data
}
```

### 2.3 Entity Patterns

#### User Profile
```typescript
interface UserProfile extends BaseItem {
  PK: `USER#${cognito_sub_id}`;
  SK: "PROFILE";
  EntityType: "USER_PROFILE";
  Email: string;
  Name: string;
  Grade: "10" | "12";
  StateBoard: string;
  PreferredSubjects: string[];
  RegistrationDate: string;
  LastLoginAt: string;
  IsActive: boolean;
}
```

#### Quiz Results
```typescript
interface QuizResult extends BaseItem {
  PK: `USER#${cognito_sub_id}`;
  SK: `QUIZ#${timestamp}#${quiz_id}`;
  EntityType: "QUIZ_RESULT";
  GSI1PK: `QUIZ#${quiz_id}`;
  GSI1SK: `USER#${cognito_sub_id}`;
  QuizId: string;
  Subject: string;
  Chapter: string;
  TotalQuestions: number;
  CorrectAnswers: number;
  Score: number;
  TimeTaken: number; // seconds
  Questions: QuizQuestion[];
  CompletedAt: string;
  SourcePdfId?: string;
}

interface QuizQuestion {
  QuestionId: string;
  Question: string;
  Options: string[];
  CorrectAnswer: number;
  UserAnswer: number;
  IsCorrect: boolean;
  Topic: string;
  Difficulty: "easy" | "medium" | "hard";
}
```

#### Flashcard Sets
```typescript
interface FlashcardSet extends BaseItem {
  PK: `USER#${cognito_sub_id}`;
  SK: `FLASHCARD#${subject}#${chapter_id}`;
  EntityType: "FLASHCARD_SET";
  GSI1PK: `FLASHCARD#${subject}`;
  GSI1SK: `USER#${cognito_sub_id}`;
  Subject: string;
  Chapter: string;
  Title: string;
  Description: string;
  Cards: FlashCard[];
  TotalCards: number;
  MasteredCards: number;
  LastReviewedAt: string;
  NextReviewAt: string;
  SourcePdfId?: string;
}

interface FlashCard {
  CardId: string;
  Front: string;
  Back: string;
  Difficulty: number; // 1-5
  ReviewCount: number;
  LastReviewed: string;
  NextReview: string;
  IsMastered: boolean;
}
```

#### Weakness Analysis
```typescript
interface WeaknessProfile extends BaseItem {
  PK: `USER#${cognito_sub_id}`;
  SK: `WEAKNESS#${subject_id}`;
  EntityType: "WEAKNESS_PROFILE";
  GSI1PK: `WEAKNESS#${subject_id}`;
  GSI1SK: `USER#${cognito_sub_id}`;
  Subject: string;
  WeakTopics: WeakTopic[];
  OverallMastery: number; // 0-100
  LastAnalyzedAt: string;
  RecommendedActions: string[];
}

interface WeakTopic {
  Topic: string;
  SubTopics: string[];
  ErrorCount: number;
  TotalAttempts: number;
  WeaknessScore: number; // 0-100
  FirstIdentified: string;
  LastOccurrence: string;
  RecommendedResources: string[];
}
```

#### PDF Documents
```typescript
interface PdfDocument extends BaseItem {
  PK: `USER#${cognito_sub_id}`;
  SK: `PDF#${upload_timestamp}#${file_id}`;
  EntityType: "PDF_DOCUMENT";
  GSI1PK: `PDF#${subject}`;
  GSI1SK: `USER#${cognito_sub_id}`;
  FileId: string;
  FileName: string;
  Subject: string;
  Chapter?: string;
  S3Key: string;
  S3Bucket: string;
  FileSize: number;
  ProcessingStatus: "pending" | "processing" | "completed" | "failed";
  ExtractedText?: string;
  GeneratedQuizzes: string[]; // Quiz IDs
  GeneratedFlashcards: string[]; // Flashcard Set IDs
  UploadedAt: string;
  ProcessedAt?: string;
}
```

#### Chat Sessions
```typescript
interface ChatSession extends BaseItem {
  PK: `USER#${cognito_sub_id}`;
  SK: `CHAT#${session_timestamp}`;
  EntityType: "CHAT_SESSION";
  SessionId: string;
  Title: string;
  Context: "textbook" | "internet";
  Messages: ChatMessage[];
  SourcePdfIds: string[];
  CreatedAt: string;
  LastMessageAt: string;
  IsActive: boolean;
}

interface ChatMessage {
  MessageId: string;
  Role: "user" | "assistant";
  Content: string;
  Timestamp: string;
  Sources?: string[];
  TokensUsed?: number;
}
```

### 2.4 Global Secondary Indexes

**GSI1: Subject-based queries**
- **Partition Key:** GSI1PK
- **Sort Key:** GSI1SK
- **Use Cases:** Find all quizzes for a subject, get subject-wise weakness analysis

## 3. API Endpoints

### 3.1 Authentication Endpoints

```typescript
// Handled by AWS Amplify + Cognito - No custom endpoints needed
// POST /auth/signup - Cognito handles
// POST /auth/signin - Cognito handles  
// POST /auth/signout - Cognito handles
// POST /auth/refresh - Cognito handles
```

### 3.2 User Management

```typescript
// GET /api/user/profile
// Response: UserProfile
interface GetUserProfileResponse {
  profile: UserProfile;
  stats: {
    totalQuizzes: number;
    averageScore: number;
    totalFlashcards: number;
    weaknessCount: number;
  };
}

// PUT /api/user/profile
// Request: Partial<UserProfile>
// Response: UserProfile

// GET /api/user/dashboard
interface DashboardResponse {
  conceptMastery: {
    subject: string;
    mastery: number;
    trend: "up" | "down" | "stable";
  }[];
  recentActivity: {
    type: "quiz" | "flashcard" | "chat";
    title: string;
    timestamp: string;
    score?: number;
  }[];
  recommendedReading: {
    topic: string;
    reason: string;
    resources: string[];
  }[];
  weaknessAreas: {
    subject: string;
    topics: string[];
    severity: "high" | "medium" | "low";
  }[];
}
```

### 3.3 PDF Management

```typescript
// POST /api/pdf/upload
// Request: multipart/form-data with file and metadata
interface UploadPdfRequest {
  file: File;
  subject: string;
  chapter?: string;
  title: string;
}
interface UploadPdfResponse {
  fileId: string;
  uploadUrl: string; // Pre-signed S3 URL
  processingStatus: "pending";
}

// GET /api/pdf/list
interface ListPdfsResponse {
  documents: PdfDocument[];
  totalCount: number;
}

// GET /api/pdf/{fileId}/status
interface PdfStatusResponse {
  fileId: string;
  status: "pending" | "processing" | "completed" | "failed";
  extractedText?: string;
  generatedContent?: {
    quizzes: string[];
    flashcards: string[];
  };
}

// DELETE /api/pdf/{fileId}
// Response: { success: boolean }
```

### 3.4 Quiz Management

```typescript
// POST /api/quiz/generate
interface GenerateQuizRequest {
  sourceType: "pdf" | "topic";
  sourceId?: string; // PDF ID if sourceType is "pdf"
  topic?: string; // Topic name if sourceType is "topic"
  subject: string;
  difficulty: "easy" | "medium" | "hard";
  questionCount: number; // 5-20
}
interface GenerateQuizResponse {
  quizId: string;
  questions: QuizQuestion[];
  estimatedTime: number; // minutes
}

// POST /api/quiz/{quizId}/submit
interface SubmitQuizRequest {
  answers: {
    questionId: string;
    selectedAnswer: number;
  }[];
  timeTaken: number; // seconds
}
interface SubmitQuizResponse {
  score: number;
  correctAnswers: number;
  totalQuestions: number;
  results: {
    questionId: string;
    isCorrect: boolean;
    correctAnswer: number;
    explanation: string;
  }[];
  weaknessesDetected: string[];
}

// GET /api/quiz/history
interface QuizHistoryResponse {
  quizzes: QuizResult[];
  stats: {
    totalQuizzes: number;
    averageScore: number;
    bestScore: number;
    recentTrend: "improving" | "declining" | "stable";
  };
}
```

### 3.5 Flashcard Management

```typescript
// POST /api/flashcards/generate
interface GenerateFlashcardsRequest {
  sourceType: "pdf" | "topic";
  sourceId?: string;
  topic?: string;
  subject: string;
  cardCount: number; // 10-50
}
interface GenerateFlashcardsResponse {
  setId: string;
  cards: FlashCard[];
  nextReviewAt: string;
}

// GET /api/flashcards/sets
interface FlashcardSetsResponse {
  sets: FlashcardSet[];
  totalCards: number;
  masteredCards: number;
}

// POST /api/flashcards/{setId}/review
interface ReviewFlashcardsRequest {
  reviews: {
    cardId: string;
    difficulty: number; // 1-5 (1=easy, 5=hard)
    timeSpent: number; // seconds
  }[];
}
interface ReviewFlashcardsResponse {
  updatedCards: FlashCard[];
  nextReviewAt: string;
  masteryProgress: number; // 0-100
}

// GET /api/flashcards/due
interface DueFlashcardsResponse {
  dueCards: {
    setId: string;
    setTitle: string;
    dueCount: number;
    cards: FlashCard[];
  }[];
  totalDue: number;
}
```

### 3.6 Chat System

```typescript
// POST /api/chat/sessions
interface CreateChatSessionRequest {
  title: string;
  context: "textbook" | "internet";
  sourcePdfIds?: string[];
}
interface CreateChatSessionResponse {
  sessionId: string;
  title: string;
  context: string;
}

// POST /api/chat/{sessionId}/message
interface SendMessageRequest {
  message: string;
  context?: "textbook" | "internet";
}
interface SendMessageResponse {
  messageId: string;
  response: string;
  sources?: string[];
  tokensUsed: number;
}

// GET /api/chat/sessions
interface ChatSessionsResponse {
  sessions: ChatSession[];
  totalSessions: number;
}

// GET /api/chat/{sessionId}/messages
interface ChatMessagesResponse {
  messages: ChatMessage[];
  sessionInfo: {
    title: string;
    context: string;
    createdAt: string;
  };
}
```

### 3.7 Analytics & Weakness Detection

```typescript
// GET /api/analytics/weakness-profile
interface WeaknessProfileResponse {
  subjects: WeaknessProfile[];
  overallStats: {
    totalWeaknesses: number;
    improvingAreas: number;
    criticalAreas: number;
  };
  recommendations: {
    priority: "high" | "medium" | "low";
    topic: string;
    subject: string;
    suggestedActions: string[];
    estimatedStudyTime: number; // hours
  }[];
}

// GET /api/analytics/progress
interface ProgressAnalyticsResponse {
  timeRange: "week" | "month" | "quarter";
  quizPerformance: {
    date: string;
    averageScore: number;
    quizCount: number;
  }[];
  subjectMastery: {
    subject: string;
    currentMastery: number;
    previousMastery: number;
    trend: "up" | "down" | "stable";
  }[];
  studyTime: {
    date: string;
    minutes: number;
    activities: {
      quiz: number;
      flashcard: number;
      chat: number;
    };
  }[];
}
```

## 4. Component Logic & Data Flow

### 4.1 Quiz Result Processing & Weakness Analysis

```typescript
// Lambda Function: quiz-result-processor
export const handler = async (event: DynamoDBStreamEvent) => {
  for (const record of event.Records) {
    if (record.eventName === 'INSERT' && 
        record.dynamodb?.NewImage?.EntityType?.S === 'QUIZ_RESULT') {
      
      const quizResult = unmarshall(record.dynamodb.NewImage);
      await processQuizResult(quizResult);
    }
  }
};

async function processQuizResult(quizResult: QuizResult) {
  // 1. Extract incorrect answers
  const incorrectAnswers = quizResult.Questions.filter(q => !q.IsCorrect);
  
  if (incorrectAnswers.length === 0) return;
  
  // 2. Prepare text for Comprehend analysis
  const analysisText = incorrectAnswers.map(q => 
    `Question: ${q.Question}\nTopic: ${q.Topic}\nContext: ${quizResult.Subject} - ${quizResult.Chapter}`
  ).join('\n\n');
  
  // 3. Call Amazon Comprehend for key phrase extraction
  const comprehendResult = await comprehend.detectKeyPhrases({
    Text: analysisText,
    LanguageCode: 'en'
  }).promise();
  
  // 4. Extract and categorize weakness topics
  const weaknessTopics = comprehendResult.KeyPhrases
    ?.filter(phrase => phrase.Score > 0.8)
    .map(phrase => phrase.Text)
    .filter(text => isRelevantTopic(text, quizResult.Subject));
  
  // 5. Update user's weakness profile
  await updateWeaknessProfile(quizResult.PK, quizResult.Subject, {
    topics: weaknessTopics,
    incorrectCount: incorrectAnswers.length,
    totalQuestions: quizResult.TotalQuestions,
    timestamp: quizResult.CompletedAt
  });
  
  // 6. Generate recommendations
  await generateRecommendations(quizResult.PK, weaknessTopics, quizResult.Subject);
}
```

### 4.2 PDF Processing Pipeline

```typescript
// Lambda Function: pdf-processor
export const handler = async (event: S3Event) => {
  for (const record of event.Records) {
    const bucket = record.s3.bucket.name;
    const key = record.s3.object.key;
    
    // Extract userId from S3 key: uploads/{userId}/{fileId}.pdf
    const [, userId, fileId] = key.split('/');
    
    try {
      // 1. Update processing status
      await updatePdfStatus(userId, fileId, 'processing');
      
      // 2. Extract text using Textract
      const textractResult = await textract.detectDocumentText({
        Document: { S3Object: { Bucket: bucket, Name: key } }
      }).promise();
      
      const extractedText = extractTextFromTextract(textractResult);
      
      // 3. Store extracted text
      await storePdfText(userId, fileId, extractedText);
      
      // 4. Generate initial content (async)
      await generateInitialContent(userId, fileId, extractedText);
      
      // 5. Update status to completed
      await updatePdfStatus(userId, fileId, 'completed');
      
    } catch (error) {
      await updatePdfStatus(userId, fileId, 'failed');
      throw error;
    }
  }
};

async function generateInitialContent(userId: string, fileId: string, text: string) {
  // Generate sample quiz
  const quizPrompt = `Generate 5 multiple choice questions from this text: ${text.substring(0, 2000)}`;
  const quizResult = await bedrock.invokeModel({
    modelId: 'anthropic.claude-3-sonnet-20240229-v1:0',
    body: JSON.stringify({
      anthropic_version: "bedrock-2023-05-31",
      messages: [{ role: "user", content: quizPrompt }],
      max_tokens: 2000
    })
  }).promise();
  
  // Generate sample flashcards
  const flashcardPrompt = `Generate 10 flashcards from this text: ${text.substring(0, 2000)}`;
  const flashcardResult = await bedrock.invokeModel({
    modelId: 'anthropic.claude-3-sonnet-20240229-v1:0',
    body: JSON.stringify({
      anthropic_version: "bedrock-2023-05-31",
      messages: [{ role: "user", content: flashcardPrompt }],
      max_tokens: 2000
    })
  }).promise();
  
  // Store generated content
  await storeGeneratedContent(userId, fileId, {
    quiz: JSON.parse(quizResult.body).content[0].text,
    flashcards: JSON.parse(flashcardResult.body).content[0].text
  });
}
```

### 4.3 Real-time Chat with RAG

```typescript
// Lambda Function: chat-handler
export const handler = async (event: APIGatewayProxyEvent) => {
  const { sessionId } = event.pathParameters!;
  const { message, context } = JSON.parse(event.body!);
  const userId = event.requestContext.authorizer!.claims.sub;
  
  // 1. Retrieve chat session and context
  const session = await getChatSession(userId, sessionId);
  const contextDocuments = await getContextDocuments(userId, session.SourcePdfIds);
  
  // 2. Prepare context for RAG
  let systemPrompt = "You are a helpful AI tutor for Indian State Board students.";
  let contextText = "";
  
  if (context === "textbook" && contextDocuments.length > 0) {
    contextText = contextDocuments.map(doc => doc.ExtractedText).join('\n\n');
    systemPrompt += ` Use the following textbook content as your primary reference:\n\n${contextText}`;
  }
  
  // 3. Get chat history for context
  const chatHistory = session.Messages.slice(-10); // Last 10 messages
  
  // 4. Call Bedrock for response
  const messages = [
    { role: "system", content: systemPrompt },
    ...chatHistory.map(msg => ({ role: msg.Role, content: msg.Content })),
    { role: "user", content: message }
  ];
  
  const response = await bedrock.invokeModel({
    modelId: 'anthropic.claude-3-sonnet-20240229-v1:0',
    body: JSON.stringify({
      anthropic_version: "bedrock-2023-05-31",
      messages,
      max_tokens: 1000
    })
  }).promise();
  
  const aiResponse = JSON.parse(response.body).content[0].text;
  
  // 5. Store messages
  await storeChatMessages(userId, sessionId, [
    { role: "user", content: message },
    { role: "assistant", content: aiResponse }
  ]);
  
  return {
    statusCode: 200,
    body: JSON.stringify({
      messageId: generateId(),
      response: aiResponse,
      sources: context === "textbook" ? session.SourcePdfIds : [],
      tokensUsed: JSON.parse(response.body).usage?.total_tokens || 0
    })
  };
};
```

### 4.4 Spaced Repetition Algorithm

```typescript
// Lambda Function: flashcard-scheduler
export const handler = async (event: ScheduledEvent) => {
  // Run daily to update due flashcards
  const allUsers = await getAllActiveUsers();
  
  for (const user of allUsers) {
    await updateFlashcardSchedules(user.PK);
  }
};

async function updateFlashcardSchedules(userId: string) {
  const flashcardSets = await getFlashcardSets(userId);
  
  for (const set of flashcardSets) {
    const updatedCards = set.Cards.map(card => {
      if (new Date(card.NextReview) <= new Date()) {
        // Card is due for review
        return {
          ...card,
          NextReview: calculateNextReview(card.Difficulty, card.ReviewCount)
        };
      }
      return card;
    });
    
    if (updatedCards.some((card, index) => card.NextReview !== set.Cards[index].NextReview)) {
      await updateFlashcardSet(userId, set.SK, { Cards: updatedCards });
    }
  }
}

function calculateNextReview(difficulty: number, reviewCount: number): string {
  // SM-2 Algorithm implementation
  const intervals = [1, 6, 1]; // days
  let interval: number;
  
  if (reviewCount === 0) {
    interval = 1;
  } else if (reviewCount === 1) {
    interval = 6;
  } else {
    const previousInterval = intervals[Math.min(reviewCount - 1, intervals.length - 1)];
    const easeFactor = Math.max(1.3, 2.5 - (5 - difficulty) * 0.1);
    interval = Math.round(previousInterval * easeFactor);
  }
  
  const nextReview = new Date();
  nextReview.setDate(nextReview.getDate() + interval);
  return nextReview.toISOString();
}
```

## 5. Security & Performance Considerations

### 5.1 Security Measures

**Authentication & Authorization:**
- All API endpoints require valid Cognito JWT tokens
- User ID extracted from JWT claims, never from request parameters
- API Gateway handles token validation before Lambda execution

**Data Protection:**
- All DynamoDB items include user ID in partition key
- S3 objects stored with user-specific prefixes
- Pre-signed URLs for secure file uploads with expiration

**Input Validation:**
- All Lambda functions validate input schemas
- SQL injection prevention through parameterized queries
- XSS prevention through output encoding

### 5.2 Performance Optimizations

**Database:**
- Single table design reduces cross-table joins
- GSI for efficient subject-based queries
- DynamoDB DAX for read-heavy operations

**Caching Strategy:**
- API Gateway response caching for static data
- Lambda function warm-up to reduce cold starts
- CloudFront CDN for static assets

**Scalability:**
- Auto-scaling Lambda functions based on demand
- DynamoDB on-demand billing for variable workloads
- S3 for unlimited file storage

## 6. Monitoring & Observability

### 6.1 Metrics & Alarms

**Application Metrics:**
- API response times and error rates
- Lambda function duration and memory usage
- DynamoDB read/write capacity utilization
- Cognito authentication success/failure rates

**Business Metrics:**
- Daily active users
- Quiz completion rates
- Average session duration
- Content generation success rates

### 6.2 Logging Strategy

**Structured Logging:**
- All Lambda functions use structured JSON logging
- Correlation IDs for request tracing
- User actions logged for audit purposes
- Error tracking with stack traces

**Log Aggregation:**
- CloudWatch Logs for centralized logging
- Log retention policies for cost optimization
- Automated alerting for critical errors

This design provides a comprehensive, scalable, and secure foundation for StudySathi Enterprise, leveraging AWS services effectively while maintaining clear separation of concerns and optimal performance characteristics.