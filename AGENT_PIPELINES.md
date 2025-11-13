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

## 2. RECIPE EXECUTION PIPELINE

### Overview
Recipes are specialized operations for code-related tasks like explaining code, generating tests, or improving variable names. They follow a structured pipeline with specific context requirements.

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    USER TRIGGERS RECIPE                                      │
│  Via:                                                                        │
│  - Menu action (e.g., right-click → "Explain Code")                        │
│  - Keyboard shortcut                                                         │
│  - Button in UI                                                              │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Recipe ID (e.g., "explain-code-detailed")
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RECIPE CLASS INSTANTIATION                                │
│  Location: client/cody-shared/src/chat/recipes/                            │
│                                                                              │
│  Examples:                                                                   │
│  - ExplainCodeDetailed                                                       │
│  - GenerateDocstring                                                         │
│  - GenerateTest                                                              │
│  - FindCodeSmells                                                            │
│  - ImproveVariableNames                                                      │
│  - TranslateToLanguage                                                       │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ RecipeContext
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    GET EDITOR SELECTION                                      │
│  Location: RecipeContext.editor                                             │
│                                                                              │
│  editor.getActiveTextEditorSelectionOrEntireFile()                          │
│                                                                              │
│  Returns:                                                                    │
│  {                                                                           │
│    selectedText: string,        // The selected code                        │
│    precedingText: string,       // Code before selection                    │
│    followingText: string,       // Code after selection                     │
│    fileName: string,            // File path                                │
│    repoName?: string,           // Repository name                          │
│    revision?: string            // Git revision                             │
│  }                                                                           │
│                                                                              │
│  IF no selection: Show warning & abort                                      │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Selection data
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TEXT TRUNCATION                                           │
│  Location: client/cody-shared/src/prompt/truncation.ts                     │
│                                                                              │
│  Apply token limits:                                                         │
│  - selectedText → truncateText(text, MAX_RECIPE_INPUT_TOKENS)              │
│  - precedingText → truncateTextStart(text, MAX_RECIPE_SURROUNDING_TOKENS)  │
│  - followingText → truncateText(text, MAX_RECIPE_SURROUNDING_TOKENS)       │
│                                                                              │
│  Typical limits:                                                             │
│  - MAX_RECIPE_INPUT_TOKENS: 2048 tokens                                    │
│  - MAX_RECIPE_SURROUNDING_TOKENS: 1024 tokens                              │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Truncated texts
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LANGUAGE DETECTION                                        │
│  Location: client/cody-shared/src/chat/recipes/helpers.ts                  │
│                                                                              │
│  getFileExtension(fileName) → "ts"                                          │
│  getNormalizedLanguageName(extension) → "TypeScript"                        │
│                                                                              │
│  Extension mapping:                                                          │
│  - .py → Python                                                             │
│  - .ts → TypeScript                                                         │
│  - .java → Java                                                             │
│  - .go → Go                                                                 │
│  - etc.                                                                      │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Language name & extension
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROMPT CONSTRUCTION                                       │
│                                                                              │
│  Recipe builds specific prompt, e.g., for ExplainCodeDetailed:             │
│                                                                              │
│  promptMessage = `                                                           │
│    Please explain the following ${languageName} code.                       │
│    Be very detailed and specific, and indicate when it is                   │
│    not clear to you what is going on.                                       │
│    Format your response as an ordered list.                                 │
│    \`\`\`${extension}                                                       │
│    ${truncatedSelectedText}                                                  │
│    \`\`\`                                                                   │
│    Enclose code snippets with three backticks like so: \`\`\`.             │
│  `                                                                           │
│                                                                              │
│  displayText = Simplified version shown to user                             │
│  assistantPrefix = Optional response prefix                                 │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Prompt message
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CONTEXT GATHERING (if needed)                             │
│  Location: client/cody-shared/src/codebase-context/                        │
│                                                                              │
│  Most recipes fetch additional context:                                     │
│                                                                              │
│  getContextMessagesFromSelection(                                            │
│    truncatedSelectedText,                                                    │
│    truncatedPrecedingText,                                                   │
│    truncatedFollowingText,                                                   │
│    selection,                                                                │
│    codebaseContext                                                           │
│  )                                                                           │
│                                                                              │
│  Steps:                                                                      │
│  1. Search codebase for code similar to selection                           │
│     → codebaseContext.getContextMessages(selectedText, {numCodeResults: 4}) │
│                                                                              │
│  2. Add preceding/following text as context                                 │
│     → Formatted with populateCodeContextTemplate()                          │
│                                                                              │
│  Returns: ContextMessage[]                                                  │
│                                                                              │
│  Note: Some recipes (like FindCodeSmells) skip this to maximize            │
│        tokens available for the code being analyzed.                        │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Context messages
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CREATE INTERACTION                                        │
│  Location: client/cody-shared/src/chat/transcript/interaction.ts           │
│                                                                              │
│  new Interaction(                                                            │
│    humanMessage: {                                                           │
│      speaker: "human",                                                       │
│      text: promptMessage,                                                    │
│      displayText: displayText                                                │
│    },                                                                        │
│    assistantMessage: {                                                       │
│      speaker: "assistant",                                                   │
│      prefix: assistantPrefix,      // e.g., "Here is the explanation:\n"   │
│      text: assistantPrefix                                                   │
│    },                                                                        │
│    fullContext: Promise.resolve(contextMessages),                           │
│    usedContextFiles: []                                                      │
│  )                                                                           │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Interaction object
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ADD TO TRANSCRIPT                                         │
│                                                                              │
│  Transcript stores conversation history:                                    │
│  - All human messages                                                        │
│  - All assistant responses                                                   │
│  - Associated context                                                        │
│                                                                              │
│  Used for:                                                                   │
│  - Follow-up questions                                                       │
│  - Conversation continuity                                                   │
│  - Context retention                                                         │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Messages + context
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SEND TO BACKEND & STREAM RESPONSE                         │
│  [Same as Chat Question Pipeline]                                           │
│                                                                              │
│  Backend receives:                                                           │
│  - Preamble (system messages)                                               │
│  - Context messages                                                          │
│  - Recipe-specific prompt                                                    │
│                                                                              │
│  LLM generates response with recipe-specific format                         │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Recipe-Specific Variations

