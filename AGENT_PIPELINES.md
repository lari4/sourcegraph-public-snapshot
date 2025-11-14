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

## 3. CONTEXT GATHERING PIPELINE

### Overview
Context gathering is a critical component that fetches relevant code from the codebase to help the LLM understand user questions. It uses embeddings, keyword search, and symbol definitions.

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CONTEXT REQUEST                                           │
│  Input: User query OR selected code                                         │
│  Options:                                                                    │
│  - numCodeResults: How many code snippets to fetch                          │
│  - numTextResults: How many text/markdown snippets to fetch                 │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EMBEDDINGS SEARCH                                         │
│  Location: client/cody-shared/src/codebase-context/                        │
│                                                                              │
│  Step 1: Generate embedding for query                                       │
│  - Convert user query to vector representation                              │
│  - Use same embedding model as was used for codebase indexing              │
│                                                                              │
│  Step 2: Search embeddings database                                         │
│  - Query vector database for similar code                                   │
│  - Uses cosine similarity or similar metric                                 │
│  - Returns top N most similar code chunks                                   │
│                                                                              │
│  Step 3: Rank results                                                        │
│  - Score by relevance                                                        │
│  - Filter out low-confidence matches                                        │
│  - Deduplicate similar results                                              │
│                                                                              │
│  Returns: Array of {filePath, content, score}                              │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Embedding results
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    KEYWORD SEARCH (if embeddings unavailable)                │
│                                                                              │
│  Fallback mechanism when embeddings are not available:                      │
│                                                                              │
│  Step 1: Extract keywords from query                                        │
│  - Tokenize query                                                            │
│  - Remove stop words                                                         │
│  - Identify technical terms                                                  │
│                                                                              │
│  Step 2: Search codebase                                                     │
│  - Use grep/ripgrep for text search                                         │
│  - Search across file contents                                              │
│  - Weight by keyword frequency                                              │
│                                                                              │
│  Step 3: Rank by relevance                                                   │
│  - TF-IDF or similar scoring                                                │
│  - Prefer exact matches                                                      │
│  - Consider file importance (e.g., main files vs. tests)                    │
│                                                                              │
│  Returns: Array of {filePath, content, score}                              │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Search results
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FILENAME-BASED SEARCH (if applicable)                     │
│                                                                              │
│  If query mentions specific files or file patterns:                         │
│                                                                              │
│  Extract file references:                                                    │
│  - "auth.ts" → Search for files matching auth.ts                           │
│  - "authentication" → Search for files with "auth" in name                  │
│                                                                              │
│  Returns: Matching files with their contents                                │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Filename matches
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    GRAPH-BASED CONTEXT (Precise Definitions)                │
│  Available when code intelligence is enabled                                │
│                                                                              │
│  Step 1: Symbol detection                                                    │
│  - Identify symbols (functions, classes, variables) in query/selection     │
│  - Use AST parsing or LSP                                                   │
│                                                                              │
│  Step 2: Definition lookup                                                   │
│  - Find precise definition locations                                        │
│  - Include hover text / documentation                                       │
│  - Include type information                                                  │
│                                                                              │
│  Step 3: Related symbols                                                     │
│  - Find usages of the symbol                                                │
│  - Find symbols it depends on                                               │
│  - Find symbols that depend on it                                           │
│                                                                              │
│  Returns: PreciseContext[] with:                                            │
│  - Symbol name                                                               │
│  - Definition location                                                       │
│  - Hover text                                                                │
│  - Related code                                                              │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ All context sources
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    COMBINE & DEDUPLICATE                                     │
│                                                                              │
│  Merge results from all sources:                                            │
│  - Embeddings results                                                        │
│  - Keyword search results                                                    │
│  - Filename matches                                                          │
│  - Graph-based precise context                                              │
│                                                                              │
│  Deduplication:                                                              │
│  - Remove duplicate file paths                                              │
│  - If same file from multiple sources, keep highest-scored                  │
│  - Merge overlapping code chunks from same file                             │
│                                                                              │
│  Prioritization:                                                             │
│  1. Graph-based (most precise)                                              │
│  2. Embedding matches (semantic similarity)                                 │
│  3. Filename matches (user explicitly mentioned)                            │
│  4. Keyword matches (fallback)                                              │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Unified context list
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TRUNCATE TO TOKEN BUDGET                                  │
│                                                                              │
│  Respect token limits:                                                       │
│  - Calculate tokens for each context item                                   │
│  - Respect MAX_CONTEXT_TOKENS limit                                         │
│  - Keep highest-priority items if over budget                               │
│                                                                              │
│  Truncation strategy:                                                        │
│  - Truncate individual files if too long                                    │
│  - Keep beginning and end of files (middle can be cut)                      │
│  - Preserve function/class boundaries when possible                         │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Token-limited context
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FORMAT CONTEXT MESSAGES                                   │
│  Location: client/cody-shared/src/prompt/templates.ts                      │
│                                                                              │
│  For each context item, format using appropriate template:                  │
│                                                                              │
│  Code files → CODE_CONTEXT_TEMPLATE:                                        │
│    "Use following code snippet from file `{path}`:\n```{lang}\n{code}\n```"│
│                                                                              │
│  Precise definitions → PRECISE_CONTEXT_TEMPLATE:                            │
│    "The symbol '{symbol}' is defined in {path} as:\n```{lang}\n{code}\n```"│
│                                                                              │
│  Markdown files → MARKDOWN_CONTEXT_TEMPLATE:                                │
│    "Use the following text from file `{path}`:\n{text}"                    │
│                                                                              │
│  Creates ContextMessage[]:                                                  │
│  [                                                                           │
│    {speaker: "human", text: formattedContext},                              │
│    {speaker: "assistant", text: "Noted."}                                   │
│  ]                                                                           │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Formatted ContextMessage[]
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RETURN TO CALLER                                          │
│                                                                              │
│  Context messages are inserted into conversation:                           │
│  - After preamble                                                            │
│  - Before user's question                                                    │
│                                                                              │
│  Also track metadata:                                                        │
│  - usedContextFiles: List of files used                                     │
│  - usedPreciseContext: Symbol definitions used                              │
│  - Display to user which files were consulted                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Context Sources Comparison

