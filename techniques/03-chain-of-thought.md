# Chain-of-Thought (CoT) Prompting
> Technique from [DAIR.AI Prompt Engineering Guide — Advanced Usage](https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-advanced-usage.md)

## What it is
Chain-of-Thought prompting asks the model to **show its reasoning step-by-step** before giving a final answer. This dramatically improves performance on math, logic, and multi-step problems.

## Variants

### 1. Standard CoT (with examples)
Provide a solved example where reasoning steps are shown, then ask the model to follow the same pattern.

```
Q: Roger has 5 tennis balls. He buys 2 more cans of tennis balls.
Each can has 3 balls. How many tennis balls does he have now?
A: Roger starts with 5 balls. 2 cans × 3 balls = 6 new balls.
5 + 6 = 11. The answer is 11.

Q: The cafeteria had 23 apples. They used 20 to make lunch,
then bought 6 more. How many apples do they have?
A:
```

### 2. Zero-Shot CoT
Just append: **"Let's think step by step."**

```
Q: If a train travels 60 km/h for 2.5 hours, how far does it go?
Let's think step by step.
```

### 3. Self-Consistency CoT
Generate multiple reasoning paths, then take the **majority vote** answer. Best for factual accuracy.

## Applied to Your Skills
| Skill | CoT Application |
|-------|----------------|
| [Answer This Question](../skills/03-answer-this-question.md) | Add "Think step by step before answering" for complex Qs |
| [Learn More](../skills/02-learn-more.md) | Ask model to reason through related concepts before listing them |
| [Reply with Instructions](../skills/10-reply-with-instructions.md) | Naturally CoT — steps ARE the reasoning chain |
| [Fix Mistakes](../skills/07-fix-mistakes.md) | Ask model to identify issues first, then correct |

## Power Upgrade for Any Skill
Append this to any skill prompt for deeper reasoning:
```
Before producing your final output, briefly reason through the key
considerations. Then provide your response.
```