#### Explain Code Recipes
```
┌──────────────────────────┐
│  explain-code-detailed   │  → "Be very detailed, format as ordered list"
│  explain-code-high-level │  → "High level, only essential details"
└──────────────────────────┘
       │
       ├─ Both include: selected text + surrounding code + related context
       └─ Both use: CODE_CONTEXT_TEMPLATE for formatting
```

#### Generate Documentation
```
┌──────────────────────┐
│  generate-docstring  │
└──────────┬───────────┘
           │
           ├─ Language-specific instructions:
           │  • Java → "Use JavaDoc style"
           │  • Python → "Use Python docstring"
           │  • Go → "Use line comments"
           │
           └─ Assistant prefix starts markdown block:
              "Here is the generated documentation:\n```java\n/*"
```

#### Generate Test
```
┌──────────────────┐
│  generate-test   │
└────────┬─────────┘
         │
         ├─ Includes current directory context (to detect test framework)
         ├─ Includes current file (to understand imports)
         ├─ Includes selected code
         │
         └─ LLM infers test framework from context:
            → Jest, Mocha, pytest, JUnit, Go testing, etc.
```

#### Code Quality Recipes
```
┌────────────────────────┐
│  find-code-smells      │  → Lists up to 5 issues
│  improve-variable-names│  → Suggests better names (drop-in replacement)
└────────────────────────┘
       │
       └─ Minimal context (focus on selected code)
          → Maximizes tokens for analysis
```

### Example: Explain Code Detailed

**User Action:**
```
1. Select code:
   function calculateTotal(items) {
     return items.reduce((sum, item) => sum + item.price, 0);
   }

2. Right-click → "Explain Code (Detailed)"
```

**Pipeline Execution:**

**Step 1: Get Selection**
```typescript
{
  selectedText: "function calculateTotal(items) {...}",
  fileName: "src/utils/calculator.ts",
  precedingText: "import { Item } from './types';\n\n",
  followingText: "\n\nexport { calculateTotal };"
}
```

**Step 2: Language Detection**
```
Extension: "ts"
Language: "TypeScript"
```

**Step 3: Construct Prompt**
```
Please explain the following TypeScript code. Be very detailed and specific...
```typescript
function calculateTotal(items) {
  return items.reduce((sum, item) => sum + item.price, 0);
}
```
```

**Step 4: Gather Context**
```
// Finds related code from codebase:
- src/types/Item.ts (definition of Item)
- src/services/cart.service.ts (uses calculateTotal)
```

**Step 5: Send to LLM**
```json
{
  "messages": [
    {"speaker": "system", "text": "You are Cody..."},
    {"speaker": "human", "text": "Use following code from src/types/Item.ts..."},
    {"speaker": "assistant", "text": "Noted."},
    {"speaker": "human", "text": "Please explain the following TypeScript code..."}
  ]
}
```

**Step 6: Receive Response**
```
1. This is a function that calculates the total price of items
2. It takes an array of items as a parameter
3. It uses the reduce() array method to sum all prices
4. The reduce function starts with 0 as initial value
5. For each item, it adds item.price to the running sum
6. Finally returns the total sum

This is a concise functional approach to calculating totals.
```

---

