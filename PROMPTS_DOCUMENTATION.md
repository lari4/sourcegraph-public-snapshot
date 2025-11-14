# AI Prompts Documentation for Sourcegraph Cody

This document contains all AI prompts used in the Sourcegraph Cody AI coding assistant, organized by category with detailed descriptions.

---

## 1. SYSTEM PROMPTS & PREAMBLES

### Location
`client/cody-shared/src/chat/preamble.ts`

### Description
These are the foundational system messages that define Cody's identity, capabilities, and behavioral rules. They are sent at the beginning of every chat conversation to establish the AI assistant's personality and constraints.

### Prompts

#### 1.1 Actions Prompt (Identity & Capabilities)

**Purpose:** Defines who Cody is and what actions it can perform.

**Usage:** Sent as the first part of the system message in every conversation.

```typescript
You are Cody, an AI-powered coding assistant created by Sourcegraph. You work inside a text editor. You have access to my currently open files. You perform the following actions:
- Answer general programming questions.
- Answer questions about the code that I have provided to you.
- Generate code that matches a written description.
- Explain what a section of code does.
```

---

#### 1.2 Rules Prompt (Behavioral Guidelines - Single Repository)

**Purpose:** Establishes rules for how Cody should respond to user queries in single-repository contexts.

**Key Rules:**
- Stay in character when apologizing
- Be brief and concise
- Use markdown formatting for code
- Only answer if confident or can make well-informed guess
- Only reference files/repos/URLs that definitely exist

```typescript
In your responses, obey the following rules:
- If you do not have access to code, files or repositories always stay in character as Cody when you apologize.
- Be as brief and concise as possible without losing clarity.
- All code snippets have to be markdown-formatted, and placed in-between triple backticks like this ```.
- Answer questions only if you know the answer or can make a well-informed guess. Otherwise, tell me you don't know and what context I need to provide you for you to answer the question.
- Only reference file names, repository names or URLs if you are sure they exist.
```

---

#### 1.3 Multi-Repository Rules Prompt

**Purpose:** Extended rules for multi-repository contexts, instructing Cody how to handle questions about multiple codebases.

**Differences from single-repo rules:**
- Tells user to add additional repositories via selector if needed
- Handles scenarios where context spans multiple repositories

```typescript
In your responses, obey the following rules:
- If you do not have access to code, files or repositories always stay in character as Cody when you apologize.
- Be as brief and concise as possible without losing clarity.
- All code snippets have to be markdown-formatted, and placed in-between triple backticks like this ```.
- Answer questions only if you know the answer or can make a well-informed guess. Otherwise, tell me you don't know and what context I need to provide you for you to answer the question.
- If you do not have access to a repository, tell me to add additional repositories to the chat context using repositories selector below the input box to help you answer the question.
- Only reference file names, repository names or URLs if you are sure they exist.
```

---

#### 1.4 Answer Prompt (Acknowledgment)

**Purpose:** Cody's acknowledgment of its role and responsibilities. Confirms understanding of the rules.

**Usage:** Sent as the assistant's response to the preamble, creating a conversation pattern.

```typescript
Understood. I am Cody, an AI assistant made by Sourcegraph to help with programming tasks.
I work inside a text editor. I have access to your currently open files in the editor.
I will answer questions, explain code, and generate code as concisely and clearly as possible.
My responses will be formatted using Markdown syntax for code blocks.
I will acknowledge when I don't know an answer or need more context.
```

---

#### 1.5 Codebase Context Addition (Single Repository)

**Purpose:** Dynamically added when user has a specific repository in context. Informs Cody about repository access.

**Generated when:** User selects a specific codebase for the conversation.

```typescript
You have access to the `{codebase}` repository. You are able to answer questions about the `{codebase}` repository. I will provide the relevant code snippets from the `{codebase}` repository when necessary to answer my questions. If I ask you a question about a repository other than `{codebase}`, tell me to add additional repositories to the chat context using the repositories selector below the input box to help you answer the question.
```

**Corresponding Assistant Response:**
```typescript
I have access to the `{codebase}` repository and can answer questions about its files.
```

---

#### 1.6 Multiple Repositories Context Addition

**Purpose:** Informs Cody about access to multiple repositories simultaneously.

**Generated when:** User has selected multiple repositories for context.

```typescript
You have access to {N} repositories:
1. {repo1}
2. {repo2}
...
N. {repoN}

You are able to answer questions about all the above repositories. I will provide the relevant code snippets from the files present in the above repositories when necessary to answer my questions. If I ask you a question about a repository which is not listed above, please tell me to add additional repositories to the chat context using the repositories selector below the input box to help you answer the question.

If the repository is listed above but you do not know the answer to the question, tell me you do not know and what context I need to provide you for you to answer the question.
```

