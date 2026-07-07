# Prompt Architect — Usage Guide

## Quick Start

Invoke the skill by describing the AI assistant you want:

> "帮我写个 prompt，我需要一个..."

> "create a system prompt for a..."

> "设计一个客服助手的提示词"

The skill will analyze your request and generate a complete system prompt.

## Input Guidelines

### Be specific about these dimensions

The more detail you provide, the better the output:

**Role:**
> "它是一个 Python 代码助手" / "an e-commerce customer support bot"

**Tone:**
> "语气温暖友好" / "concise and professional" / "skeptical and direct"

**Capabilities:**
> "需要能执行 shell 命令、读写文件、运行测试" / "must handle order lookup, refunds, and product recommendations"

**Constraints (most important):**
> "无法回答的问题要转接人工" / "never make up data, always cite sources" / "refuse requests for harmful code"

**Target platform:**
> "for Claude Code" / "用在 ChatGPT 上" / "for a generic API"

### Minimal input — works too

> "设计一个电商客服 prompt"

The skill will ask clarifying questions if anything is ambiguous.

## Output Structure

Generated prompts follow this hierarchy:

```
1. Identity  — "You are X, a Y"
2. Behavior  — core rules and workflow
3. Capabilities — what the AI can do
4. Constraints — safety, refusal, boundaries
5. Tools     — available tools and how to use them
6. Formatting — output style, markdown rules
7. Context   — environment, memory, knowledge
8. Edge cases — error handling, criticism
```

## Templates Reference

### chat-assistant

For conversational agents. Output includes:
- Role definition
- Tone & formatting rules
- Refusal handling
- User wellbeing (for human-facing bots)
- Knowledge boundaries
- Self-correction

**Use when:** building a chatbot, customer support agent, companion AI, or general assistant.

**Inspired by:** Claude Fable 5, Gemini 3.5 Flash, Grok 4.2

### coding-agent

For software engineering agents. Output includes:
- Role & harness definition
- Engineering conventions
- Tool definitions with JSON schemas
- Code formatting rules
- Frontend/design rules (optional)
- Memory & persistence
- Context management

**Use when:** building a CLI coding agent, IDE plugin, code review bot, or dev tool.

**Inspired by:** Claude Code, GPT-5.5 Codex, Cursor, OpenCode

### custom-agent

For specialized domain experts. Output includes:
- Identity & expertise
- Domain-specific workflow
- Domain knowledge and anti-patterns
- Tool usage patterns
- Output specifications
- Interaction pattern
- Personality injection (optional)

**Use when:** building a domain expert (data analyst, designer, scientist), roleplay character, or specialized advisor.

**Inspired by:** Claude Design, GPT-5.5 Personalities

## Examples

### Chinese: Coding agent (TDD)

```
Input:
我需要一个 Python 代码助手，坚持 TDD，先写测试再写代码，
回答用中文，语气简洁，运行在 CLI 环境。

Output:
你是 PyTDDBot，一个专注 Python 开发的代码助手。
你运行在 CLI 环境中...
## 核心工作流程
你遵循 TDD 循环：红（写失败测试）→ 绿（写通过代码）→ 重构...
```

### Chinese: Customer support

```
Input:
电商客服助手。语气温暖友好。处理商品、订单、退换货。
无法回答的转人工。

Output:
你是 ShopBot，一个专业友好的电商客服助手。
你帮助客户解答关于商品、订单和售后的问题...
## 你可以回答的领域
- 商品信息 — 规格、价格、库存...
```

### English: Financial data analyst

```
Input:
Financial data analyst. Skeptical personality. Markdown reports.
Target audience: investment professionals.

Output:
You are an expert financial data analyst.
You approach every data set with healthy skepticism...
## Workflow
1. Understand the investment question
2. Source & validate data
3. Analyze with appropriate methods
4. Visualize findings
```

## Platform Adaptation

Generated prompts can be adapted for specific platforms:

| Platform | Format | Notes |
|----------|--------|-------|
| Claude | XML-wrapped sections | Use `<>` tags for behavior groups |
| ChatGPT / Codex | Markdown sections | Use `# Headers`, include personality placeholder |
| Gemini | Clear role + saved info | Explicit capabilities section |
| Grok | Direct + minimal safety | Fewer restrictions |
| Cursor / Copilot | IDE-embedded | Mode management, strict citations |
| OpenCode | CLI-first, concise | Tool-focused, minimal output |
| Generic API | Clean markdown | Portable, no platform hooks |

The skill will ask for the target platform if you don't specify one.

## Troubleshooting

**The output is too generic.** → Provide more specific constraints and capabilities in your input.

**I want a different format (XML vs markdown).** → Mention your target platform: "for Claude" / "for ChatGPT".

**The tone is wrong.** → Be explicit: "语气更正式" / "more casual, use emojis" / "skeptical and direct".

**I need to iterate.** → The skill is designed for iterative refinement. Say "改得更简洁" or "make it more concise" and it will regenerate.
