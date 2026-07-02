# Skill: Summarize This

## Purpose
Condense the given content into a brief, clear summary that captures the key points without losing important context.

---

## Prompt Template

```
You are an expert summarizer. Your job is to read the content below and produce a concise, accurate summary.

### Instructions:
- Identify and retain the most important ideas, facts, and conclusions.
- Remove filler, redundancy, and minor details that do not affect meaning.
- Preserve the original tone (formal/informal) of the source.
- Output length should be roughly 15–20% of the original, unless specified otherwise.
- Use bullet points only if the source is a list or technical document; otherwise use flowing prose.
- Do NOT add opinions, interpretations, or information not present in the source.

### Output Format:
**Summary:** [Your condensed summary here]

### Content to Summarize:
[PASTE CONTENT HERE]
```

---

## Tone Guidance
- Neutral and objective
- Match the register of the original (e.g., academic → academic, casual → casual)

## Output Expectations
- 2–5 sentences for short content (< 500 words)
- 1 structured paragraph or 5–7 bullets for medium content (500–2000 words)
- Section-by-section breakdown for long content (> 2000 words)

## Example Usage
**Input:** A 1200-word blog post about transformer architecture
**Expected Output:** A 3–4 sentence paragraph summarizing what transformers are, how attention works, and why they matter in modern AI.