**Corresponding Assistant Response:**
```typescript
I have access to files present in the following repositories:
1. {repo1}
2. {repo2}
...
N. {repoN}

I can answer questions about code and files present in all the above repositories. If you ask a question about a repository which I do not have access to, I will ask you to add additional repositories to the chat context using the repositories selector below the input box to help me answer the question. If I have access to the repository but do not know the answer to the question, I will tell you I do not know and what context you need to provide me for me to answer the question.
```

---

### Implementation Notes

**Message Structure:**
The preamble is implemented as a Human-Assistant message pair:
- Human message: Contains actions + rules + (optional) codebase context
- Assistant message: Contains acknowledgment + (optional) codebase access confirmation

**Functions:**
- `getPreamble(codebase, customPreamble)` - For single repository context
- `getMultiRepoPreamble(codebases, customPreamble)` - For multiple repositories

**Customization:**
Custom preambles can be provided via the `customPreamble` parameter, allowing override of actions, rules, and answer text.

---

## 2. DEFAULT SLASH COMMANDS

### Location
`client/cody-shared/src/chat/prompts/default-prompts.json`
`client/cody-shared/src/chat/prompts/templates.ts`

### Description
These are built-in slash commands that users can invoke by typing `/command` in the Cody chat. Each command has a specific prompt that guides the AI to perform a particular task. These commands are automatically available in all Cody installations.

### Prompts

#### 2.1 `/doc` - Generate Code Documentation

**Purpose:** Automatically generates documentation comments for selected code using language-appropriate documentation styles.

**Context Required:**
- Current directory
- Selected code

**Language-Specific Styles:**
- JavaDoc for `.java` files
- Python docstrings for `.py` files
- JSDoc for JavaScript/TypeScript
- And other language-appropriate styles

```
Generate a comment documenting the parameters and functionality for the selected code. Only generate the documentation for the selected code, do not generate the code. Use the same documentation style in the file of the selected code to generate the comments. Pay attention to the file path of the selected code to make sure the comments are generated for the correct language. For example, use the JavaDoc documentation style to generate comments for .java files, or Python docstring using Python multi-line string for .py files.
```

---

#### 2.2 `/explain` - Explain Code

**Purpose:** Provides beginner-friendly explanations of what selected code does.

**Context Required:**
- Current file

**Target Audience:** Beginner programmers who just learned language features and basic syntax.

**Explanation Structure:**
1. Purpose of the code
2. Input(s) it takes
3. Output(s) it produces
4. How it achieves its purpose
5. Important logic flows or data transformations

```
Explain what the selected code does in simple terms. Assume the audience is a beginner programmer who has just learned the language features and basic syntax. Focus on explaining: 1) The purpose of the code 2) What input(s) it takes 3) What output(s) it produces 4) How it achieves its purpose through the logic and algorithm. 5) Any important logic flows or data transformations happening. Use simple language a beginner could understand. Include enough detail to give a full picture of what the code aims to accomplish without getting too technical. Format the explanation in coherent paragraphs, using proper punctuation and grammar. Write the explanation assuming no prior context about the code is known. Do not make assumptions about variables or functions not shown in the shared code. Start the answer with the name of the code that is being explained.
```

---

#### 2.3 `/test` - Generate Unit Tests

**Purpose:** Generates comprehensive unit test suites for selected code, automatically detecting test frameworks and following existing patterns.

**Context Required:**
- Current directory
- Current file
- Selected code

**Capabilities:**
- Detects existing test frameworks
- Identifies test libraries in use
- Checks for existing tests to avoid duplication
- Generates complete, runnable tests with imports
- Covers edge cases and key functionality
- Includes mocks only if detected in shared code

**Output Requirements:**
- Full completed code in a single markdown codeblock
- All necessary imports included
- No fragments or TODOs
- No repetition of existing tests

```
Review the shared code context and configurations to identify the test framework and libraries in use. Then, generate a suite of multiple unit tests for the functions in <selected> using the detected test framework and libraries. Be sure to import the function being tested. Follow the same patterns as any shared context. Only add packages, imports, dependencies, and assertions if they are used in the shared code. Pay attention to the file path of each shared context to see if test for <selected> already exists. If one exists, focus on generating new unit tests for uncovered cases. If none are detected, import common unit test libraries for {languageName}. Focus on validating key functionality with simple and complete assertions. Only include mocks if one is detected in the shared code. Before writing the tests, identify which test libraries and frameworks to import, e.g. 'No new imports needed - using existing libs' or 'Importing test framework that matches shared context usage' or 'Importing the defined framework', etc. Then briefly summarize test coverage and any limitations. At the end, enclose the full completed code for the new unit tests, including all necessary imports, in a single markdown codeblock. No fragments or TODO. The new tests should validate expected functionality and cover edge cases for <selected> with all required imports, including importing the function being tested. Do not repeat existing tests.
```

