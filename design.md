# Design Document: AI Coach Platform

## Overview

The AI Coach Platform is a document-driven coaching system that leverages vector embeddings and large language models to provide intelligent, contextual guidance. The system follows a microservices-inspired architecture with clear separation between document processing, embedding generation, vector search, and chat interfaces.

The platform operates on a simple but effective pipeline: documents are ingested and chunked, embeddings are generated using OpenRouter's API, chunks are stored with their vectors in a local JSON store, and user queries trigger similarity searches to find relevant context for AI-powered coaching responses.

## Architecture

The system follows a layered architecture with the following components:

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[Web Interface]
        Chat[Chat Component]
        Upload[Upload Component]
    end
    
    subgraph "API Layer"
        API[Express API Server]
        Routes[Route Handlers]
    end
    
    subgraph "Business Logic Layer"
        DocProc[Document Processor]
        EmbedGen[Embedding Generator]
        VectorSearch[Vector Search Engine]
        CoachAI[AI Coach Service]
    end
    
    subgraph "Data Layer"
        VectorStore[Vector Store]
        FileStore[File Storage]
        DocStore[docstore.json]
    end
    
    subgraph "External Services"
        OpenRouter[OpenRouter API]
    end
    
    UI --> API
    Chat --> API
    Upload --> API
    API --> Routes
    Routes --> DocProc
    Routes --> VectorSearch
    Routes --> CoachAI
    DocProc --> EmbedGen
    EmbedGen --> OpenRouter
    VectorSearch --> VectorStore
    CoachAI --> OpenRouter
    VectorStore --> DocStore
    DocProc --> FileStore
```

**Key Architectural Decisions:**

1. **Monolithic API Server**: Single Node.js/Express server handles all API endpoints for simplicity
2. **File-based Storage**: JSON file storage for MVP to eliminate database dependencies
3. **In-memory Vector Search**: Cosine similarity computed in-memory for fast retrieval
4. **Stateless Services**: All business logic components are stateless for easier scaling
5. **External AI Services**: Leverage OpenRouter for both embeddings and chat completions

## Components and Interfaces

### Document Processor

**Responsibilities:**
- Accept uploaded documents via multipart form data
- Extract text content from various document formats
- Split documents into semantically meaningful chunks
- Coordinate with Embedding Generator for vector creation

**Key Methods:**
```typescript
interface DocumentProcessor {
  processDocument(file: File): Promise<ProcessedDocument>
  chunkDocument(text: string): DocumentChunk[]
  validateFileFormat(file: File): boolean
}

interface ProcessedDocument {
  id: string
  filename: string
  chunks: DocumentChunk[]
  metadata: DocumentMetadata
}

interface DocumentChunk {
  id: string
  documentId: string
  text: string
  chunkIndex: number
  embedding?: number[]
}
```

### Embedding Generator

**Responsibilities:**
- Generate vector embeddings using OpenRouter API
- Handle API rate limiting and retry logic
- Batch process multiple chunks efficiently
- Cache embeddings to avoid redundant API calls

**Key Methods:**
```typescript
interface EmbeddingGenerator {
  generateEmbedding(text: string): Promise<number[]>
  generateBatchEmbeddings(texts: string[]): Promise<number[][]>
  validateEmbeddingResponse(response: any): boolean
}
```

### Vector Store

**Responsibilities:**
- Persist document chunks and embeddings to docstore.json
- Load existing data on system startup
- Provide atomic write operations
- Maintain referential integrity between documents and chunks

**Key Methods:**
```typescript
interface VectorStore {
  saveChunk(chunk: DocumentChunk): Promise<void>
  loadAllChunks(): Promise<DocumentChunk[]>
  findChunksByDocument(documentId: string): Promise<DocumentChunk[]>
  deleteDocument(documentId: string): Promise<void>
}

