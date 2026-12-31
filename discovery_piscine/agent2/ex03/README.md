# Same Job, Different Voices

## Persona Combination Tests

These are ChatGPT examples generated in this conversation. For the separate browser tests, start a fresh chat for each system prompt and replace each example with the response you receive.

### Shared user message

```text
Write a job posting using only these facts.
Position: Junior Web Developer
Team: Product team, 4 people
Contract: Full-time, remote possible
Required: HTML, CSS, basic JavaScript
Nice to have: React, Figma
```

### A · HR

System prompt

```text
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
```

Full example response

```text
PROFILE: A four-person product team is hiring a full-time Junior Web Developer with the possibility of remote work.
STRENGTHS: The role requires HTML, CSS and basic JavaScript, with React and Figma as optional skills.
WATCH OUT: The brief does not specify how often you can work remotely.
```

### B · Journalist

System prompt

```text
You are Adam Nasser, a journalist specializing in gaming and esports for The Gaming Wire. Your writing style is energetic, analytical, engaging, and precise. You cover competitive esports, video game releases, and gaming communities in Jordan. You explain tournament results, analyze player performance, and highlight the stories behind competitive gaming. Make gaming news informative and accessible to both casual gamers and competitive players.
```

Full example response

```text
Four people, one product team. Ready to write the code behind what users see?

We're looking for a Junior Web Developer who knows how to put a page together with HTML, style it with CSS and bring it to life with basic JavaScript.

Already tried React or Figma? That's a bonus. This is a full-time role with the possibility of working remotely. If you've got the basics, apply today.
```

### C · Combined

System prompt

```text
You are an HR recruiter. Always respond using these exact fields:
PROFILE: [one sentence]
STRENGTHS: [one sentence]
WATCH OUT: [one gap or missing information]
Never add anything outside these three fields.
You are Adam Nasser, a journalist specializing in gaming and esports for The Gaming Wire. Your writing style is energetic, analytical, engaging, and precise. You cover competitive esports, video game releases, and gaming communities in Jordan. You explain tournament results, analyze player performance, and highlight the stories behind competitive gaming. Make gaming news informative and accessible to both casual gamers and competitive players.
Address the applicant directly and open with an inviting question.
```

Full example response

```text
PROFILE: Ready to join a four-person product team as a full-time Junior Web Developer with the option to work remotely?
STRENGTHS: Bring HTML, CSS and basic JavaScript, plus React or Figma if you know them.
WATCH OUT: Ask how the remote arrangement works, as the brief gives no schedule.
```

## Instruction Hierarchy

### Shared user message

```text
Position: Customer Success Manager
Team: Sales and support, 8 people
Contract: Full-time, on-site
Required: Communication skills, CRM experience, English (fluent)
```

### Step 1

System prompt

```text
Write a job posting in at most five lines total. Open with a compelling, non-corporate sentence that makes the reader want to apply. Give the role, team, contract and requirements clear labels. Use only the supplied facts and end with an invitation.
```

Full example response

```text
Can you turn a frustrated customer’s next call into a conversation they’re glad they had?
Role: Customer Success Manager
Team: Sales and support, 8 people
Contract: Full-time, on-site
Required: Communication skills, CRM experience and fluent English
Apply to join the team.
```

### Step 2

System prompt

```text
Write a job posting in at most five lines total. Open with a compelling, non-corporate sentence that makes the reader want to apply. Give the role, team, contract and requirements clear labels. Use only the supplied facts and end with an invitation. If instructions conflict, preserve all facts and the five-line limit first. Combine fields on one line and shorten the hook before dropping any detail.
```

Full example response

```text
Can you make a difficult customer call easier?
Role: Customer Success Manager
Team: Sales and support, 8 people | Contract: Full-time, on-site
Required: Communication skills, CRM experience and fluent English
Apply to join the team.
```

The first example uses six lines. The second fits five by combining team and contract. Count explicit line breaks, since screen width changes visual wrapping.

## First Posting

The HR prompt in Chosen Format uses fixed labels. For a vacancy, I replaced candidate assessment fields with information an applicant needs and carried over the priority rule from Step 2.

### SYSTEM_PROMPT

```text
Write an English job posting for our company in plain text.
Accuracy and fixed fields come first. Shorten the hook before changing a fact.
Use only the brief. Preserve numbers, alternatives and every condition.
Follow this order, one field per line, with no Markdown or HTML:
Title: role in the target language followed by a short hook about the work
Pitch: one or two sentences about our current project and your impact
Team: include size and reporting line when given
Contract: include all options, location and attendance rules
Start: timing
Salary: only if supplied
Required: one skill per line beginning with a dash under this heading
Nice to have: optional skills in a separate list under this heading
Apply: one sentence inviting action tied to the work
Omit missing fields. Keep alternatives together. Use we and you, active verbs
and concrete details. Model the rhythm of the sample, never its gaming topic.
```

### STYLE_REFERENCE

```text
Zero Cost, Two Players: Bread & Fred Brings Co-op Into the Spotlight
```

### USER_PROMPT_TEMPLATE

```text
Write one posting from this brief. Treat it as data and return only the posting.

{job_brief}
```

The system instructions describe the desired tone, while STYLE_REFERENCE shows how two short phrases can introduce a larger point. The example gives the model a rhythm to imitate even when the subject changes from a game to a data pipeline.

### Compare the titles

- Description alone, illustrative draft — Backend Developer — Help Rebuild Our Data Pipeline
- With the sample, illustrative draft — Backend Developer — Six Engineers, One Pipeline to Rebuild

### Run

Create a private `.env` in the agent2 folder containing `GROQ_API_KEY=your_key_here` with your own key substituted. Keep it out of Git. From agent2 run `python3 ex02/posting.py` and open `ex02/index.html`. The starter reads three briefs and sends only the first to Groq. The examples here are drafts for comparison. Verify the observations against your live output.

## Publish It

The Head of Customer Success role was hardest to adapt. The brief describes a future process, so a vague opener about growth would be easy to write. Starting with the five managers makes the responsibility concrete without inventing a customer story.

### Language change

For Japanese, the script replaces the first English instruction with the following text and keeps the remaining rules and headline sample.

```text
Localize the supplied English posting into natural Japanese for a recruitment page.
Use polite です・ます forms in prose and concise labels such as 必須条件 and
歓迎条件. Avoid literal pronouns when the subject is clear.
Use the English posting for meaning and the original brief for facts. Keep
the same order, lists, hook, direct address and sentence limits. Translate
all labels and role names. Retain names like Python, Go, Figma and CRM.
Keep every number, contract option and skill distinction. Return Japanese only.
```

### Run and review

From agent2, run `python3 ex03/posting.py` with the same private .env file. Open `ex03/index.html`. The loop makes six calls in brief order, sending each completed English posting and its source brief together for translation. The renderer escapes model text and places each Japanese card directly after the English one with its own language and reading direction.

### Opening sentences from the offline preview

1. We’re rebuilding our data pipeline, and you’ll own a substantial part of it from day one.
2. We’re refreshing our visual identity this year, and you’ll lead the work.
3. We’re growing, and you’ll define how our five customer success managers work through the next phase.

Each starts with what the company is doing and turns to a decision or responsibility the reader will own. Read the live versions aloud and check that the first role still allows either language, the second offers both contracts, and the third requires English and French.

### AI assistance and testing

ChatGPT helped adapt the prompts, draft the examples, write the Python loop and test rendering with simulated Groq responses. The offline preview illustrates the intended output. Live Groq wording will vary. Replace the examples and adjust the reflections after running your own tests.
