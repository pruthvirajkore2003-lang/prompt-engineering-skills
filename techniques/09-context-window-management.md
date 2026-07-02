# Context Window Management
> Best practices adapted from [DAIR.AI Prompt Engineering Guide](https://github.com/dair-ai/prompt-engineering-guide)

## Why it Matters
All LLMs have a finite context window (e.g., 200K tokens for Claude, 128K for GPT-4o). How you use that space directly impacts output quality.

---

## Key Strategies

### 1. Put Instructions First, Content Last
```
# ✅ Good order:
[Role + Instructions]
[Output format spec]
[Examples (if few-shot)]
[Content to process]  ← LAST

# ❌ Bad order:
[Content] ← at the top, model may forget instructions by the time it processes it
[Instructions] ← buried at the end
```

### 2. Use Delimiters to Separate Sections
```
### INSTRUCTIONS ###
[your instructions]

### CONTENT ###
[user content]

### OUTPUT ###
```
Or XML-style (works very well with Claude):
```xml
<instructions>[your instructions]</instructions>
<content>[user content]</content>
```

### 3. Chunking for Long Documents
For documents > 2000 words, don't pass everything at once.
```
Process this document in sections. I will provide one section at a time.
After each section, output only: "Ready for next section" until I send [DONE],
at which point provide your final [TASK OUTPUT].
```

### 4. Compression Before Processing
Run [Summarize This](../skills/01-summarize-this.md) first to compress long inputs before feeding into other skills.

---

## Token Budget Guide

| Content Type | Approx. Tokens |
|-------------|----------------|
| 1 page of text | ~500 tokens |
| Short email | ~100–200 tokens |
| Code file (100 lines) | ~300–500 tokens |
| Your 10 skill templates (all) | ~3,000–4,000 tokens |
| Full context (Claude) | 200,000 tokens |

> 💡 Reserve 20% of your context for the model's output. Never fill 100% with input.
