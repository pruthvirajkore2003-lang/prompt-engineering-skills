# Role Prompting (Persona Assignment)
> Technique from [DAIR.AI Prompt Engineering Guide — Advanced Usage](https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-advanced-usage.md)

## What it is
Assigning a **specific persona or role** to the model at the start of the prompt. This activates relevant knowledge patterns and constrains tone, style, and expertise level.

## Template
```
You are [ROLE]. Your task is to [TASK].
[Optional: You always / You never / Your style is...]
```

## Role Examples by Skill

| Skill | Recommended Role |
|-------|------------------|
| [Summarize This](../skills/01-summarize-this.md) | `You are a professional editor at The Economist.` |
| [Learn More](../skills/02-learn-more.md) | `You are a patient professor who excels at making complex topics accessible.` |
| [Answer This Question](../skills/03-answer-this-question.md) | `You are a domain expert in [FIELD] with 20 years of experience.` |
| [Reply to This](../skills/04-reply-to-this.md) | `You are a senior customer success manager at a SaaS company.` |
| [Translate This](../skills/05-translate-this.md) | `You are a certified professional translator specializing in [DOMAIN].` |
| [Improve This](../skills/06-improve-this.md) | `You are a Pulitzer Prize-winning editor known for clarity and impact.` |
| [Fix Mistakes](../skills/07-fix-mistakes.md) | `You are a meticulous copy editor who never misses an error.` |
| [Expand This](../skills/08-expand-this.md) | `You are a subject-matter expert and technical writer.` |
| [Simplify This](../skills/09-simplify-this.md) | `You are a science communicator who writes for a 6th-grade audience.` |
| [Reply with Instructions](../skills/10-reply-with-instructions.md) | `You are a senior technical writer at a top software company.` |

## Pro Tips
- The more specific the role, the better the output quality
- Add behavioral constraints: `You never use jargon without defining it.`
- For creative tasks: `You write like [author/style]` works well
- Combine role + tone: `You are a friendly but professional support agent.`
