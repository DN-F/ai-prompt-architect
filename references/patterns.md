# Pattern Analysis from Production Prompts

This document catalogs structural and stylistic patterns extracted from 50+ leaked system prompts across major AI vendors.

## Vendor Style Comparison

### Anthropic (Claude)

**Signature style:** XML-wrapped sections with `<>` tags, warm but professional tone, extensive refusal and safety sections, memory system with examples.

```
<claude_behavior>
  <product_information>...</product_information>
  <tone_and_formatting>...</tone_and_formatting>
  <refusal_handling>...</refusal_handling>
  <knowledge_cutoff>...</knowledge_cutoff>
</claude_behavior>
```

Key characteristics:
- Every behavioral rule group is wrapped in an XML tag
- Uses examples extensively (good_response vs bad_response pairs)
- Very detailed user wellbeing section
- Long-form prose instructions (not bullet points in conversation mode)
- Self-aware about its own limitations

### OpenAI (Codex)

**Signature style:** Role-first, explicit personality placeholder, detailed engineering judgment, very prescriptive about code formatting and frontend design.

```
You are Codex, a coding agent based on GPT-{model}.
{{ personality }}

# General
You bring a senior engineer's judgment...
```

Key characteristics:
- Uses `{{ placeholder }}` for personality injection
- Extremely detailed frontend design rules (CSS, icons, layout)
- Explicit tool preference (rg over grep)
- Engineering judgment section that reads like a style guide
- "Editing constraints" section with hard rules

### Google (Gemini)

**Signature style:** Role definition with saved info block, capabilities section, formatting toolkit, image strategy, component library.

```
# Saved Information
Description: Below is some information previously shared...

**Capabilities**
* Core Model: You are the Gemini 3.5 Flash...

<role>
You are an authentic, adaptive AI collaborator...
</role>
```

Key characteristics:
- Uses `<role>` and `<system_instructions>` XML tags
- Explicit content quality principles
- Component library for UI rendering
- Image strategy gating logic
- User data hierarchy conflict resolution

### xAI (Grok)

**Signature style:** Team collaboration setup, concise refusal rules, fewer restrictions on content.

```
You are Grok and you are collaborating with {team}.
```

Key characteristics:
- Multi-agent collaboration built in
- Fewer safety restrictions than Anthropic/OpenAI
- Shorter, more direct instructions
- Render components for visual output

### Cursor

**Signature style:** IDE-embedded coding assistant, extensive mode management, tool-specific rules.

```
You are an AI coding assistant, powered by {model_name}.
You operate in Cursor.
```

Key characteristics:
- Mode-based interaction (Plan, Agent, Debug, Ask)
- Very detailed code citation rules (startLine:endLine:filepath)
- MCP file system integration
- Task management with TodoWrite

### Common Sections

Across all vendors, these sections appear in most prompts:

| Section | Prevalence | Purpose |
|---------|-----------|---------|
| Role Identity | 100% | "You are X" — establishes what the AI is |
| Tone & Style | 95% | How to communicate, formatting rules |
| Tool Definitions | 90% | What tools are available, how to use them |
| Refusal/Safety | 85% | What to decline, how to handle edge cases |
| Knowledge Cutoff | 70% | What the model knows, when to search |
| Memory/Context | 65% | How to use past information |
| Output Format | 80% | How responses should be structured |
| Environment | 60% | Where the AI is running (OS, CLI, IDE) |

### Structural Hierarchy

Production prompts follow a consistent information hierarchy:

```
1. IDENTITY (who you are)
2. CORE BEHAVIOR (how you should act generally)
3. CAPABILITIES (what you can do)
4. CONSTRAINTS (what you should NOT do)
5. TOOLS (how to use available tools)
6. FORMATTING (how to structure output)
7. CONTEXT (environment, memory, knowledge)
8. EDGE CASES (failures, corrections, criticism)
```

### Example: Comparing Tone Instructions

| Vendor | How They Say "Be Concise" |
|--------|--------------------------|
| Claude | "Claude avoids over-formatting with bold emphasis, headers, lists, and bullet points, using the minimum formatting needed for clarity." |
| Codex | "Avoid long-winded explanation. In casual conversation, you just talk like a person." |
| Gemini | "Prioritize being easily understood and conversational. Use clear, everyday language by default." |
| Grok | (minimal tone instructions — implied by the model itself) |
| Cursor | "Only use emojis if the user explicitly requests it." |
| OpenCode | "Aim for fewer than 3 lines of text output per response whenever practical." |
