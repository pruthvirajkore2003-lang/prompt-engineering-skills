# Prompt Chaining
> Technique from [DAIR.AI Prompt Engineering Guide — Advanced Usage](https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-advanced-usage.md)

## What it is
Prompt chaining breaks a complex task into **a sequence of smaller prompts**, where the output of one becomes the input of the next. This gives you more control and produces higher-quality results than single mega-prompts.

## Why it works
- Each step is focused — the model doesn't get confused
- You can validate/edit between steps
- Easier to debug where quality breaks down
- Mirrors how professionals actually work (draft → review → polish)

---

## Skill Chain Recipes

### 📝 Content Creation Pipeline
```
[Expand This] → [Improve This] → [Summarize This]
```
Use when: Starting from a rough idea and needing a polished final piece + executive summary.

### 🌍 Localization Pipeline
```
[Improve This] → [Translate This]
```
Use when: Always improve English quality before translating to preserve meaning accurately.

### 📚 Learning Pipeline
```
[Answer This Question] → [Learn More] → [Simplify This]
```
Use when: You got an answer but want deeper context explained in plain language.

### 🐛 Content Repair Pipeline
```
[Fix Mistakes] → [Improve This]
```
Use when: Working with raw/rough content that needs both correctness and polish.

### 📖 Documentation Pipeline
```
[Expand This] → [Reply with Instructions] → [Simplify This]
```
Use when: Turning a brief concept note into a full beginner-friendly how-to guide.

---

## How to Chain in Practice
1. Run Skill A on your content
2. Copy the output
3. Use it as the `[PASTE CONTENT HERE]` in Skill B's template
4. Repeat as needed

> 💡 In API workflows (LangChain, Claude SDK, etc.), chain these as sequential calls where `output_n` feeds into `input_n+1`.