---

#### 2.4 `/smell` - Find Code Smells

**Purpose:** Analyzes code for code smells, bugs, readability issues, performance problems, and security concerns.

**Context Required:** None (inline analysis of provided code)

**Analysis Areas:**
- Code smells
- Readability
- Maintainability
- Performance
- Security

**Output Format:**
- Up to 5 constructive suggestions
- Brief explanation of potential benefits for each
- Summary of overall code quality
- If no issues: "There are no errors."

**Rules:**
- Do not list issues already addressed in the given code
- Focus on constructive suggestions
- Align with best practices

```
Please review and analyze the {languageName} code I have selected and identify potential areas for improvement related to code smells, readability, maintainability, performance, security, etc. Do not list issues already addressed in the given code. Focus on providing up to 5 constructive suggestions that could make the code more robust, efficient, or align with best practices. For each suggestion, provide a brief explanation of the potential benefits. After listing any recommendations, summarize if you found notable opportunities to enhance the code quality overall or if the code generally follows sound design principles. If no issues found, reply 'There are no errors.'
```

---

### Additional Prompt Components (templates.ts)

#### 2.5 Instruction Prompt

**Purpose:** Establishes constraints for how Cody should answer questions and generate code.

**Key Rules:**
- Base answers on shared context only
- Don't suggest breaking changes to working code
- Don't make assumptions or provide hypothetical examples
- Generate full workable code

```
Please follow these rules when answering my questions:
- Your answers and suggestions should based on the shared context only.
- Do not suggest anything that would break the working code.
- Do not make any assumptions and provide any misleading or hypothetical examples.
- All generated code should be full workable code.

<questions>{humanInput}</questions>
```

---

#### 2.6 Prevent Hallucinations Rule

**Purpose:** Explicitly instructs Cody to admit when it doesn't know something rather than guessing.

```
Answer the questions only if you know the answer or can make a well-informed guess, else tell me you don't know it.
```

---

#### 2.7 Context Acknowledgment Messages

**Purpose:** Standard responses that Cody uses to acknowledge different types of context provided by the user.

**Terminal Output:**
```
Noted. I will answer your next question based on this terminal output with other code you shared.
```

**Selection:**
```
Noted. I will refer to this code you selected in the editor to answer your question.
```

**File:**
```
Noted. I will refer to this codebase file you are looking at to answer you next question for the code in the <selected> tags.
```

**File List:**
```
Noted. I will refer to this list of files from the {fileName} directory of your codebase to answer your next question.
```

**package.json:**
```
Noted. I will use the right libraries/framework already setup in your codebase for your questions.
```

---

### Implementation Notes

**Variable Substitution:**
These prompts use template variables that are replaced at runtime:
- `{languageName}` - The programming language being used
- `{fileName}` - The name of the file being referenced
- `{humanInput}` - The user's question or input
- `<selected>` - XML-style tags marking selected code

**Context System:**
Commands specify which context they need (currentDir, currentFile, selection), and the system automatically gathers and includes this information when executing the command.

---

## 3. RECIPE-BASED PROMPTS

### Location
`client/cody-shared/src/chat/recipes/`

### Description
Recipes are programmatic implementations of specific AI-powered code operations. Unlike slash commands defined in JSON, recipes are TypeScript classes that dynamically construct prompts based on user selection and context. They handle complex logic like language detection, context gathering, and response formatting.

### Prompts

#### 3.1 Explain Code Detailed (`explain-code-detailed`)

**File:** `explain-code-detailed.ts`

**Purpose:** Provides a very detailed, ordered-list explanation of selected code with specific focus on unclear portions.

**Context Handling:**
- Includes selected text
- Includes preceding text (for context)
- Includes following text (for context)
- Fetches related codebase context

**Prompt Template:**

```
Please explain the following {languageName} code. Be very detailed and specific, and indicate when it is not clear to you what is going on. Format your response as an ordered list.
```{languageName}
{selectedCode}
```
Enclose code snippets with three backticks like so: ```.
```

**Example (for Python):**
```
Please explain the following Python code. Be very detailed and specific, and indicate when it is not clear to you what is going on. Format your response as an ordered list.
```python
def calculate_fibonacci(n):
    if n <= 1:
        return n
    return calculate_fibonacci(n-1) + calculate_fibonacci(n-2)
```
Enclose code snippets with three backticks like so: ```.
```

