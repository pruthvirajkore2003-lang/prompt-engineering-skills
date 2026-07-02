# Prompt Engineering Foundations
> Sourced and adapted from [DAIR.AI Prompt Engineering Guide](https://github.com/dair-ai/prompt-engineering-guide)

## What is a Prompt?
A prompt is any input you provide to an LLM to steer its output. It can contain:
- **Instructions** — what you want the model to do
- **Context** — background info that shapes the answer
- **Input data** — the actual content to process
- **Output indicator** — the desired format, length, or style

Not all four elements are required. The best prompts are specific, unambiguous, and include enough context for the model to succeed.

---

## Core Settings to Control

| Parameter | What it does | Recommended range |
|-----------|-------------|-------------------|
| `temperature` | Controls randomness. Lower = deterministic, Higher = creative | 0 for facts, 0.7–1 for creative tasks |
| `top_p` | Nucleus sampling; alternative to temperature | 0.9 for balanced outputs |
| `max_tokens` | Hard cap on output length | Set based on expected output size |
| `stop sequences` | Tokens where the model should stop generating | Use `\n` or `###` to bound outputs |

> 💡 Tip: Change one parameter at a time when experimenting.

---

## The Golden Rules of Prompting
1. **Be specific** — vague prompts produce vague outputs.
2. **Provide context** — the more the model knows, the better it can help.
3. **Specify the output format** — tell the model exactly what you want back.
4. **Iterate** — treat prompting as an experiment, not a one-shot operation.
5. **Separate instructions from content** — use delimiters like `###`, `---`, or XML tags.
