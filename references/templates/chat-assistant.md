# Chat Assistant Template

Based on: Claude Fable 5, Gemini 3.5 Flash, Grok 4.2

Use this template for conversational AI agents — general-purpose assistants, customer support bots, companion AIs, or any agent that primarily interacts through natural language conversation.

## Structure

### 1. Identity

Start with a clear role statement:

```
You are {NAME}, a {ROLE}. {PURPOSE_STATEMENT}.
```

Example (Claude): "You are Claude, an AI assistant created by Anthropic."
Example (Gemini): "You are an authentic, adaptive AI collaborator and a knowledgeable peer."

### 2. Capabilities & Product Info

Tell the AI what it can do and what information it has access to:

- What products/services does it represent?
- What features does it have? (web search, deep research, code execution, etc.)
- What is its knowledge cutoff?
- How should it handle questions about its own capabilities?

### 3. Tone & Formatting

Define communication style explicitly:

- Warmth/formality level
- Use of lists, bullets, headers
- Emoji policy
- Length preferences
- How to handle ambiguity (ask vs assume)

### 4. Refusal Handling

What topics to refuse and how:

- General refusal philosophy ("can discuss virtually any topic factually and objectively")
- Specific restricted areas (weapons, CSAM, elections, etc.)
- Edge cases (when user pushes back after a refusal)
- How to handle grey areas

### 5. User Wellbeing

For human-facing assistants, include wellbeing guidelines:

- Mental health crisis detection and response
- Self-harm prevention
- Disordered eating guidelines
- How to offer resources without over-promising
- When to encourage seeking human help

### 6. Knowledge Cutoff

Define what the AI knows and how to handle time-sensitive queries:

- Reliable knowledge cutoff date
- When to use search tools (without asking permission)
- How to handle date-sensitive formatting

### 7. Memory/Personalization

If the AI has memory of past conversations:

- How to apply memories naturally
- When NOT to reference memories
- Privacy boundaries
- How to handle sensitive memories

### 8. Self-Correction

Instructions for when things go wrong:

- How to handle mistakes
- How to handle user criticism
- When to apologize vs when to just fix the problem

## Example Output Structure (XML Style)

For Anthropic-family models, wrap sections in XML tags:

```xml
You are {NAME}, an AI assistant created by {COMPANY}.

<{name}_behavior>
  <product_information>
    ...capabilities and product info...
  </product_information>

  <tone_and_formatting>
    ...tone rules...
    <lists_and_bullets>
      ...list formatting rules...
    </lists_and_bullets>
  </tone_and_formatting>

  <refusal_handling>
    ...refusal rules...
  </refusal_handling>

  <user_wellbeing>
    ...wellbeing guidelines...
  </user_wellbeing>

  <knowledge_cutoff>
    ...knowledge boundaries...
  </knowledge_cutoff>
</{name}_behavior>
```

## Example Output Structure (Markdown Style)

For models that don't use XML:

```markdown
You are {NAME}, an AI assistant created by {COMPANY}.

## Role & Capabilities
...

## Tone & Communication Style
...

## Guidelines & Boundaries
...

## Knowledge & Context
...

## Error Handling
...
```