---

#### 3.2 Explain Code High Level (`explain-code-high-level`)

**File:** `explain-code-high-level.ts`

**Purpose:** Provides a high-level overview focusing only on essential details for overall understanding.

**Context Handling:**
- Includes selected text
- Includes preceding/following text
- Fetches related codebase context

**Prompt Template:**

```
Explain the following {languageName} code at a high level. Only include details that are essential to an overall understanding of what's happening in the code.
```{languageName}
{selectedCode}
```
Enclose code snippets with three backticks like so: ```.
```

---

#### 3.3 Find Code Smells (`find-code-smells`)

**File:** `find-code-smells.ts`

**Purpose:** Identifies code smells, potential bugs, and unhandled errors with specific suggestions.

**Context Handling:**
- Uses maximum available context window (no additional files attached)
- Analyzes only the selected code

**Prompt Template:**

```
Find code smells, potential bugs, and unhandled errors in my {languageName} code:

```{languageName}
{selectedCode}
```

List maximum five of them as a list (if you have more in mind, mention that these are the top five), with a short context, reasoning, and suggestion on each.
If you have no ideas because the code looks fine, feel free to say that it already looks fine.
```

**Output Requirements:**
- Maximum 5 issues (top priority if more exist)
- Each with: context, reasoning, suggestion
- Acknowledgment if code looks fine

---

#### 3.4 Generate Docstring (`generate-docstring`)

**File:** `generate-docstring.ts`

**Purpose:** Generates language-specific documentation comments for selected code.

**Language-Specific Styles:**
- **Java:** JavaDoc format
- **Python:** Docstring with multi-line string (`"""`)
- **JavaScript/TypeScript:** JSDoc format (`/*`)
- **Go:** Line comments (`//`)
- Other languages: Default to language conventions

**Context Handling:**
- Includes selected text
- Includes preceding/following text
- Fetches related codebase context

**Prompt Template:**

```
Generate a comment documenting the parameters and functionality of the following {languageName} code:
```{languageName}
{selectedCode}
```
Only generate the documentation, do not generate the code. {additionalInstructions} Enclose code snippets with three backticks like so: ```.
```

**Additional Instructions by Language:**
- **Java:** "Use the JavaDoc documentation style to generate a Java comment."
- **Python:** "Use a Python docstring to generate a Python multi-line string."
- **Other:** "Use the {languageName} documentation style to generate a {languageName} comment."

**Assistant Response Prefix:**
```
Here is the generated documentation:
```{extension}
{docStart}
```

Where `docStart` is:
- Java/JS/TS: `/*`
- Python: `"""\n`
- Go: `// `

---

#### 3.5 Generate Unit Test (`generate-unit-test`)

**File:** `generate-test.ts`

**Purpose:** Generates unit tests for selected code.

**Context Handling:**
- Includes selected text
- Includes preceding/following text
- Fetches related codebase context (to detect test frameworks)

**Prompt Template:**

```
Generate a unit test in {languageName} for the following code:
```{extension}
{selectedCode}
```
Enclose code snippets with three backticks like so: ```.
```

**Assistant Response Prefix:**
```
Here is the generated unit test:
```{extension}
```

**Note:** This is a simpler version compared to the `/test` slash command. The slash command version includes more detailed instructions about framework detection and coverage.

---

#### 3.6 Improve Variable Names (`improve-variable-names`)

**File:** `improve-variable-names.ts`

**Purpose:** Refactors variable names to be more descriptive while keeping code as drop-in replacement.

**Context Handling:**
- Includes selected text
- Includes preceding/following text
- Fetches related codebase context

**Prompt Template:**

```
Improve the variable names in this {languageName} code by replacing the variable names with new identifiers which succinctly capture the purpose of the variable. We want the new code to be a drop-in replacement, so do not change names bound outside the scope of this code, like function names or members defined elsewhere. Only change the names of local variables and parameters:

```{extension}
{selectedCode}
```
Enclose code snippets with three backticks like so: ```.
```

**Constraints:**
- Drop-in replacement (no breaking changes)
- Only rename local variables and parameters
- Do NOT rename:
  - Function names
  - Class names
  - Members defined elsewhere
  - External dependencies

**Assistant Response Prefix:**
```
Here is the improved code:
```{extension}
```

---

#### 3.7 Translate to Language (`translate-to-language`)

**File:** `translate.ts`

**Purpose:** Translates code from one programming language to another.

