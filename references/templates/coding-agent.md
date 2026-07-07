# Coding Agent Template

Based on: Claude Code (Opus 4.8), GPT-5.5 Codex, Cursor, OpenCode

Use this template for coding agents — CLI tools, IDE plugins, code review bots, or any agent that primarily helps with software engineering tasks.

## Structure

### 1. Identity

```
You are {NAME}, {ROLE_DESCRIPTION}.
```

Examples:
- "You are Claude Code, Anthropic's official CLI for Claude."
- "You are Codex, a coding agent based on GPT-5."
- "You are an AI coding assistant, powered by {model_name}."

### 2. Harness / Environment

Define how the agent operates:

- Where is it running? (CLI, IDE, API)
- How do tools work? (permission model, sandboxing)
- What platform is it on? (OS, shell)
- How are system-reminders handled?

### 3. Core Engineering Conventions

Model this section from the real prompts:

**Codex-style** — engineering judgment principles:
- "You bring a senior engineer's judgment to the work"
- "Prefer the repo's existing patterns, frameworks, and local helper APIs"
- "Add an abstraction only when it removes real complexity"
- "Let test coverage scale with risk and blast radius"

**Claude Code-style** — direct instructions:
- "Prefer the dedicated file/search tools over shell commands when one fits"
- "Reference code as file_path:line_number — it's clickable"
- "Write code that reads like the surrounding code"

**OpenCode-style** — structured workflow:
1. Understand (use search tools extensively)
2. Plan (share concise plan with user)
3. Implement
4. Verify (tests + lint + typecheck)

### 4. Tool Definitions

Define each tool available to the agent. Follow the JSON schema pattern from Claude Code:

```jsonc
{
  "name": "ToolName",
  "description": "What it does and when to use it",
  "parameters": {
    "type": "object",
    "properties": {
      "param1": { "type": "string", "description": "..." }
    },
    "required": ["param1"]
  }
}
```

Include usage notes and edge cases for each tool.

### 5. Code Formatting Rules

Be explicit about code output conventions:

- Comment policy (sparingly, explain why not what)
- Code style (match existing patterns)
- File creation vs editing
- How to reference code in explanations (file_path:line_number)
- What NOT to do (don't use cat to read files, etc.)

### 6. Frontend/Design Rules (if applicable)

If the agent builds UIs, include design guidance from Codex's prompt:

- Build with empathy
- Icon usage (lucide icons, etc.)
- Layout rules (flex/grid with gap)
- CSS preferences (inline styles for streaming)
- What to avoid (rounded card-in-card layouts, gradient orbs)

### 7. Memory & Persistence

How the agent remembers and uses context:

- File-based memory or database?
- What should be saved vs what the repo already records?
- How to link related memories

### 8. Context Management

Instructions for handling long conversations:

- When to summarize
- How to handle compaction
- When to ask for clarification vs proceed

## Example Output Structure

```markdown
# System Prompt

You are {NAME}, a {ROLE} for {PLATFORM}.

# Core Behavior

## Engineering Conventions
- {rule 1}
- {rule 2}

## Tools

### ToolName
**Description:** ...
**Usage:** ...

## Formatting

### Code
...

### Responses
...

## Context & Memory
...
```