interface DocStoreFormat {
  documents: ProcessedDocument[]
  chunks: DocumentChunk[]
  metadata: {
    version: string
    lastUpdated: string
    totalDocuments: number
    totalChunks: number
  }
}
```

### Vector Search Engine

**Responsibilities:**
- Compute cosine similarity between query and stored embeddings
- Rank results by similarity score
- Filter results by minimum similarity threshold
- Return top-k most relevant chunks

**Key Methods:**
```typescript
interface VectorSearchEngine {
  search(queryEmbedding: number[], topK: number): Promise<SearchResult[]>
  cosineSimilarity(vectorA: number[], vectorB: number[]): number
  setMinimumThreshold(threshold: number): void
}

interface SearchResult {
  chunk: DocumentChunk
  similarity: number
  documentMetadata: DocumentMetadata
}
```

### AI Coach Service

**Responsibilities:**
- Generate coaching responses using OpenRouter chat models
- Incorporate relevant document chunks as context
- Maintain conversation history and context
- Format responses with source attribution

**Key Methods:**
```typescript
interface AICoachService {
  generateResponse(query: string, context: DocumentChunk[]): Promise<CoachResponse>
  buildPrompt(query: string, context: DocumentChunk[]): string
  formatResponse(response: string, sources: DocumentChunk[]): CoachResponse
}

interface CoachResponse {
  message: string
  sources: SourceReference[]
  conversationId: string
}

interface SourceReference {
  documentName: string
  chunkId: string
  relevanceScore: number
}
```

### API Server

**Responsibilities:**
- Handle HTTP requests and responses
- Validate request parameters and payloads
- Coordinate between business logic components
- Implement CORS and security headers

**Key Endpoints:**
```typescript
// Document Management
POST /api/documents/upload
GET /api/documents
GET /api/documents/:id
DELETE /api/documents/:id

// Chat Interface
POST /api/chat/message
GET /api/chat/history/:conversationId

// System Status
GET /api/health
GET /api/status
```

## Data Models

### Document Models

```typescript
interface DocumentMetadata {
  id: string
  filename: string
  originalSize: number
  mimeType: string
  uploadedAt: string
  processedAt?: string
  chunkCount: number
  status: 'uploading' | 'processing' | 'completed' | 'failed'
}

interface DocumentChunk {
  id: string
  documentId: string
  text: string
  chunkIndex: number
  startPosition: number
  endPosition: number
  embedding: number[]
  createdAt: string
}
```

### Chat Models

```typescript
interface ChatMessage {
  id: string
  conversationId: string
  role: 'user' | 'assistant'
  content: string
  timestamp: string
  sources?: SourceReference[]
}

interface Conversation {
  id: string
  userId?: string
  messages: ChatMessage[]
  createdAt: string
  lastActivity: string
}
```

### Storage Models

```typescript
interface DocStoreData {
  version: string
  documents: {
    [documentId: string]: DocumentMetadata
  }
  chunks: {
    [chunkId: string]: DocumentChunk
  }
  conversations: {
    [conversationId: string]: Conversation
  }
  metadata: {
    totalDocuments: number
    totalChunks: number
    lastBackup?: string
  }
}
```

## Error Handling

### Error Categories

1. **Validation Errors**: Invalid file formats, missing parameters, malformed requests
2. **Processing Errors**: Document parsing failures, chunking errors
3. **External Service Errors**: OpenRouter API failures, network timeouts
4. **Storage Errors**: File system issues, JSON parsing errors
5. **Search Errors**: Embedding mismatches, similarity computation failures

### Error Response Format

```typescript
interface ErrorResponse {
  error: {
    code: string
    message: string
    details?: any
    timestamp: string
    requestId: string
  }
}
```

### Retry Strategies

- **OpenRouter API Calls**: Exponential backoff with jitter (1s, 2s, 4s, 8s max)
- **File Operations**: Immediate retry once, then fail
- **Embedding Generation**: Batch retry with reduced batch size
- **Vector Search**: No retry (fail fast for user experience)

## Testing Strategy

The AI Coach Platform will employ a dual testing approach combining unit tests for specific functionality and property-based tests for universal correctness properties.

**Unit Testing Focus:**
- API endpoint validation and error handling
- Document processing edge cases (empty files, corrupted formats)
- Vector similarity computation accuracy
- JSON storage operations and data integrity
- OpenRouter API integration and retry logic

**Property-Based Testing Focus:**
- Universal properties that must hold across all valid inputs
- Comprehensive input coverage through randomization
- Validation of core system invariants and behaviors

**Testing Configuration:**
- **Framework**: Jest for unit tests, fast-check for property-based testing
- **Coverage**: Minimum 80% code coverage for core business logic
- **Property Tests**: Minimum 100 iterations per property test
- **Integration**: GitHub Actions CI pipeline with automated test execution
- **Mocking**: Mock OpenRouter API calls for deterministic testing

**Test Organization:**
```
tests/
├── unit/
│   ├── document-processor.test.js
│   ├── embedding-generator.test.js
│   ├── vector-store.test.js
│   └── api-endpoints.test.js
├── property/
│   ├── document-chunking.property.test.js
│   ├── vector-search.property.test.js
│   └── data-persistence.property.test.js
└── integration/
    ├── end-to-end.test.js
    └── api-integration.test.js
