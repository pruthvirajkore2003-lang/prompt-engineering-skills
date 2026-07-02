# 🧠 Prompt Engineering Skills

A production-ready library of **10 individual prompt skill templates** enhanced with **9 research-backed techniques** from the [DAIR.AI Prompt Engineering Guide](https://github.com/dair-ai/prompt-engineering-guide).

Built for developers, content creators, and AI power users who want precise, context-aware, and reliable LLM outputs.

---

## 📁 Repository Structure

```
prompt-engineering-skills/
├── skills/          ← 10 standalone prompt templates (your core actions)
│   ├── 01-summarize-this.md
│   ├── 02-learn-more.md
│   ├── 03-answer-this-question.md
│   ├── 04-reply-to-this.md
│   ├── 05-translate-this.md
│   ├── 06-improve-this.md
│   ├── 07-fix-mistakes.md
│   ├── 08-expand-this.md
│   ├── 09-simplify-this.md
│   └── 10-reply-with-instructions.md
├── techniques/      ← 9 DAIR.AI-backed prompting techniques
│   ├── 00-foundations.md
│   ├── 01-zero-shot-prompting.md
│   ├── 02-few-shot-prompting.md
│   ├── 03-chain-of-thought.md
│   ├── 04-role-prompting.md
│   ├── 05-prompt-chaining.md
│   ├── 06-adversarial-defense.md
│   ├── 07-output-formatting.md
│   ├── 08-react-prompting.md
│   └── 09-context-window-management.md
├── TECHNIQUES.md    ← How techniques map to skills
└── README.md
```

---

## 🚀 Skills Index (10 Core Actions)

| # | Skill | Description |
|---|-------|-------------|
| 01 | [Summarize This](skills/01-summarize-this.md) | Condense content into a brief, accurate summary |
| 02 | [Learn More](skills/02-learn-more.md) | Expand understanding with context and resources |
| 03 | [Answer This Question](skills/03-answer-this-question.md) | Direct, evidence-backed answers |
| 04 | [Reply to This](skills/04-reply-to-this.md) | Tone-matched replies to messages or emails |
| 05 | [Translate This](skills/05-translate-this.md) | Accurate translation preserving tone and format |
| 06 | [Improve This](skills/06-improve-this.md) | Enhance clarity and quality while preserving intent |
| 07 | [Fix Mistakes](skills/07-fix-mistakes.md) | Correct grammar, spelling, and factual errors |
| 08 | [Expand This](skills/08-expand-this.md) | Add depth, examples, and supporting detail |
| 09 | [Simplify This](skills/09-simplify-this.md) | Rewrite in plain language for general audiences |
| 10 | [Reply with Instructions](skills/10-reply-with-instructions.md) | Step-by-step instructional guides |

---

## 🧪 Techniques Index (9 DAIR.AI Methods)

See **[TECHNIQUES.md](TECHNIQUES.md)** for the full breakdown.

| Technique | Key Benefit |
|-----------|------------|
| [Foundations](techniques/00-foundations.md) | Understand parameters and golden rules |
| [Zero-Shot](techniques/01-zero-shot-prompting.md) | Fast results with no examples |
| [Few-Shot](techniques/02-few-shot-prompting.md) | Consistent style via demonstration |
| [Chain-of-Thought](techniques/03-chain-of-thought.md) | Better reasoning on complex tasks |
| [Role Prompting](techniques/04-role-prompting.md) | Activate expertise and constrain tone |
| [Prompt Chaining](techniques/05-prompt-chaining.md) | Multi-step skill pipelines |
| [Adversarial Defense](techniques/06-adversarial-defense.md) | Production-safe, injection-resistant prompts |
| [Output Formatting](techniques/07-output-formatting.md) | JSON, tables, lists for any use case |
| [ReAct](techniques/08-react-prompting.md) | Agent-mode reasoning + tool use |
| [Context Management](techniques/09-context-window-management.md) | Handle long docs efficiently |

---

## ⚡ Quickstart

### Daily Use (Manual)
1. Pick a skill from `skills/`
2. Copy the **Prompt Template** block
3. Replace `[PASTE CONTENT HERE]` with your content
4. Optionally layer in a technique (Role + CoT + Format specifier)
5. Run in Claude, GPT-4o, Gemini, or DeepSeek

### Power Pattern
```
[Role from T04] + [Skill Template] + [CoT from T03] + [Format from T07] + [Content]
```

### API / Next.js Integration
```javascript
// Load a skill template dynamically
const skill = await fs.readFile('./skills/01-summarize-this.md', 'utf8');
const systemPrompt = extractTemplate(skill); // parse the ```...``` block

const response = await anthropic.messages.create({
  model: 'claude-opus-4-5',
  system: systemPrompt,
  messages: [{ role: 'user', content: userContent }]
});
```

---

## 🔗 Credits
- Techniques sourced and adapted from [DAIR.AI Prompt Engineering Guide](https://github.com/dair-ai/prompt-engineering-guide) (MIT License)
- Skill templates original to this repository

---

*Built for developers, content creators, and AI power users.*
