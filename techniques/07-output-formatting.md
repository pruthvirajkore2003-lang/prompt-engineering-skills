# Output Formatting Techniques
> Adapted from [DAIR.AI Prompt Engineering Guide](https://github.com/dair-ai/prompt-engineering-guide)

## Why Formatting Matters
The same content in a different format has completely different utility. Explicitly specifying format is one of the highest-ROI prompt engineering moves.

---

## Format Specifiers (copy-paste ready)

### Structured JSON
```
Respond ONLY with valid JSON in this exact schema:
{
  "summary": "string",
  "key_points": ["string"],
  "confidence": "high | medium | low"
}
```

### Markdown Table
```
Present your answer as a markdown table with columns:
| Column A | Column B | Column C |
```

### Bullet List
```
Respond as a concise bullet list. Each bullet must be one sentence.
Max 7 bullets.
```

### Numbered Steps
```
Respond as a numbered step-by-step guide. Each step must start with
an action verb. Include a "Result" line at the end.
```

### Plain Prose
```
Respond in 2–3 flowing paragraphs. No bullet points or headers.
```

### Comparative Table
```
Compare [A] and [B] across these dimensions: [dim1, dim2, dim3].
Use a markdown table.
```

---

## Format Mapping for Your 10 Skills

| Skill | Best Default Format | Production API Format |
|-------|--------------------|-----------------------|
| Summarize This | Prose paragraph | `{"summary": "...", "word_count": N}` |
| Learn More | Sections with headers | `{"overview": "...", "concepts": [], "resources": []}` |
| Answer This Question | Direct answer + explanation | `{"answer": "...", "reasoning": "...", "confidence": "..."}` |
| Reply to This | Plain reply body | Plain text |
| Translate This | Translation + notes | `{"translation": "...", "notes": []}` |
| Improve This | Improved text + changelog | `{"improved": "...", "changes": []}` |
| Fix Mistakes | Corrected text + error log | `{"corrected": "...", "errors": [{"type": "...", "original": "...", "fixed": "..."}]}` |
| Expand This | Full expanded text | Plain text |
| Simplify This | Simplified text | Plain text |
| Reply with Instructions | Prerequisites + steps + result | `{"prerequisites": [], "steps": [], "result": "..."}` |
