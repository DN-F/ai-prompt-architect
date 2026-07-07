# Prompt Architect

**一个 OpenCode skill，从自然语言需求自动生成生产级 system prompt。**

基于对 50+ 份来自 Anthropic、OpenAI、Google、xAI、Microsoft、Cursor 等厂商的真实泄露 system prompt 的分析。不是泛泛的"提示词技巧"，而是直接复用业界顶尖 AI 公司的 prompt 结构模式。

## 它是怎么工作的

你说需求 → Prompt Architect 分析 → 选择最优模板 → 生成可直接使用的 system prompt。

```
"我需要一个 Python 代码助手，坚持 TDD，回答用中文"

  ↓  Prompt Architect

你是 PyTDDBot，一个专注 Python 开发的代码助手。
## 核心工作流程
1. 先写测试...
2. ...
```

## 特性

- **3 套模板** — 对话助手、编程助手、自定义专家，全部来自真实生产 prompt
- **中英双语** — 中英文需求都支持，输出语言自动适配
- **平台感知** — 自动适配 Claude、ChatGPT、Gemini、Grok、Cursor 等不同平台的格式风格
- **模式驱动** — 每个结构选择都有真实泄露 prompt 的依据

## 模板

| 模板 | 适用场景 | 灵感来源 |
|------|----------|----------|
| `chat-assistant` | 对话式 AI、客服、通用助手 | Claude Fable 5、Gemini 3.5 Flash、Grok |
| `coding-agent` | 代码生成、CLI 工具、IDE 插件 | Claude Code、GPT-5.5 Codex、Cursor、OpenCode |
| `custom-agent` | 领域专家、设计工具、数据分析师 | Claude Design、GPT-5.5 Personalities |

## 安装

### 前提

- [OpenCode](https://opencode.ai) 或其他兼容 skill 的智能体 CLI

### 安装方法

```bash
# 克隆到 skills 目录
git clone https://github.com/DN-F/ai-prompt-architect.git \
  ~/.config/opencode/skills/prompt-architect
```

或者直接把 `prompt-architect` 文件夹复制到你的 skills 目录：

```bash
cp -r prompt-architect ~/.config/opencode/skills/
```

### 验证安装

对你的智能体说：

> "帮我写个 prompt"

如果 skill 加载成功，智能体会自动调用 Prompt Architect。

## 使用方法

**第一步：** 用自然语言描述你想要什么样的 AI 助手。

```
帮我设计一个客服助手的提示词。语气温暖，回答简洁，用中文。
需要处理商品查询、订单状态、退换货。无法回答的转人工。
```

**第二步：** Prompt Architect 分析你的需求并选择模板。

**第三步：** 拿到可直接用的 system prompt。

### 示例输出

见 [examples/](./examples/) 目录：

- [Python TDD 编程助手](./examples/python-tdd-agent.md)（中文）
- [电商客服机器人](./examples/ecommerce-support.md)（中文）
- [金融数据分析师](./examples/financial-analyst.md)（英文）

### 输入技巧

提供这 8 个维度的信息越详细，输出质量越高：

1. **角色** — 这个 AI 是干什么的？
2. **语气与个性** — 温暖？正式？简洁？怀疑论者？
3. **核心能力** — 必须能做什么？需要什么工具？
4. **约束与边界** — 应该拒绝什么？
5. **输出格式** — 散文？代码？结构化数据？
6. **目标用户** — 专家？新手？公众？
7. **记忆与上下文** — 需要记住历史吗？
8. **运行环境** — 聊天界面？CLI？IDE？API？

## 设计原理

所有生成的 prompt 遵循以下从真实生产 prompt 中提取的原则：

- **角色先行** — 每份生产 prompt 都在前 3 行内声明"你是 X"
- **关注分离** — 将相关指令分组到有标签的段落中
- **解释原因** — 不只是规定规则，而是说明为什么
- **举例胜过声明** — 对于微妙的规则，展示正反例子
- **渐进复杂度** — 核心优先，边界情况在后
- **自我纠错** — 告诉 AI 出问题时该怎么做

## 致谢

本技能基于 [system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) 仓库（by [asgeirtj](https://github.com/asgeirtj)）中的泄露 prompt 分析结果。该仓库汇集了来自 Anthropic、OpenAI、Google、xAI、Microsoft、Cursor 等厂商的 50+ 份真实 system prompt。

## 许可

MIT
