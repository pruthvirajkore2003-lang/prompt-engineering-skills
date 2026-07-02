# ReAct Prompting (Reasoning + Acting)
> Technique from [DAIR.AI Prompt Engineering Guide — Advanced Usage](https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-advanced-usage.md)

## What it is
ReAct is a prompting framework that interleaves **Reasoning** (thinking) with **Actions** (tool calls, searches, lookups). It's the backbone of modern AI agents.

**Pattern:** `Thought → Action → Observation → Thought → Action → ... → Final Answer`

---

## ReAct Template
```
You have access to the following tools:
- Search[query]: Search the web for current information
- Lookup[term]: Look up a specific term or concept
- Calculate[expression]: Evaluate a math expression

Use this format:
Thought: [your reasoning about what to do next]
Action: [ToolName][input]
Observation: [result of the action]
... (repeat as needed)
Final Answer: [your complete answer]

Question: [USER QUESTION HERE]
```

---

## When to Use ReAct
- Multi-step research tasks
- Questions requiring real-time or external data
- Complex problem-solving where the answer isn't directly known
- AI agent workflows (LangChain, CrewAI, Claude tool use)

## Applied to Your Skills (Agent Mode)

| Skill | ReAct Enhancement |
|-------|------------------|
| [Learn More](../skills/02-learn-more.md) | Agent searches for current resources before responding |
| [Answer This Question](../skills/03-answer-this-question.md) | Agent looks up facts before answering |
| [Fix Mistakes](../skills/07-fix-mistakes.md) | Agent verifies facts before flagging [VERIFY] |

## Integration with Next.js / Claude API
```javascript
// Example: ReAct-style tool use with Claude
const response = await anthropic.messages.create({
  model: "claude-opus-4-5",
  tools: [searchTool, lookupTool],
  messages: [{ role: "user", content: reactPrompt }]
});
```
