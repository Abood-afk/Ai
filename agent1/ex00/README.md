# Exercise 00 — Two Layers, One AI

## System Prompt Observations

The following are example outputs generated for the two prompts in this chat. They are not recorded results from separate browser test sessions; replace them with your actual results after running the subject's tests.

### Test A — Everything in one message

**User prompt:**

```text
You are an HR recruiter. Summarize this candidate:
Name: Alice Martin. 5 years in marketing.
Skills: SEO, copywriting, project management.
```

**Example result:**

Alice Martin is a marketing professional with five years of experience. Her key skills include SEO, copywriting, and project management. She brings experience across marketing activities and project coordination.

### Test B — Separate system and user prompts

**System prompt:**

```text
You are an HR recruiter at a tech company that uses ATS software.
You write concise, structured candidate summaries.
Respond in plain text, 3 sentences maximum.
Never add greetings, opinions, or extra commentary.
```

**User prompt:**

```text
Name: Alice Martin. 5 years in marketing.
Skills: SEO, copywriting, project management.
Write a summary.
```

**Example result:**

Alice Martin has five years of marketing experience. Her skills include SEO, copywriting, and project management.

The separate system prompt establishes reusable constraints rather than leaving the style and length to the model for every request. It improves consistency but does not guarantee identical wording.
