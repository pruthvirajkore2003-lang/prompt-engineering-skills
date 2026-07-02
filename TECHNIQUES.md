# 🧠 Prompt Engineering Techniques
> Integrated from [DAIR.AI Prompt Engineering Guide](https://github.com/dair-ai/prompt-engineering-guide) into this skill library.

This folder extends the 10 core skills with **research-backed prompting techniques** that make each skill more powerful, reliable, and production-ready.

---

## 📚 Techniques Index

| # | Technique | Best Used With |
|---|-----------|----------------|
| [00](techniques/00-foundations.md) | **Foundations** — settings, golden rules | All skills |
| [01](techniques/01-zero-shot-prompting.md) | **Zero-Shot Prompting** — no examples needed | Summarize, Answer, Fix, Translate |
| [02](techniques/02-few-shot-prompting.md) | **Few-Shot Prompting** — teach by example | Reply, Improve, Simplify, Instructions |
| [03](techniques/03-chain-of-thought.md) | **Chain-of-Thought (CoT)** — step-by-step reasoning | Answer, Learn More, Fix, Instructions |
| [04](techniques/04-role-prompting.md) | **Role Prompting** — persona assignment | All skills |
| [05](techniques/05-prompt-chaining.md) | **Prompt Chaining** — multi-skill pipelines | All skills (sequential workflows) |
| [06](techniques/06-adversarial-defense.md) | **Adversarial Defense & Reliability** | Production/user-facing use cases |
| [07](techniques/07-output-formatting.md) | **Output Formatting** — JSON, tables, lists | All skills + API integration |
| [08](techniques/08-react-prompting.md) | **ReAct Prompting** — agent reasoning loops | Answer, Learn More, Fix (agent mode) |
| [09](techniques/09-context-window-management.md) | **Context Window Management** — chunking, ordering | All skills with long inputs |

---

## 🔗 How Techniques + Skills Work Together

```
Foundations (T00)
    │
    ├── Pick a Skill (S01–S10)
    │       │
    │       ├── Apply Role Prompting (T04)     ← always helps
    │       ├── Choose Shot strategy (T01/T02) ← based on task complexity
    │       ├── Add CoT if reasoning needed (T03)
    │       ├── Specify Output Format (T07)    ← critical for APIs
    │       └── Add Safety constraints (T06)  ← for production
    │
    └── Chain Skills for complex tasks (T05)
            └── Manage context for long inputs (T09)
```

---

## ⚡ Quick Power-Up Combos

### Most Powerful General Prompt Pattern
```
[Role] + [Skill Template] + [CoT instruction] + [Output Format] + [Content]
```

### Example: Power-Up for "Answer This Question"
```
You are a senior AI researcher. [Skill 03 instructions]
Before answering, think step by step through the reasoning.
Respond in JSON: {"answer": "...", "reasoning": "...", "confidence": "high|medium|low"}

Question: [PASTE QUESTION HERE]
```

### Minimal Daily-Use Pattern
```
[Role] + [Skill Template] + [Content]
```
This alone puts you in the top 10% of prompt engineers.
