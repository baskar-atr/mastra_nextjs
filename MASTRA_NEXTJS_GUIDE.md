# Mastra + Next.js Integration: Complete Guide

## Architecture Overview (The Big Picture)

```
┌─────────────────────────────────────────────────────────────┐
│                    FRONTEND (React)                          │
│              src/app/page.tsx (Chat UI)                      │
│          - Text input, message display                       │
│          - Sends user messages via HTTP                      │
└──────────────────┬──────────────────────────────────────────┘
                   │ HTTP POST/GET
                   ↓
┌─────────────────────────────────────────────────────────────┐
│              NEXT.JS API ROUTE (Backend)                     │
│           src/app/api/chat/route.ts                          │
│    - Receives user messages (REST endpoint)                  │
│    - Converts to streaming response                          │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ↓
┌─────────────────────────────────────────────────────────────┐
│         MASTRA FRAMEWORK (AI Engine)                         │
│    src/mastra/index.ts - Main orchestrator                   │
│                                                              │
│  ┌───────────────────────────────────────────────────┐     │
│  │ AGENTS (AI Workers)                               │     │
│  │ - weather-agent: NLP processor using LLM          │     │
│  │ - Reads user input, decides actions               │     │
│  └───────────────────────────────────────────────────┘     │
│                       ↓                                      │
│  ┌───────────────────────────────────────────────────┐     │
│  │ TOOLS (External Actions)                          │     │
│  │ - weatherTool: Calls weather APIs                 │     │
│  │ - Executes real-world operations                  │     │
│  └───────────────────────────────────────────────────┘     │
│                       ↓                                      │
│  ┌───────────────────────────────────────────────────┐     │
│  │ MEMORY (Conversation History)                     │     │
│  │ - Stores all messages in database                 │     │
│  │ - Retrieves previous context                      │     │
│  └───────────────────────────────────────────────────┘     │
│                       ↓                                      │
│  ┌───────────────────────────────────────────────────┐     │
│  │ STORAGE (Database)                                │     │
│  │ - LibSQLStore: Persists data to mastra.db         │     │
│  └───────────────────────────────────────────────────┘     │
└──────────────────┬──────────────────────────────────────────┘
                   │ Response
                   ↓
┌─────────────────────────────────────────────────────────────┐
│              FRONTEND (React)                                │
│          - Display AI response to user                       │
│          - Show tool calls (weather data, etc.)              │
└─────────────────────────────────────────────────────────────┘
```

---

## Step-by-Step E2E Flow

Let's walk through a real example: User asks **"What's the weather in New York?"**

### Step 1: Frontend Captures Input 🎯
```
User types: "What's the weather in New York?"
└─> page.tsx captures input
    └─> Click "Send" button
```

### Step 2: Frontend Sends to Backend 📤
```
POST /api/chat
{
  messages: [
    { role: "user", content: "What's the weather in New York?" }
  ]
}
```
The frontend uses the `useChat` hook from AI SDK to send HTTP request to your backend endpoint.

### Step 3: API Route Receives Request 🛬
In `src/app/api/chat/route.ts`, the `POST` handler:
- Receives the user message
- Extracts memory context (conversation history - thread ID, resource ID)
- Passes it to Mastra's `handleChatStream` function

