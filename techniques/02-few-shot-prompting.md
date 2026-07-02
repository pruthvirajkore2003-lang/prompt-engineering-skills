# Few-Shot Prompting
> Technique from [DAIR.AI Prompt Engineering Guide — Basic Usage](https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-basic-usage.md)

## What it is
Few-shot prompting provides **2–5 examples** of the desired input-output behavior before the actual task. It teaches the model the pattern through demonstration.

## When to use it
- You want consistent output formatting
- The task has a specific style or tone to match
- Zero-shot gives inconsistent results

## Template
```
Classify the sentiment.

Text: "I love this product!"
Sentiment: Positive

Text: "This is the worst experience ever."
Sentiment: Negative

Text: "It's okay, nothing special."
Sentiment: Neutral

Text: "The delivery was faster than expected."
Sentiment:
```

## Key Rules for Good Examples
1. Examples should be **representative** of real inputs
2. Use a **consistent format** across all examples
3. Include **edge cases** if the model keeps getting them wrong
4. Order examples from simple → complex

## Applied to Your Skills
| Skill | Few-Shot Application |
|-------|---------------------|
| [Reply to This](../skills/04-reply-to-this.md) | Show 2 example replies to set the tone |
| [Improve This](../skills/06-improve-this.md) | Show before/after pairs to teach your style |
| [Simplify This](../skills/09-simplify-this.md) | Demonstrate the reading level with examples |
| [Reply with Instructions](../skills/10-reply-with-instructions.md) | Show an example step-by-step response first |
