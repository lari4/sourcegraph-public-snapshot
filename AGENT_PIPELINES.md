# Cody Agent Pipelines Documentation

This document describes the various execution pipelines (workflows) in Sourcegraph Cody, showing how different components interact, what data flows between them, and how prompts are constructed and processed.

---

## Table of Contents

1. [Chat Question Pipeline](#1-chat-question-pipeline)
2. [Recipe Execution Pipeline](#2-recipe-execution-pipeline)
3. [Context Gathering Pipeline](#3-context-gathering-pipeline)
4. [Backend Completion Pipeline](#4-backend-completion-pipeline)
5. [Slash Command Pipeline](#5-slash-command-pipeline)
6. [Intent Detection Pipeline](#6-intent-detection-pipeline)

---

## 1. CHAT QUESTION PIPELINE

### Overview
This is the main pipeline for handling user questions in the Cody chat interface. It includes intent detection, context gathering, prompt construction, and LLM interaction.

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         USER INITIATES CHAT                                  │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ User input text
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CHAT QUESTION RECIPE                                      │
│  Location: client/cody-shared/src/chat/recipes/chat-question.ts            │
│                                                                              │
│  Creates Interaction:                                                        │
│  - humanMessage: { speaker: "human", text: userInput }                      │
│  - assistantMessage: { speaker: "assistant" }                               │
│  - fullContext: Promise<ContextMessage[]>                                   │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Check if input is single word
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                      SINGLE WORD CHECK                                       │
│                                                                              │
│  IF input is single word (e.g., "hi", "thanks", "why"):                    │
│    THEN: Skip context gathering → No context needed                         │
│  ELSE: Continue to intent detection                                         │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Not a single word
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    INTENT DETECTION                                          │
│  Location: client/cody-shared/src/intent-detector/                         │
│                                                                              │
│  Determines what context is needed:                                          │
│  1. Is this the first interaction?                                          │
│     → If YES: Always fetch codebase context                                 │
│                                                                              │
│  2. IntentDetector.isCodebaseContextRequired(text)?                         │
│     → Analyzes if question relates to codebase                              │
│     → Returns: boolean                                                       │
│                                                                              │
│  3. IntentDetector.isEditorContextRequired(text)?                           │
│     → Analyzes if question relates to open editor                           │
│     → Returns: boolean                                                       │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                    ┌────────────┴────────────┐
                    │                         │
                    ▼                         ▼
      ┌─────────────────────┐   ┌─────────────────────┐
      │ Codebase Context?   │   │ Editor Context?     │
      │ YES/NO              │   │ YES/NO              │
      └──────────┬──────────┘   └──────────┬──────────┘
                 │                         │
                 ▼                         ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CONTEXT GATHERING                                         │
│  [See Pipeline #3 for detailed flow]                                        │
│                                                                              │
│  IF codebase context needed:                                                │
│    → Fetch embeddings-based context                                         │
│    → Fetch keyword-based context                                            │
│    → Format with CODE_CONTEXT_TEMPLATE                                      │
│                                                                              │
│  IF editor context needed:                                                  │
│    → Get visible editor content                                             │
│    → Format with CURRENT_EDITOR_CODE_TEMPLATE                               │
│                                                                              │
│  IF selection exists:                                                       │
│    → Get selected text                                                      │
│    → Format with CURRENT_EDITOR_SELECTED_CODE_TEMPLATE                      │
│                                                                              │
│  Returns: ContextMessage[]                                                  │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Context messages
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROMPT CONSTRUCTION                                       │
│  Location: client/cody-shared/src/chat/preamble.ts                         │
│                                                                              │
│  Build final message array:                                                 │
│                                                                              │
│  1. System Messages (Preamble)                                              │
│     - Actions: "You are Cody, an AI-powered coding assistant..."           │
│     - Rules: "Be brief and concise..."                                     │
│     - Codebase info: "You have access to `repo-name`..."                   │
│     - Acknowledgment: "Understood. I am Cody..."                            │
│                                                                              │
│  2. Context Messages                                                         │
│     - Formatted code snippets from codebase                                 │
│     - Editor content                                                         │
│     - Selected code                                                          │
│                                                                              │
│  3. Conversation History                                                     │
│     - Previous human messages                                               │
│     - Previous assistant messages                                            │
│                                                                              │
│  4. Current Question                                                         │
│     - User's current input                                                   │
│                                                                              │
│  Result: Message[] = [                                                      │
│    {speaker: "human", text: preamble},                                      │
│    {speaker: "assistant", text: acknowledgment},                            │
│    ...contextMessages,                                                       │
│    ...conversationHistory,                                                   │
│    {speaker: "human", text: userQuestion}                                   │
│  ]                                                                           │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Messages array
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROMPT MIXINS                                             │
│  Location: client/cody-shared/src/prompt/prompt-mixin.ts                   │
│                                                                              │
│  Apply global mixins to human messages:                                     │
│  - Language mixin (if set): "(Reply in en-AU)"                             │
│  - Custom mixins (if any)                                                   │
│                                                                              │
│  Prepends to message text (not displayText)                                 │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Final messages with mixins
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SEND TO BACKEND                                           │
│  [See Pipeline #4 for detailed backend flow]                               │
│                                                                              │
│  HTTP POST to backend completion API:                                       │
│  {                                                                           │
│    model: "anthropic/claude-3-5-sonnet",                                    │
│    messages: [...],                                                          │
│    maxTokensToSample: 4096,                                                  │
│    temperature: 0.2,                                                         │
│    stream: true                                                              │
│  }                                                                           │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Streaming response
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RESPONSE HANDLING                                         │
│                                                                              │
│  Backend streams tokens back:                                               │
│  - Parse SSE (Server-Sent Events)                                           │
│  - Accumulate tokens                                                         │
│  - Update UI progressively                                                  │
│                                                                              │
│  On completion:                                                             │
│  - Add assistant message to transcript                                      │
│  - Store used context files                                                 │
│  - Update conversation history                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Data Flow Example

**User Input:**
```
"How does authentication work in this codebase?"
```

**Step 1: Intent Detection**
```typescript
isCodebaseContextRequired("How does authentication work...") → true
isEditorContextRequired("How does authentication work...") → false
```

**Step 2: Context Gathering**
```typescript
// Embedding search for "authentication"
codebaseContext.getContextMessages("authentication", {numCodeResults: 12})

// Returns relevant files:
- src/auth/authenticate.ts
- src/middleware/auth.middleware.ts
- src/services/token.service.ts
```

**Step 3: Final Message Array**
```json
[
  {
    "speaker": "human",
    "text": "You are Cody, an AI-powered coding assistant created by Sourcegraph..."
  },
  {
    "speaker": "assistant",
    "text": "Understood. I am Cody, an AI assistant..."
  },
  {
    "speaker": "human",
    "text": "Use following code snippet from file `src/auth/authenticate.ts`:\n```typescript\n..."
  },
  {
    "speaker": "assistant",
    "text": "Noted."
  },
  {
    "speaker": "human",
    "text": "How does authentication work in this codebase?"
  }
]
```

**Step 4: Backend Processes → LLM Responds**

**Step 5: User Sees Response**
```
"The authentication in this codebase uses JWT tokens. Here's how it works:

1. User sends credentials to `/auth/login`
2. Server validates credentials and generates JWT
3. Token is returned to client
4. Client includes token in Authorization header
5. Middleware validates token on each request

The main components are:
- `authenticate.ts` - Core authentication logic
- `auth.middleware.ts` - Request validation
- `token.service.ts` - JWT generation and validation"
```

---