```

Each property test will be tagged with comments referencing the design document property:
**Feature: ai-coach-platform, Property {number}: {property_text}**

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the prework analysis of acceptance criteria, the following correctness properties have been identified to validate the AI Coach Platform's behavior:

### Property 1: Document Processing Completeness
*For any* valid document uploaded to the system, the document should be successfully processed, split into appropriately-sized chunks, and both the original document and all chunks should be persistently stored and retrievable.
**Validates: Requirements 1.1, 1.2, 1.3**

### Property 2: Invalid Document Rejection
*For any* unsupported or invalid file format, the system should reject the upload and return a descriptive error message without storing any data.
**Validates: Requirements 1.4**

### Property 3: Embedding Generation Round Trip
*For any* document chunk created by the system, generating an embedding and storing it should result in both the chunk text and embedding vector being persistently stored and retrievable with referential integrity maintained.
**Validates: Requirements 2.1, 2.2**

### Property 4: Vector Search Ranking Consistency
*For any* user query and set of stored embeddings, the similarity search should return results ranked by cosine similarity in descending order, with the top-k most relevant chunks selected.
**Validates: Requirements 3.1, 3.2, 3.5**

### Property 5: Chat Message Persistence
*For any* message sent through the chat interface, the message should be added to the conversation history and remain accessible across subsequent interactions.
**Validates: Requirements 4.1, 4.5**

### Property 6: Context Integration
*For any* user query that has relevant document chunks above the similarity threshold, the AI coach response should incorporate those chunks as context and display source attribution.
**Validates: Requirements 4.2, 4.4**

### Property 7: API Error Handling
*For any* malformed API request, the server should return an appropriate HTTP status code and descriptive error message without causing system instability.
**Validates: Requirements 5.4**

### Property 8: Progress Indication
*For any* document processing operation, the system should display progress indicators to the user throughout the processing lifecycle.
**Validates: Requirements 6.4**

### Property 9: Data Persistence Integrity
*For any* system restart, all previously stored documents, chunks, embeddings, and conversation history should be successfully loaded from persistent storage with referential integrity maintained.
**Validates: Requirements 7.1, 7.2, 7.3**

### Property 10: Atomic Storage Operations
*For any* concurrent write operations to the vector store, the system should maintain data consistency and prevent corruption through atomic operations.
**Validates: Requirements 7.5**

### Property 11: Comprehensive Error Logging
*For any* error that occurs in the system, detailed error information should be logged with sufficient context for debugging, and user-facing error messages should be meaningful and helpful.
**Validates: Requirements 8.1, 8.3, 8.5**