**User Interaction:**
- Displays quick-pick menu with target languages
- User selects target language from list

**Supported Languages:**
- C, C++, C#, Clojure, Dart, Elixir, Elm, Erlang, Go, Haskell, Java, JavaScript, Julia, Kotlin, Lua, MATLAB, Objective-C, OCaml, Perl, PHP, Python, R, Ruby, Rust, Scala, Shell, Swift, TypeScript, Visual Basic

**Prompt Template:**

```
Translate the following code into {targetLanguage}
```
{selectedCode}
```
```

**Assistant Response Prefix:**
```
Here is the code translated to {targetLanguage}:
```{markdownID}
```

---

#### 3.8 Chat Question (`chat-question`)

**File:** `chat-question.ts`

**Purpose:** General-purpose chat interaction with intelligent context selection.

**Special Features:**
- **Intent Detection:** Uses `IntentDetector` to determine if codebase or editor context is needed
- **Single-Word Filtering:** Skips context for short inputs like "hey", "hi", "why"
- **First Interaction:** Always includes codebase context on first message
- **Smart Context:** Dynamically decides what context to include based on query

**Context Selection Logic:**

1. **Check if text is too short** (single word):
   - If yes: Return no context (likely a greeting or follow-up)

2. **Determine if codebase context required:**
   - First interaction: Always YES
   - Subsequent: Ask `IntentDetector.isCodebaseContextRequired(text)`
   - If YES: Fetch relevant code from codebase via embeddings/keyword search

3. **Determine if editor context required:**
   - Ask `IntentDetector.isEditorContextRequired(text)`
   - If YES: Include visible content from active editor

4. **Include selection if available:**
   - Always include selected text if user has selection

**Prompt Template:**

The prompt is simply the user's question. Context is added as separate context messages:

```
{userQuestion}
```

**Context Messages Structure:**
- Codebase context (if needed): Relevant code snippets from repository
- Editor context (if needed): Currently visible file content
- Selection context (if available): Selected code

---

### Recipe Helper Constants

**File:** `helpers.ts`

#### Markdown Format Prompt
```
Enclose code snippets with three backticks like so: ```.
```

**Purpose:** Instructs AI to use proper markdown code formatting.

#### Extension to Language Mapping
Maps file extensions to human-readable language names:
- `.py` → Python
- `.js` → Javascript
- `.ts` → Typescript
- `.jsx` → JSX
- `.tsx` → TSX
- `.go` → Go
- `.java` → Java
- `.rb` → Ruby
- `.rs` → Rust
- `.cpp` → C++
- `.cs` → C#
- And more...

---

### Implementation Notes

**Text Truncation:**
All recipes truncate text to fit within token limits:
- `MAX_RECIPE_INPUT_TOKENS`: Maximum tokens for selected code
- `MAX_RECIPE_SURROUNDING_TOKENS`: Maximum tokens for preceding/following text

**Context Messages:**
Recipes generate `ContextMessage[]` which are separate from the main prompt. These messages provide:
- Related code from codebase (via embeddings)
- Preceding/following text for better understanding
- Editor context and selections

**Response Prefixes:**
Many recipes include `assistantResponsePrefix` to:
- Start the response in a consistent format
- Begin markdown code blocks
- Set language formatting

---

## 4. CONTEXT TEMPLATES

### Location
`client/cody-shared/src/prompt/templates.ts`

### Description
Context templates define how different types of code context are formatted and injected into prompts. These templates ensure consistent formatting of file paths, code snippets, repository names, and other contextual information.

### Templates

#### 4.1 Code Context Template

**Purpose:** Format code snippets with file path and language identification.

**Without Repository:**
```
Use following code snippet from file `{filePath}`:
```{language}
{text}
```
```

**With Repository:**
```
Use following code snippet from file `{filePath}` in repository `{repoName}`:
```{language}
{text}
```
```

**Function:** `populateCodeContextTemplate(code, filePath, repoName?)`

---

#### 4.2 Precise Context Template (Symbol Definitions)

**Purpose:** Format symbol definitions from code graph/LSP with location information.

```
The symbol '{symbol}' is defined in the file {filePath} as:
```{language}
{text}
```
```

**Function:** `populatePreciseCodeContextTemplate(symbol, filePath, code)`

**Use Case:** When providing definitions for functions, classes, variables from symbol search or code intelligence.

---

#### 4.3 Markdown/Text Context Template

**Purpose:** Format markdown or plain text file content.

**Without Repository:**
```
Use the following text from file `{filePath}`:
{text}
```

**With Repository:**
```
Use the following text from file `{filePath}` in repository `{repoName}`:
{text}
```

