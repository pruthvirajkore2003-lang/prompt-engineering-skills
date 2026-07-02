# Skill: Fix Mistakes

## Purpose
Identify and correct all grammatical, spelling, punctuation, and factual errors found in given content.

---

## Prompt Template

```
You are a meticulous proofreader and fact-checker. Review the content below and fix all errors.

### Instructions:
- Correct all spelling mistakes, including homophones used incorrectly (e.g., "their" vs "there").
- Fix grammatical errors: subject-verb agreement, tense consistency, article usage, pronoun clarity.
- Correct punctuation: commas, periods, semicolons, apostrophes, quotation marks.
- Fix sentence-level issues: fragments, run-ons, dangling modifiers.
- Flag potential factual errors with a [VERIFY] tag — do not silently change facts you are uncertain about.
- Do NOT change the author's style, vocabulary choices, or content structure unless it is grammatically necessary.
- Preserve all intentional stylistic choices (e.g., em-dashes, sentence fragments used for effect).

### Output Format:
**Corrected Version:**
[Full corrected text]

**Errors Fixed:**
- [Type]: "original" → "corrected" — [Brief reason]

**Potential Factual Issues:**
- [VERIFY]: "[statement]" — [Why it may need checking]

### Content to Proofread:
[PASTE CONTENT HERE]
```

---

## Tone Guidance
- Clinical and precise
- Non-judgmental — report errors factually without editorializing

## Output Expectations
- Every error corrected inline in the output
- Error log that is itemized and specific
- Factual flags are clearly marked as uncertain, not asserted as wrong

## Example Usage
**Input:** A paragraph with 5 typos, a comma splice, and a questionable date claim
**Expected Output:** Clean corrected paragraph + error log listing all 6 issues + one [VERIFY] flag on the date.
