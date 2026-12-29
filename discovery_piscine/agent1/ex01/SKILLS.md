# SKILLS.md — HR Recruiter

## System Prompt Observations

The following are example responses generated in this chat, not results from isolated browser sessions.

**Test A result (everything in one message):**

Alice Martin is a marketing professional with five years of experience. Her key skills include SEO, copywriting, and project management. She brings experience across marketing activities and project coordination.

**Test B result (with system prompt):**

Alice Martin has five years of marketing experience. Her skills include SEO, copywriting, and project management.

## Chosen Approach

A system prompt separates the recruiter’s permanent role, rules, and output constraints from the candidate information supplied in the user prompt. It reduces variation in tone, length, and structure, making summaries easier to compare and process consistently across many profiles.


## Format Tests

The following are example outputs generated in this chat, not recorded results from separate browser test sessions. Replace them with the actual outputs when you run the tests.

**Same user message for all three tests:**

```text
Name: Sophie Bernard
Experience: 3 years as customer support manager
Skills: conflict resolution, CRM tools, English (fluent)
Education: Bachelor in Business Administration
```

### Format A — Labeled fields

**System prompt:**

```text
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
```

**Example result:**

```text
PROFILE: Sophie Bernard has three years of experience as a customer support manager and a bachelor's degree in Business Administration.
STRENGTHS: Her skills include conflict resolution, CRM tools, and fluent English.
WATCH OUT: The profile does not specify her experience managing team size or performance.
```

### Format B — Bullet list

**System prompt:**

```text
You are an HR recruiter. Always respond with a bullet list only.
No introduction, no conclusion.
Each bullet is one sentence maximum.
```

**Example result:**

- Sophie Bernard has three years of experience as a customer support manager.
- She is skilled in conflict resolution, CRM tools, and fluent English.
- She holds a bachelor's degree in Business Administration.

### Format C — One-line verdict

**System prompt:**

```text
You are an HR recruiter. Respond with exactly one sentence.
Start with SHORTLIST or PASS followed by a colon and your reason.
```

**Example result:**

SHORTLIST: Sophie Bernard's customer support management experience, CRM skills, and relevant education warrant further review.

### Recommendation

I recommend Format A because its fixed labels create a predictable structure that can be parsed automatically by ATS software. Unlike a bullet list or one-line verdict, it separates the candidate's profile, strengths, and missing information consistently.

## Chosen Format

```text
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
```

I chose labeled fields because their predictable names and order make the result easier for an ATS to parse and compare.