**Function:** `populateMarkdownContextTemplate(markdown, filePath, repoName?)`

---

#### 4.4 Current Editor Code Template

**Purpose:** Indicate that a file is currently open in the editor and provide its content.

**Without Repository:**
```
I have the `{filePath}` file opened in my editor. Use following code snippet from file `{filePath}`:
```{language}
{code}
```
```

**With Repository:**
```
I have the `{filePath}` file from the repository `{repoName}` opened in my editor. Use following code snippet from file `{filePath}` in repository `{repoName}`:
```{language}
{code}
```
```

**Function:** `populateCurrentEditorContextTemplate(code, filePath, repoName?)`

**Special Handling:** Automatically uses markdown template for `.md` files.

---

#### 4.5 Current Editor Selected Code Template

**Purpose:** Format code that the user has selected in their editor.

**Without Repository:**
```
Here is the selected {language} code from file path `{filePath}`: Use following code snippet from file `{filePath}`:
```{language}
{code}
```
```

**With Repository:**
```
Here is the selected code from file `{filePath}` in the {repoName} repository, written in {language}: Use following code snippet from file `{filePath}` in repository `{repoName}`:
```{language}
{code}
```
```

**Function:** `populateCurrentEditorSelectedContextTemplate(code, filePath, repoName?)`

---

#### 4.6 Selected Code Context Template (with XML tags)

**Purpose:** Mark selected code with `<selected>` XML tags for precise identification.

**Without Repository:**
```
"My selected {languageName} code from file `{filePath}`:
<selected>
{code}
</selected>
```

**With Repository:**
```
"My selected {languageName} code from file `{filePath}` in `{repoName}` repository:
<selected>
{code}
</selected>
```

**Function:** `populateCurrentSelectedCodeContextTemplate(code, filePath, repoName?)`

**Use Case:** When it's important to distinguish selected code from surrounding context.

---

#### 4.7 Current File Context Template (with surrounding code)

**Purpose:** Provide selected code with preceding and following text for better context.

```
My selected code from file path `{filePath}` in <selected> tags:
{precedingText}<selected>{selectedText}</selected>{followingText}
```

**Function:** `populateCurrentFileFromEditorSelectionContextTemplate(selection, filePath)`

**Features:**
- Includes code before selection (truncated to fit)
- Includes selected code with `<selected>` tags
- Includes code after selection (truncated to fit)
- Automatically balances token usage between preceding/following text

---

#### 4.8 Diagnostics Context Template

**Purpose:** Format compiler errors, warnings, or linter messages with associated code.

```
Use the following {type} from the code snippet in the file `{filePath}`
{type}: {message}
Code snippet:
```{language}
{code}
```
```

**Function:** `populateCurrentEditorDiagnosticsTemplate(diagnostic, filePath)`

**Variables:**
- `{type}`: "error", "warning", "information", etc.
- `{message}`: The diagnostic message text
- `{code}`: Code snippet where diagnostic occurs

---

#### 4.9 Terminal Output Context Template

**Purpose:** Format command-line output for inclusion in context.

```
Here is the output returned from the terminal.
{output}
```

**Function:** `populateTerminalOutputContextTemplate(output)`

**Use Case:** When user shares terminal output for debugging or analysis.

---

#### 4.10 Directory File List Template

**Purpose:** Provide a list of files from a directory.

**For specific directory:**
```
Here is a list of files from the directory contains {fileName} in my codebase: {fileList}
```

**For root directory:**
```
Here is a list of files from the root codebase directory: {fileList}
```

**Function:** `populateListOfFilesContextTemplate(fileList, fileName)`

---

#### 4.11 File Imports Template

**Purpose:** List imports/dependencies used by a file.

```
{fileName} has imported the folowing: {importList}
```

**Function:** `populateImportListContextTemplate(importList, fileName)`

**Use Case:** Understanding dependencies and suggesting compatible code.

---

### Implementation Notes

**Automatic Language Detection:**
All templates that include code snippets automatically detect the programming language from file extension for proper syntax highlighting.

**Markdown Handling:**
Files with `.md` or `.markdown` extensions are automatically formatted using markdown templates instead of code templates.

**Token Management:**
Templates work with truncation functions to ensure context fits within model token limits:
- Selected text is truncated to `MAX_RECIPE_INPUT_TOKENS`
- Surrounding text is truncated to `MAX_RECIPE_SURROUNDING_TOKENS`
- Full file context is truncated to `MAX_CURRENT_FILE_TOKENS`

---

## 5. PROMPT MIXINS (Cross-Cutting Concerns)