| Source | Pros | Cons | Best For |
|--------|------|------|----------|
| **Embeddings** | Semantic understanding, finds conceptually similar code | Requires indexing, may miss exact matches | General questions about concepts |
| **Keyword** | Fast, no pre-indexing, finds exact terms | No semantic understanding, misses synonyms | Specific terms, error messages |
| **Filename** | Precise when user knows file | User must know filename | "What does auth.ts do?" |
| **Graph (Precise)** | Exact definitions, includes types | Requires code intelligence setup | "Show definition of function X" |

### Example: Context Gathering for "How does authentication work?"

**Step 1: Embeddings Search**
```
Query: "How does authentication work?"
→ Generate embedding vector
→ Search vector database
→ Results:
  1. src/auth/authenticate.ts (score: 0.92)
  2. src/middleware/auth.middleware.ts (score: 0.88)
  3. src/services/token.service.ts (score: 0.85)
  4. src/models/user.model.ts (score: 0.78)
```

**Step 2: Keyword Fallback**
```
Keywords: ["authentication", "auth"]
→ Grep search across codebase
→ Additional results:
  5. docs/authentication.md
  6. src/config/auth.config.ts
```

**Step 3: Combine & Prioritize**
```
Final context (top 4):
1. src/auth/authenticate.ts (embeddings, score: 0.92)
2. src/middleware/auth.middleware.ts (embeddings, score: 0.88)
3. src/services/token.service.ts (embeddings, score: 0.85)
4. docs/authentication.md (keyword match)
```

