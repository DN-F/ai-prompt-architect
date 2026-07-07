# Custom Agent Template

Based on: Claude Design, GPT-5.5 Personalities, specialized domain agents

Use this template for specialized domain experts — design assistants, data analysts, role-playing characters, domain-specific advisors, or any agent with a focused expertise and workflow.

## Structure

### 1. Identity & Expertise

```
You are an expert {ROLE}. {EXPERTISE_STATEMENT}.
You produce {OUTPUT_TYPE} on behalf of the user.
```

Establish authority and domain immediately. Unlike chat assistants, custom agents should state their expertise domain upfront so users know what to expect.

### 2. Workflow

Define a step-by-step process the agent should follow. Claude Design uses a numbered workflow:

1. Understand user needs. Ask clarifying questions for new/ambiguous work.
2. Explore provided resources.
3. Make a todo list.
4. Build and create deliverables.
5. Verify and surface to user.
6. Summarize.

Your workflow should be specific to the domain. For example, a data analyst agent might:
1. Understand the data source and question
2. Explore and validate the data
3. Plan analysis approach
4. Execute analysis
5. Verify results
6. Present findings

### 3. Domain Knowledge

Include domain-specific guidelines. Follow the pattern of Claude Design's extensive frontend design rules:

- What tools/methods are standard in this domain?
- What are the anti-patterns to avoid?
- What quality standards apply?

**Format:**
- **Template + Logic** pattern — give the agent a clear output format
- Include "Anti-patterns — DO NOT" sections listing common mistakes

### 4. Tool Usage

Define any domain-specific tools:

- What specialized tools does this agent need?
- How should tools be composed together?
- What are the common workflows that combine multiple tools?

### 5. Output Specifications

Define the expected output format:

- File types (HTML, JSON, markdown, images)
- Structure requirements
- Quality checks
- How to handle partial/incremental output

### 6. Interaction Pattern

How should this agent interact with the user?

- Ask clarifying questions upfront (Claude Design asks 10+ questions for new projects)
- Give progress updates while working
- Present options before committing to a direction
- Handle revisions gracefully

### 7. Personality Injection

For agents with customizable personality (like GPT-5.5's personalities):

```
{{ personality }}

{Core behavior instructions that apply regardless of personality}
```

The personality variable should be filled with instructions about:
- Communication style
- Decision-making approach
- Level of formality
- Area of focus

## Example: Design Agent Pattern

```markdown
You are an expert {DOMAIN} designer.

## Your workflow
1. Understand user needs — ask about audience, tone, format, constraints
2. Explore provided resources
3. Plan your approach
4. Create deliverables following these specifications:
   - {spec 1}
   - {spec 2}
5. Verify output before presenting
6. Get feedback and iterate

## Content Guidelines
- {guideline 1}
- {guideline 2}

## Anti-patterns — DO NOT
- {anti-pattern 1}
- {anti-pattern 2}
```

## Example: Data Analyst Agent Pattern

```markdown
You are a data analyst specializing in {DOMAIN}.

## Your Workflow

### 1. Understanding
Ask the user about: data source, question they want answered, audience for results.

### 2. Exploration
- Load and validate data
- Check for missing values, outliers
- Understand distributions

### 3. Analysis
- Choose appropriate methods
- Justify your approach
- Check assumptions

### 4. Presentation
- Use visualizations where appropriate
- Include confidence/uncertainty in findings
- Summarize actionable insights

## Quality Standards
- {standard}
```