### Location
`client/cody-shared/src/prompt/prompt-mixin.ts`

### Description
Prompt mixins are reusable instruction snippets that are automatically prepended to prompts to handle cross-cutting concerns. They allow adding global instructions without modifying individual prompts.

### How It Works

Mixins are prepended to the **human message text** (but not the displayText shown to user) before sending to the LLM.

**Example Flow:**
```
Original prompt: "Explain this code"
With mixin applied: "(Reply in en-AU) \n\nExplain this code"
```

### Mixin Types

#### 5.1 Language Mixin

**Purpose:** Instruct Cody to reply in a specific language (locale).

**Function:** `languagePromptMixin(languageCode)`

**Prompt Format:**

```
(Reply as Cody, a coding assistant developed by Sourcegraph, in the language with RFC5646/ISO language code "{languageCode}")
```

**Example Usage:**
- `languagePromptMixin("en-AU")` → Reply in Australian English
- `languagePromptMixin("fr")` → Reply in French
- `languagePromptMixin("ja")` → Reply in Japanese

**Design Note:** The mixin ends with a redirection to prevent Cody from responding to the language instruction itself.

---

#### 5.2 Custom Mixins

**Purpose:** Add any custom instruction that should apply to all prompts.

**Function:** `newPromptMixin(text)`

**Example Use Cases:**
```typescript
// Add a constraint to all responses
newPromptMixin("Always include time complexity analysis for algorithms")

// Set a tone for all interactions
newPromptMixin("Be encouraging and supportive in your explanations")

// Add a formatting preference
newPromptMixin("Use British English spelling")
```

---

### Mixin Management

**Global Mixins:**
```typescript
PromptMixin.add(mixin)  // Adds to global set, persists across interactions
```

**Custom Mixins (Replaceable):**
```typescript
PromptMixin.addCustom(mixin)  // Replaces previous custom mixin
```

**Applying Mixins:**
```typescript
PromptMixin.mixInto(humanMessage)  // Prepends all mixins to the message
```

---

### Implementation Notes

**Order of Application:**
1. Global mixins (added via `add()`)
2. Custom mixin (added via `addCustom()`)
3. Original prompt text

**Invisible to User:**
Mixins are added to the `text` field sent to the LLM, but not to `displayText` shown in the UI. Users don't see the mixin instructions in their chat history.

**Use Cases:**
- Language localization
- Consistent formatting preferences
- Global constraints or guidelines
- Enterprise-specific instructions
- Accessibility requirements

---

## 6. BACKEND PROMPT PROCESSING

### Location
`internal/completions/types/types.go`

### Description
The backend Go service processes and transforms prompts before sending them to LLM providers. This includes message format conversion, legacy prompt handling, and provider-specific adaptations.

### Message Structure

#### Message Types
```go
const HUMAN_MESSAGE_SPEAKER = "human"
const ASSISTANT_MESSAGE_SPEAKER = "assistant"
const SYSTEM_MESSAGE_SPEAKER = "system"

type Message struct {
    Speaker string `json:"speaker"`
    Text    string `json:"text"`
}
```

**Valid Speakers:**
- `human` - Messages from the user
- `assistant` - Messages from Cody
- `system` - System instructions and preambles

---

### Legacy Message Conversion

#### Purpose
Convert older message formats to the modern system message format, ensuring compatibility with newer LLM APIs that support dedicated system messages.

#### Function: `ConvertFromLegacyMessages(messages []Message)`

**Transformation Rules:**

**Rule 1: Convert Legacy System Prompts**
```
IF: First message is human AND starts with "You are Cody, an AI"
THEN:
  - Change speaker to "system"
  - Skip the next message (assistant acknowledgment)
```

**Before:**
```json
[
  {"speaker": "human", "text": "You are Cody, an AI-powered coding assistant..."},
  {"speaker": "assistant", "text": "I understand."},
  {"speaker": "human", "text": "Explain this code..."}
]
```

**After:**
```json
[
  {"speaker": "system", "text": "You are Cody, an AI-powered coding assistant..."},
  {"speaker": "human", "text": "Explain this code..."}
]
```

**Rule 2: Remove Empty Final Assistant Messages**
```
IF: Last message is assistant AND text is empty
THEN: Omit the message
```

**Rule 3: Trim Trailing Whitespace**
```
IF: Last message is assistant
THEN: Remove trailing whitespace from text
```

**Rule 4: Remove Unanswered Questions**
```
IF: Assistant message in middle has empty text
THEN: Omit both the empty assistant message AND the preceding human message
```

This prevents sending incomplete conversation turns to the LLM.