### Step 4: Mastra Invokes Agent 🤖
In `src/mastra/index.ts`, the initialized Mastra instance:
- Loads the `weather-agent` (your AI worker)
- Passes the user message to the agent
- Agent processes input using the LLM (Groq's llama model)

### Step 5: Agent Decides What To Do 🧠
The `weather-agent.ts`:
- Reads the system instruction: "You are a helpful weather assistant..."
- Looks at available tools: `weatherTool`
- LLM interprets: "User wants weather for New York"
- LLM decides: "I need to call the weatherTool with location='New York'"

### Step 6: Tool Executes 🔧
The `weather-tool.ts`:
```
weatherTool.execute({ location: "New York" })
  ├─> Call geocoding API (convert city name to coordinates)
  ├─> Call weather API (get current conditions)
  └─> Return: { temperature: 45°F, humidity: 65%, windSpeed: 12mph, ... }
```

### Step 7: Memory Stores Conversation 💾
The Memory system:
- Stores user message: "What's the weather in New York?"
- Stores tool call: weatherTool was invoked
- Stores AI response: "The weather in New York is 45°F, partly cloudy..."
- Saves to database with threadId and resourceId (like a session ID)

### Step 8: Stream Response Back 📥
`src/app/api/chat/route.ts` returns:
```
Stream: 
  - AI thinking process
  - Tool call details
  - Final answer
```

### Step 9: Frontend Displays Response 🎨
`src/app/page.tsx`:
- Receives streamed response
- Renders using component library
- Shows: "The weather in New York is 45°F, partly cloudy..."
- Displays weather tool output

### Step 10: GET Request Fetches History 📖
When page reloads, the `GET` handler in `src/app/api/chat/route.ts`:
- Queries memory with threadId
- Returns all previous messages
- Frontend displays full conversation history

---

## Key Concepts Explained (Java Developer Perspective)

| Concept | Java Equivalent | What It Does |
|---------|-----------------|--------------|
| **Agent** | Service/Controller | Receives requests and orchestrates operations |
| **Tool** | External API Client/Service | Calls external systems (like calling REST APIs) |
| **Workflow** | Orchestration Engine/Saga | Multi-step processes where steps depend on each other |
| **Memory** | Session/Cache Manager | Stores conversation history for context |
| **Storage** | Database Layer | Persistent data storage (LibSQLStore = your DB) |
| **handleChatStream** | Request Handler | Entry point that processes incoming requests |
| **LLM** | Brain/Decision Engine | Groq Llama 70B model - interprets text and decides actions |

---

## Three Core Components

### 1. Agents - AI Microservices
Think of these as your AI microservices:
- Each agent has a specific job (weather-agent handles weather queries)
- Has system instructions (like business rules)
- Can access specific tools
- Maintains its own memory

**Example:**
```typescript
export const weatherAgent = new Agent({
  id: 'weather-agent',
  name: 'Weather Agent',
  instructions: 'You are a helpful weather assistant...',
  model: 'groq/llama-3.3-70b-versatile',
  tools: { weatherTool },
  memory: new Memory(),
});
```

### 2. Tools - Integrations/API Clients
Think of these as your integrations/API clients:
- Reusable functions your agent can call
- Accept input, return output
- Can call external APIs (weather, database, etc.)
- Agents don't directly call tools; the LLM decides if a tool is needed

**Example:**
```typescript
export const weatherTool = createTool({
  id: 'get-weather',
  description: 'Get current weather for a location',
  inputSchema: z.object({
    location: z.string().describe('City name'),
  }),
  outputSchema: z.object({
    temperature: z.number(),
    humidity: z.number(),
    windSpeed: z.number(),
    conditions: z.string(),
    location: z.string(),
  }),
  execute: async (inputData) => {
    return await getWeather(inputData.location);
  },
});
```

### 3. Workflows - Batch Jobs/Scheduled Tasks
Think of these as batch jobs or scheduled tasks:
- Multi-step processes (not used in your chat example)
- Step A → Step B → Step C
- Each step waits for previous results

**Example Structure:**
```
Step 1: Fetch Weather Data
  ↓
Step 2: Analyze Conditions
  ↓
Step 3: Generate Recommendations
```

---

## The Streaming Magic ✨

```typescript
// This is what makes it feel "real-time"
stream = await handleChatStream({...})
return createUIMessageStreamResponse({ stream })
```

Instead of waiting for the full response, data comes in **chunks**:
- First chunk: "The weather..."
- Second chunk: "...in New York..."
- Third chunk: "...is 45°F..."

Frontend renders each chunk as it arrives = real-time chat experience.

This is similar to how you'd implement streaming in Java with:
- Spring WebFlux Flux
- Server-Sent Events (SSE)
- WebSocket connections

---

## Database Flow

```
User Message
    ↓
Agent processes
    ↓
Memory.save(message, threadId='example-user-id')
    ↓
LibSQLStore persists to mastra.db file
    ↓
Next reload:
    ↓
Memory.recall(threadId='example-user-id')
    ↓
Returns all previous messages
```

The database stores everything so users see their conversation history even after closing the browser.

**Configuration in `src/mastra/index.ts`:**
```typescript
storage: new LibSQLStore({
  id: "mastra-storage",
  url: "file:./mastra.db",
})
```

---

## How This Is Different From Your Java Backend

| Aspect | Java Approach | Mastra Approach |
|--------|--------------|-----------------|
| **Request Processing** | Spring Controller handles requests | Agent + Tools handle requests |
| **Decision Logic** | You write if/else rules | LLM decides based on understanding |
| **Tool Availability** | Hardcoded service calls | Agent chooses from available tools |
| **Conversation Context** | You manage session state | Mastra Memory handles it automatically |
| **Streaming** | WebSocket or SSE setup | Built-in streaming support |
| **LLM Integration** | Manual API calls to OpenAI, etc. | Integrated LLM orchestration |

---

## File Structure & Responsibilities

```
src/
├── app/
│   ├── page.tsx                      # Frontend Chat UI (React)
│   └── api/
│       └── chat/
│           └── route.ts              # Backend API Route (Request Handler)
│
└── mastra/
    ├── index.ts                      # Mastra Configuration & Initialization
    ├── agents/
    │   └── weather-agent.ts          # Agent Definition (AI Worker)
    ├── tools/
    │   └── weather-tool.ts           # Tool Definition (External Integration)
    └── workflows/
        └── weather-workflow.ts       # Workflow Definition (Multi-step Process)
```

---

## Complete Request/Response Cycle

### Request Flow
```
1. User Input in Browser
   └─> handleSubmit() triggers
   └─> setInput() updates state
   └─> sendMessage() calls API

2. Frontend -> Backend
   └─> POST /api/chat
   └─> Request body: { messages: [...] }

3. API Route (route.ts)
   └─> Extract params from request
   └─> Call mastra.handleChatStream()
   └─> Pass memory context (threadId, resourceId)

4. Mastra Processing
   └─> Load agent (weather-agent)
   └─> Send message to LLM
   └─> LLM analyzes and decides action
   └─> LLM decides to call weatherTool

5. Tool Execution
   └─> weatherTool.execute()
   └─> Call geocoding API
   └─> Call weather API
   └─> Return weather data

6. Response Generation
   └─> Agent formats response
   └─> Memory saves conversation
   └─> Stream response back
```

### Response Flow
```
1. Backend Streams Response
   └─> Response chunks sent via HTTP
   └─> Each chunk arrives separately

2. Frontend Receives Stream
   └─> useChat hook processes chunks
   └─> Updates messages state
   └─> Re-renders UI

3. Display to User
   └─> Chat messages appear
   └─> Tool outputs displayed
   └─> Full conversation visible
```

---

## Memory & Session Management

### How Conversation History Works

The `THREAD_ID` and `RESOURCE_ID` are like database keys:

```typescript
const THREAD_ID = 'example-user-id';     // User identifier
const RESOURCE_ID = 'weather-chat';       // Conversation type/channel
```

**Saving:**
```typescript
memory: {
  thread: THREAD_ID,          // Saves as user-specific
  resource: RESOURCE_ID,       // Saves as conversation-type specific
}
```

**Retrieving:**
```typescript
const response = await memory?.recall({
  threadId: THREAD_ID,
  resourceId: RESOURCE_ID,
})
// Returns all messages for this user + conversation type
```

This is similar to how you'd implement sessions in Java:
- `THREAD_ID` = Session ID
- `RESOURCE_ID` = Feature/Module identifier
- Memory = Redis/Session Store

---

## Key Dependencies Breakdown

From `package.json`:

| Package | Role |
|---------|------|
| `mastra` | Core framework |
| `@mastra/core` | Agents, Tools, Workflows |
| `@mastra/ai-sdk` | LLM integration |
| `@mastra/memory` | Conversation history |
| `@mastra/libsql` | Database storage |
| `@mastra/observability` | Logging & tracing |
| `ai` | Streaming utilities |
| `@ai-sdk/react` | Frontend chat hook |
| `next` | Web server & routing |
| `react` | UI library |

---

## Summary: The Complete Request Journey

```
┌─────────────────────────────────────────────┐
│ User Input in Browser                       │
│ "What's the weather in New York?"          │
└────────────────┬────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────┐
│ POST /api/chat                              │
│ Frontend sends message to backend           │
└────────────────┬────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────┐
│ API Route receives request                  │
│ Extracts user message & memory context      │
└────────────────┬────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────┐
│ Mastra Agent processes message              │
│ Reads system instructions                   │
│ Loads available tools                       │
└────────────────┬────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────┐
│ LLM decides action                          │
│ "User wants weather - call weatherTool"     │
└────────────────┬────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────┐
│ Tool executes                               │
│ Calls geocoding API                         │
│ Calls weather API                           │
│ Returns: {temp: 45°F, humidity: 65%, ...}   │
└────────────────┬────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────┐
│ Agent formats response                      │
│ "The weather in New York is 45°F..."       │
└────────────────┬────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────┐
│ Memory saves conversation                   │
│ Stores to LibSQLStore (mastra.db)          │
└────────────────┬────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────┐
│ Stream response back to frontend            │
│ HTTP stream chunks sent                     │
└────────────────┬────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────┐
│ Frontend renders response                   │
│ useChat hook updates state                  │
│ React re-renders UI                         │
└────────────────┬────────────────────────────┘
                 │
                 ↓
┌─────────────────────────────────────────────┐
│ User sees response                          │
│ "The weather in New York is 45°F..."       │
│ Tool output displayed                       │
└─────────────────────────────────────────────┘
```

---

## Key Takeaways

1. **Mastra is an AI Backend Framework** - It handles LLM orchestration, tool management, and conversation memory
2. **Next.js is Your Web Server** - Routes requests, serves frontend, bridges frontend-to-Mastra communication
3. **Agents are Decision Makers** - They decide which tools to use based on user input
4. **Tools are Action Takers** - They perform actual operations (API calls, database queries, etc.)
5. **Memory is Context Manager** - It stores and retrieves conversation history automatically
6. **Streaming provides UX** - Real-time response display instead of waiting for complete answer

---

## Next Steps for Learning

1. **Modify the Agent** - Change the system instructions to handle different topics
2. **Add New Tools** - Create additional tools for the agent to use
3. **Create Workflows** - Build multi-step processes with dependencies
4. **Customize Memory** - Adjust how conversations are stored and retrieved
5. **Integrate More LLMs** - Try different language models (OpenAI, Claude, etc.)

---

**Created:** February 5, 2026  
**Framework Version:** Mastra 1.2.0  
**Next.js Version:** 16.1.6
