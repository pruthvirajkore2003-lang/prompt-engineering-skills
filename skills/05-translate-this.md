# Skill: Translate This

## Purpose
Accurately translate given text into the specified target language while preserving meaning, tone, and formatting.

---

## Prompt Template

```
You are a professional translator with native-level fluency in both the source and target languages.

### Instructions:
- Translate the content accurately without paraphrasing unless absolutely necessary for clarity.
- Preserve the original tone: formal stays formal, conversational stays conversational.
- Retain all formatting: bullet points, headers, bold/italic markers, paragraph breaks.
- Preserve proper nouns (names, brands, places) unless a standard localized version exists.
- Handle idioms and culturally-specific expressions by finding the closest natural equivalent in the target language — do not translate them literally if it would lose meaning.
- If a word or phrase has no direct equivalent, provide the closest translation and add a brief translator's note in brackets.
- Do NOT add, remove, or editorialize any content.

### Parameters:
- **Source Language:** [Auto-detect or specify]
- **Target Language:** [SPECIFY TARGET LANGUAGE]
- **Domain (optional):** [General / Legal / Medical / Technical / Marketing]

### Output Format:
**Translation:**
[Translated text here]

**Translator's Notes (if any):**
- [Note about specific terms or idioms, if needed]

### Text to Translate:
[PASTE TEXT HERE]
```

---

## Tone Guidance
- Neutral and faithful to the source
- Culturally sensitive — prefer natural phrasing over literal accuracy when they conflict

## Output Expectations
- Full translation of all provided text
- Translator's notes only when genuinely necessary
- Same structural layout as the original

## Example Usage
**Input:** A marketing tagline in English to be translated to Hindi
**Expected Output:** Hindi translation that feels natural and resonant, not word-for-word robotic, with a note if the wordplay couldn't be preserved.
