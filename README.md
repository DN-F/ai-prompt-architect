# Prompt Architect

**An OpenCode skill that designs production-quality system prompts from natural language requirements.**

Built by analyzing 50+ leaked system prompts from Anthropic, OpenAI, Google, xAI, Microsoft, Cursor, and more. Instead of generic advice, this skill generates prompts that follow the same structural patterns used by the world's leading AI companies.

## How It Works

Describe what you want in plain language → Prompt Architect analyzes your requirements → selects the best structural template → generates a ready-to-use system prompt.

```
"我需要一个Python代码助手，坚持TDD，回答用中文"

  ↓  Prompt Architect

You are PyTDDBot, a Python coding assistant...
## Core Workflow
1. Write tests first...
2. ...
```

## Features

- **3 templates** based on real production patterns: chat assistant, coding agent, custom domain expert
- **Bilingual** — accepts requirements in Chinese or English, generates prompts in either
- **Platform-aware** — adapts output style for Claude, ChatGPT, Gemini, Grok, Cursor, or generic API use
- **Pattern-backed** — every structural choice is grounded in analysis of real leaked prompts
- **Extensible** — add vendor-specific templates to `references/templates/`

## Templates

| Template | Best for | Inspired By |
|----------|----------|-------------|
| `chat-assistant` | Conversational AI, customer support, general assistant | Claude Fable 5, Gemini 3.5 Flash, Grok |
| `coding-agent` | Code generation, CLI tools, IDE plugins | Claude Code, GPT-5.5 Codex, Cursor, OpenCode |
| `custom-agent` | Domain experts, design tools, data analysts | Claude Design, GPT-5.5 Personalities |

## Installation

### Prerequisites

- [OpenCode](https://opencode.ai) (or another skill-compatible agent CLI)

### Install the skill

```bash
# Clone the repo to your skills directory
git clone https://github.com/<your-username>/prompt-architect.git \
  ~/.config/opencode/skills/prompt-architect
```

Or copy the `prompt-architect/` folder into your skills directory:

```bash
cp -r prompt-architect ~/.config/opencode/skills/
```

### Verify installation

Ask your agent:

> "帮我写个 prompt"

If the skill is loaded, the agent should invoke Prompt Architect automatically.

## Usage

**Step 1:** Describe the AI assistant you want to build.

```
帮我设计一个客服助手的提示词。语气温暖，回答简洁，用中文。
需要处理商品查询、订单状态、退换货。无法回答的转人工。
```

**Step 2:** Prompt Architect analyzes your request and selects a template.

**Step 3:** You get a complete system prompt ready to copy-paste.

### Example outputs

See [examples/](./examples/) for full generated prompts including:
- Python TDD coding agent (Chinese)
- E-commerce customer support bot (Chinese)
- Financial data analyst with skeptical personality (English)

## How the Analysis Works

Prompt Architect extracts 8 dimensions from your requirements:

1. **Role** — What is this AI's job?
2. **Tone & Personality** — Warm? Formal? Concise? Skeptical?
3. **Core Capabilities** — What must it do? What tools?
4. **Constraints & Boundaries** — What should it refuse?
5. **Output Format** — Prose? Code? Structured data?
6. **Target User** — Expert? Beginner? Public?
7. **Context/Memory** — Should it remember past conversations?
8. **Environment** — Chat? CLI? IDE? API?

Each dimension maps to sections in the generated prompt, following the structural hierarchy observed in production prompts: identity → behavior → capabilities → constraints → tools → formatting → context → edge cases.

## Design Principles

The skill generates prompts that follow these principles, extracted from real production prompts:

- **Role first** — every production prompt starts with "You are X" within the first 3 lines
- **Separation of concerns** — group related instructions into labeled sections
- **Explain the why** — don't just dictate rules, explain the reasoning
- **Examples over declarations** — show before/after pairs for subtle rules
- **Progressive complexity** — core first, edge cases last
- **Self-correction hooks** — tell the AI what to do when things go wrong

## Credits

This skill is based on analysis of the [system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) repository by [asgeirtj](https://github.com/asgeirtj), which documents leaked system prompts from Anthropic, OpenAI, Google, xAI, Microsoft, Cursor, and others.

## License

MIT