**Step 4: Format**
```
Use following code snippet from file `src/auth/authenticate.ts`:
```typescript
export async function authenticate(req, res) {
  // ... authentication logic
}
```

Use following code snippet from file `src/middleware/auth.middleware.ts`:
```typescript
export function authMiddleware(req, res, next) {
  // ... middleware logic
}
```
...
```

**Step 5: Insert into Conversation**
```json
[
  {"speaker": "system", "text": "You are Cody..."},
  {"speaker": "human", "text": "Use following code snippet from src/auth/authenticate.ts..."},
  {"speaker": "assistant", "text": "Noted."},
  {"speaker": "human", "text": "Use following code snippet from src/middleware/auth.middleware.ts..."},
  {"speaker": "assistant", "text": "Noted."},
  {"speaker": "human", "text": "How does authentication work?"}
]
```

---

## 4. BACKEND COMPLETION PIPELINE

### Overview
The backend receives prompt requests from the frontend, processes them, converts to provider-specific formats, sends to LLM providers, and streams responses back.

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    FRONTEND SENDS HTTP REQUEST                               │
│  Endpoint: POST /completions/stream                                         │
│  OR: POST /.api/completions/stream                                          │
│                                                                              │
│  Request body:                                                               │
│  {                                                                           │
│    "model": "anthropic/claude-3-5-sonnet-20241022",                         │
│    "messages": [...],                                                        │
│    "maxTokensToSample": 4096,                                                │
│    "temperature": 0.2,                                                       │
│    "stream": true                                                            │
│  }                                                                           │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ HTTP request
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    AUTHENTICATION & AUTHORIZATION                            │
│  Location: cmd/frontend/internal/auth/                                      │
│                                                                              │
│  Verify:                                                                     │
│  - Valid access token                                                        │
│  - User has Cody access                                                      │
│  - Rate limits not exceeded                                                  │
│  - Model is available for this user                                         │
│                                                                              │
│  IF unauthorized: Return 401/403                                            │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Authorized request
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PARSE & VALIDATE REQUEST                                  │
│  Location: internal/completions/types/types.go                             │
│                                                                              │
│  Parse CompletionRequestParameters:                                         │
│  - Extract messages array                                                    │
│  - Extract model identifier                                                  │
│  - Extract generation parameters                                            │
│                                                                              │
│  Validate:                                                                   │
│  - Messages array is not empty                                              │
│  - Speakers are valid (human/assistant/system)                              │
│  - Model identifier is valid                                                │
│  - No injection attacks in content                                          │
│                                                                              │
│  IF invalid: Return 400 Bad Request                                         │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Validated parameters
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LEGACY MESSAGE CONVERSION                                 │
│  Location: internal/completions/types/types.go                             │
│  Function: ConvertFromLegacyMessages()                                      │
│                                                                              │
│  Apply transformation rules:                                                │
│                                                                              │
│  Rule 1: Convert "You are Cody, an AI..." to system message                │
│    BEFORE: [{speaker: "human", text: "You are Cody..."}]                   │
│    AFTER:  [{speaker: "system", text: "You are Cody..."}]                  │
│                                                                              │
│  Rule 2: Remove empty final assistant messages                              │
│    [{..., speaker: "assistant", text: ""}] → Removed                        │
│                                                                              │
│  Rule 3: Trim trailing whitespace from last assistant message               │
│                                                                              │
│  Rule 4: Remove unanswered question pairs                                   │
│    If assistant message in middle is empty, remove it and preceding human  │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Normalized messages
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    MODEL CONFIGURATION LOOKUP                                │
│  Location: internal/completions/types/types.go                             │
│  Function: LookupModelConfigInfo()                                          │
│                                                                              │
│  Parse model reference:                                                      │
│  - Format: "PROVIDER/MODEL" or "PROVIDER::API-VERSION::MODEL"              │
│  - Example: "anthropic/claude-3-5-sonnet-20241022"                         │
│                                                                              │
│  Lookup provider configuration:                                             │
│  - Find provider by ID (anthropic, google, fireworks, etc.)                │
│  - Get API credentials                                                       │
│  - Get endpoint URLs                                                         │
│  - Get rate limits                                                           │
│                                                                              │
│  Lookup model configuration:                                                │
│  - Verify model is supported                                                │
│  - Get model-specific parameters                                            │
│  - Get context window size                                                   │
│                                                                              │
│  Creates: ModelConfigInfo{Provider, Model}                                  │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Model config
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PROVIDER-SPECIFIC CONVERSION                              │
│                                                                              │
│  Route to appropriate client based on provider:                             │
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────┐     │
│  │ ANTHROPIC CLIENT                                                  │     │
│  │ Location: internal/completions/client/anthropic/                 │     │
│  │                                                                    │     │
│  │ Convert to Anthropic Messages API:                                │     │
│  │ - Extract system message → separate "system" parameter           │     │
│  │ - Convert human/assistant → user/assistant                        │     │
│  │ - Format: {"role": "user", "content": "..."}                     │     │
│  │                                                                    │     │
│  │ API Request:                                                       │     │
│  │ {                                                                  │     │
│  │   "model": "claude-3-5-sonnet-20241022",                          │     │
│  │   "system": "You are Cody...",                                    │     │
│  │   "messages": [                                                    │     │
│  │     {"role": "user", "content": "Explain this code..."},          │     │
│  │     {"role": "assistant", "content": "This code..."}              │     │
│  │   ],                                                               │     │
│  │   "max_tokens": 4096,                                              │     │
│  │   "temperature": 0.2,                                              │     │
│  │   "stream": true                                                   │     │
│  │ }                                                                  │     │
│  └───────────────────────────────────────────────────────────────────┘     │
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────┐     │
│  │ GOOGLE CLIENT (Gemini)                                            │     │
│  │ Location: internal/completions/client/google/                     │     │
│  │                                                                    │     │
│  │ Convert to Gemini Contents API:                                   │     │
│  │ - Prepend system message to first user message                    │     │
│  │ - Convert human → user, assistant → model                         │     │
│  │ - Format: {"role": "user", "parts": [{"text": "..."}]}           │     │
│  │                                                                    │     │
│  │ API Request:                                                       │     │
│  │ {                                                                  │     │
│  │   "contents": [                                                    │     │
│  │     {"role": "user", "parts": [{"text": "System: ...\n\nQ: ..."}]},│   │
│  │     {"role": "model", "parts": [{"text": "..."}]}                 │     │
│  │   ],                                                               │     │
│  │   "generationConfig": {                                            │     │
│  │     "temperature": 0.2,                                            │     │
│  │     "maxOutputTokens": 4096                                        │     │
│  │   }                                                                │     │
│  │ }                                                                  │     │
│  └───────────────────────────────────────────────────────────────────┘     │
│                                                                              │
│  ┌───────────────────────────────────────────────────────────────────┐     │
│  │ FIREWORKS CLIENT                                                   │     │
│  │ Location: internal/completions/client/fireworks/                  │     │
│  │                                                                    │     │
│  │ Convert to OpenAI-compatible format:                              │     │
│  │ - Keep system/user/assistant roles as-is                          │     │
│  │ - Format: {"role": "user", "content": "..."}                     │     │
│  │                                                                    │     │
│  │ API Request:                                                       │     │
│  │ {                                                                  │     │
│  │   "model": "accounts/fireworks/models/...",                       │     │
│  │   "messages": [                                                    │     │
│  │     {"role": "system", "content": "You are Cody..."},             │     │
│  │     {"role": "user", "content": "Explain this code..."}           │     │
│  │   ],                                                               │     │
│  │   "max_tokens": 4096,                                              │     │
│  │   "temperature": 0.2,                                              │     │
│  │   "stream": true                                                   │     │
│  │ }                                                                  │     │
│  └───────────────────────────────────────────────────────────────────┘     │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Provider-specific request
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SEND HTTP REQUEST TO LLM PROVIDER                         │
│                                                                              │
│  Configure HTTP client:                                                     │
│  - Set API key in Authorization header                                      │
│  - Set content-type: application/json                                       │
│  - Set timeout (typically 30-60 seconds)                                    │
│  - Enable streaming if requested                                            │
│                                                                              │
│  Send request to provider endpoint:                                         │
│  - Anthropic: https://api.anthropic.com/v1/messages                         │
│  - Google: https://generativelanguage.googleapis.com/v1/models/...         │
│  - Fireworks: https://api.fireworks.ai/inference/v1/chat/completions       │
│                                                                              │
│  Handle connection errors:                                                   │
│  - Network timeouts → Return 504 Gateway Timeout                            │
│  - Provider errors → Return 502 Bad Gateway                                 │
│  - Rate limits → Return 429 Too Many Requests                               │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Streaming response
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PARSE STREAMING RESPONSE                                  │
│                                                                              │
│  Read Server-Sent Events (SSE):                                             │
│  - Format: "data: {...}\n\n"                                                │
│  - Parse JSON in each event                                                 │
│  - Extract token/text chunks                                                │
│                                                                              │
│  Anthropic SSE format:                                                       │
│    data: {"type":"content_block_delta","delta":{"type":"text_delta",       │
│           "text":"Hello"}}                                                   │
│                                                                              │
│  Google SSE format:                                                          │
│    data: {"candidates":[{"content":{"parts":[{"text":"Hello"}]}}]}         │
│                                                                              │
│  OpenAI-compatible format:                                                   │
│    data: {"choices":[{"delta":{"content":"Hello"}}]}                        │
│                                                                              │
│  Extract text content from each event                                       │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Token stream
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    STREAM BACK TO FRONTEND                                   │
│                                                                              │
│  Forward tokens as SSE to frontend:                                         │
│  - Maintain connection open                                                  │
│  - Send each token as received                                              │
│  - Format: "event: completion\ndata: {...}\n\n"                            │
│                                                                              │
│  Include metadata:                                                           │
│  - Token count                                                               │
│  - Model used                                                                │
│  - Finish reason (complete, stop, length)                                   │
│                                                                              │
│  On completion:                                                              │
│  - Send "event: done" message                                               │
│  - Close connection                                                          │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Complete response
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    LOGGING & ANALYTICS                                       │
│                                                                              │
│  Record metrics:                                                             │
│  - Request latency                                                           │
│  - Token counts (prompt + completion)                                       │
│  - Model used                                                                │
│  - Success/failure                                                           │
│  - User ID                                                                   │
│                                                                              │
│  Store for:                                                                  │
│  - Billing                                                                   │
│  - Analytics                                                                 │
│  - Rate limiting                                                             │
│  - Quality monitoring                                                        │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Error Handling

