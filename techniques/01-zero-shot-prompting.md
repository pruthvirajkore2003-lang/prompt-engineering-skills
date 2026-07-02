# Zero-Shot Prompting
> Technique from [DAIR.AI Prompt Engineering Guide — Basic Usage](https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-basic-usage.md)

## What it is
Zero-shot prompting means asking the model to perform a task **without any examples**. You rely entirely on the model's pre-trained knowledge.

## When to use it
- The task is common and well-understood (classification, summarization, translation)
- You want a quick, low-friction result
- You don't have good examples handy

## Template
```
Classify the sentiment of the following text as Positive, Negative, or Neutral.

Text: "The new interface is confusing and slow."
Sentiment:
```

## Applied to Your Skills
| Skill | Zero-Shot Application |
|-------|----------------------|
| [Summarize This](../skills/01-summarize-this.md) | Works well zero-shot for short texts |
| [Answer This Question](../skills/03-answer-this-question.md) | Most factual Q&A is zero-shot |
| [Fix Mistakes](../skills/07-fix-mistakes.md) | Grammar correction is reliable zero-shot |
| [Translate This](../skills/05-translate-this.md) | Translation works zero-shot for common languages |

## Limitations
- Fails on complex reasoning tasks
- Less reliable for niche domains
- Use few-shot (see next) when accuracy matters