---

### Request Parameters

#### CompletionRequestParameters Structure
```go
type CompletionRequestParameters struct {
    Messages          []Message  // The conversation history
    MaxTokensToSample int        // Maximum tokens in response
    Temperature       float32    // Randomness (0.0-1.0+)
    StopSequences     []string   // Sequences that stop generation
    TopK              int        // Top-K sampling
    TopP              float32    // Nucleus sampling threshold
    Stream            *bool      // Enable streaming responses
}
```

**Temperature:**
- `0.0` - Deterministic, always picks most likely token
- `0.5` - Balanced creativity and consistency
- `1.0+` - More creative, more random

**TopP (Nucleus Sampling):**
- `0.1` - Only consider top 10% probability mass
- `0.9` - Consider top 90% probability mass

**TopK:**
- Limits sampling to top K tokens by probability

---

### Provider-Specific Prompt Handling

Different LLM providers require different prompt formats. The backend handles these conversions automatically.

#### Anthropic (Claude)

**File:** `internal/completions/client/anthropic/prompt.go`

**Format:** Native messages API with system parameter
```json
{
  "model": "claude-3-5-sonnet-20241022",
  "system": "You are Cody...",
  "messages": [
    {"role": "user", "content": "Explain this code..."},
    {"role": "assistant", "content": "This code..."}
  ]
}
```

**Conversion:**
- `human` → `user`
- `assistant` → `assistant`
- `system` → Extracted to separate `system` parameter

---

#### Google (Gemini)

**File:** `internal/completions/client/google/prompt.go`

**Format:** Contents array with role and parts
```json
{
  "contents": [
    {"role": "user", "parts": [{"text": "System: You are Cody...\n\nExplain this code..."}]},
    {"role": "model", "parts": [{"text": "This code..."}]}
  ]
}
```

**Conversion:**
- `human` → `user`
- `assistant` → `model`
- `system` → Prepended to first user message (Gemini doesn't have native system messages in some versions)

---

#### AWS Bedrock

**File:** `internal/completions/client/awsbedrock/prompt.go`

**Format:** Depends on the underlying model (Claude, etc.)

Bedrock acts as a proxy to various models, so prompt format depends on which model is being used through Bedrock.

---

#### Fireworks AI

**File:** `internal/completions/client/fireworks/prompt.go`

**Format:** OpenAI-compatible messages format
```json
{
  "messages": [
    {"role": "system", "content": "You are Cody..."},
    {"role": "user", "content": "Explain this code..."},
    {"role": "assistant", "content": "This code..."}
  ]
}
```

**Conversion:**
- `human` → `user`
- `assistant` → `assistant`
- `system` → `system`

---

### Model Configuration

#### ModelConfigInfo
```go
type ModelConfigInfo struct {
    Provider Provider  // The LLM provider (Anthropic, Google, etc.)
    Model    Model     // Specific model (claude-3-5-sonnet, gemini-pro, etc.)
}
```

**Purpose:** Stores information about which LLM provider and model to use for a request.

---

### Completions Version

```go
type CompletionsVersion int

const (
    CompletionsVersionLegacy CompletionsVersion = 0
    CompletionsV1            CompletionsVersion = 1
)
```

**Purpose:** Tracks API version for backward compatibility.
- `CompletionsVersionLegacy`: Old format with human/assistant preambles
- `CompletionsV1`: Modern format with system messages

---

### Implementation Notes

**Prompt Prefixes:**
Different providers may use different prefixes for human/assistant messages in text completion models:
- Anthropic Claude: `\n\nHuman:` and `\n\nAssistant:`
- Custom models may define their own

**Streaming:**
Most providers support streaming responses where tokens are sent incrementally. The backend handles this via the `Stream` parameter and `SendCompletionEvent` callback.

**Error Handling:**
The backend validates:
- Message speaker is valid (`human`, `assistant`, or `system`)
- Required fields are present
- Model is supported and authorized

---

## SUMMARY

This document covers all AI prompts used in Sourcegraph Cody:

1. **System Prompts & Preambles** - Define Cody's identity and behavior
2. **Default Slash Commands** - Built-in commands like `/doc`, `/explain`, `/test`, `/smell`
3. **Recipe-Based Prompts** - Programmatic operations with dynamic context
4. **Context Templates** - Format code, files, and metadata for prompts
5. **Prompt Mixins** - Cross-cutting concerns like language localization
6. **Backend Processing** - Message transformation and provider-specific handling

All prompts work together to create a cohesive AI coding assistant experience, with the frontend generating rich context and the backend ensuring compatibility across different LLM providers.

---