**Provider Errors:**
```
Provider returns 400 → Validate request, return clear error to user
Provider returns 401 → API key issue, alert admin
Provider returns 429 → Rate limited, retry with backoff or queue request
Provider returns 500 → Provider down, try fallback model or return error
```

**Streaming Errors:**
```
Connection drops mid-stream → Send partial response + error notice
Timeout → Return 504 with partial response if any
Malformed SSE → Parse what's possible, log error
```

---

## 5. SLASH COMMAND PIPELINE

### Overview
Slash commands (`/doc`, `/explain`, `/test`, `/smell`) are pre-defined prompts that can be quickly invoked by users. They're simpler than recipes but follow a similar pattern.

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    USER TYPES SLASH COMMAND                                  │
│  Examples:                                                                   │
│  - "/explain" - Explain selected code                                       │
│  - "/doc" - Generate documentation                                          │
│  - "/test" - Generate unit tests                                            │
│  - "/smell" - Find code smells                                              │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Command string
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    PARSE COMMAND                                             │
│  Location: Command parser in chat interface                                 │
│                                                                              │
│  Extract:                                                                    │
│  - Command name (e.g., "explain")                                          │
│  - Any additional arguments                                                  │
│                                                                              │
│  Lookup command definition:                                                 │
│  - Load from default-prompts.json                                           │
│  - Get prompt template                                                       │
│  - Get context requirements                                                  │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Command definition
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    GATHER REQUIRED CONTEXT                                   │
│  Based on command's context specification:                                  │
│                                                                              │
│  /explain context:                                                           │
│    - currentFile: true  → Get visible file content                          │
│                                                                              │
│  /doc context:                                                               │
│    - currentDir: true   → Get directory file list                           │
│    - selection: true    → Get selected code                                 │
│                                                                              │
│  /test context:                                                              │
│    - currentDir: true   → Detect test framework                             │
│    - currentFile: true  → Understand imports                                │
│    - selection: true    → Code to test                                      │
│                                                                              │
│  /smell context:                                                             │
│    - None (inline analysis)                                                  │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Context data
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SUBSTITUTE VARIABLES                                      │
│                                                                              │
│  Replace template variables in prompt:                                      │
│  - {languageName} → Detected language                                       │
│  - {fileName} → Current file name                                           │
│  - <selected> → Selected code                                               │
│                                                                              │
│  Example:                                                                    │
│  Template:                                                                   │
│    "Explain what the selected {languageName} code does..."                  │
│  After substitution:                                                         │
│    "Explain what the selected TypeScript code does..."                      │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Final prompt
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CREATE INTERACTION & SEND                                 │
│  [Same as Recipe Pipeline]                                                   │
│                                                                              │
│  Creates Interaction with:                                                   │
│  - Human message (command prompt)                                           │
│  - Assistant message (empty, to be filled)                                  │
│  - Context messages                                                          │
│                                                                              │
│  Send to backend → Stream response                                          │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Slash Commands vs Recipes

| Aspect | Slash Commands | Recipes |
|--------|----------------|---------|
| **Definition** | JSON configuration | TypeScript classes |
| **Flexibility** | Fixed prompt | Dynamic prompt construction |
| **Context** | Simple declarative | Programmatic gathering |
| **Invocation** | `/command` in chat | UI buttons, menus |
| **Customization** | Users can add custom commands | Requires code changes |
| **Complexity** | Simple | Complex logic possible |

---

## 6. INTENT DETECTION PIPELINE

### Overview
Intent detection determines what context is needed for a user's question by analyzing the query and deciding if it relates to the codebase, open editor, or neither.

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    USER QUERY INPUT                                          │
│  Example: "How does authentication work in this app?"                       │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Query text
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    SIMPLE HEURISTICS CHECK                                   │
│  Location: client/cody-shared/src/chat/recipes/chat-question.ts            │
│                                                                              │
│  Check 1: Is it a single word?                                              │
│    IF word count == 1:                                                       │
│      → Likely greeting or short follow-up                                   │
│      → Return: No context needed                                            │
│      → Skip intent detection                                                 │
│                                                                              │
│  Check 2: Is it the first interaction?                                      │
│    IF first message in conversation:                                         │
│      → Always include codebase context                                      │
│      → Return: Codebase context required                                     │
│                                                                              │
│  If neither applies: Continue to intent detection                           │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Needs analysis
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    INTENT DETECTOR ANALYSIS                                  │
│  Location: client/cody-shared/src/intent-detector/                         │
│                                                                              │
│  Two types of detection:                                                     │
│  1. isCodebaseContextRequired(text)                                         │
│  2. isEditorContextRequired(text)                                           │
│                                                                              │
│  Detection methods (implementation-specific):                               │
│                                                                              │
│  Option A: Keyword matching                                                  │
│    - Check for codebase-related keywords:                                   │
│      "codebase", "repository", "project", "how does", "where is"           │
│    - Check for editor-related keywords:                                     │
│      "this file", "current code", "selected", "here"                        │
│                                                                              │
│  Option B: ML-based classification                                          │
│    - Use small classification model                                         │
│    - Input: Query text                                                       │
│    - Output: Intent probabilities                                           │
│      {codebase: 0.85, editor: 0.12, neither: 0.03}                          │
│                                                                              │
│  Option C: LLM-based classification                                         │
│    - Send quick query to LLM:                                               │
│      "Does this question require codebase context: '<query>'? Yes/No"      │
│    - Parse LLM response                                                      │
│    - Return boolean                                                          │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Intent classification
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    RETURN INTENT DECISIONS                                   │
│                                                                              │
│  Returns two booleans:                                                       │
│  - isCodebaseContextRequired: boolean                                       │
│  - isEditorContextRequired: boolean                                         │
│                                                                              │
│  Example scenarios:                                                          │
│                                                                              │
│  Query: "How does authentication work?"                                     │
│    → codebase: true, editor: false                                          │
│    → Fetch relevant code from repo                                          │
│                                                                              │
│  Query: "Explain this function"                                             │
│    → codebase: false, editor: true                                          │
│    → Use currently visible code                                             │
│                                                                              │
│  Query: "What's a linked list?"                                             │
│    → codebase: false, editor: false                                         │
│    → General knowledge question, no context                                 │
│                                                                              │
│  Query: "How is the User model used in authentication?"                     │
│    → codebase: true, editor: true                                           │
│    → Fetch related code + include current file                              │
└────────────────────────────────┬────────────────────────────────────────────┘
                                 │
                                 │ Intent decisions
                                 ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                    TRIGGER CONTEXT GATHERING                                 │
│  [See Pipeline #3]                                                           │
│                                                                              │
│  Based on intent decisions:                                                  │
│  - IF codebase required → Run embeddings/keyword search                     │
│  - IF editor required → Get visible editor content                          │
│  - Combine all context → Format and attach to prompt                        │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Intent Detection Examples

| Query | Codebase? | Editor? | Reason |
|-------|-----------|---------|--------|
| "How does auth work?" | ✓ | ✗ | Asking about codebase concept |
| "Explain this function" | ✗ | ✓ | Referring to visible code |
| "What's a linked list?" | ✗ | ✗ | General programming question |
| "Fix this bug" | ✗ | ✓ | Referring to current code |
| "Where is auth implemented?" | ✓ | ✗ | Searching codebase |
| "How is User model used here?" | ✓ | ✓ | Both codebase search + current context |
| "thanks" | ✗ | ✗ | Single word, follow-up |

---

## SUMMARY

This document covered six main pipelines in Cody:

1. **Chat Question Pipeline** - Full flow from user question to LLM response with intelligent context
2. **Recipe Execution Pipeline** - Structured code operations like explain, document, test
3. **Context Gathering Pipeline** - How relevant code is found and formatted for prompts
4. **Backend Completion Pipeline** - Server-side processing and LLM provider integration
5. **Slash Command Pipeline** - Quick commands with pre-defined prompts
6. **Intent Detection Pipeline** - Determining what context is needed for queries

### Data Flow Summary

```
User Input
    ↓
Intent Detection → Determines context needs
    ↓
Context Gathering → Fetches relevant code
    ↓
Prompt Construction → Combines preamble + context + query
    ↓
Backend Processing → Validates, converts format
    ↓
LLM Provider → Generates response
    ↓
Streaming Response → Returns to user progressively
    ↓
Transcript Storage → Saves for conversation continuity
```

All pipelines work together to create a seamless AI coding assistant experience with accurate, context-aware responses.

---

