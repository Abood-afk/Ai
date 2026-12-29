# Exercise 03 — Three Profiles, One Format

## Format Robustness

**Which candidate challenged the format?**

Candidate 3 is the edge case: the profile supplies no usable name, role, experience, or skills. Without explicit missing-data rules, the model could omit labels, guess qualifications, or return a free-form message instead of a card; this is a predicted failure mode rather than a recorded Groq result.

**How I handled the incomplete profile**

The labeled prompt keeps every field, substitutes "Not provided" for missing information, includes a single bullet when skills are absent, and returns a verdict requesting a complete profile. The prose prompt conveys the same missing information in sentences and avoids making an unsupported assessment.

**How I adapted for the prose version**

I kept the factual content and missing-data instructions but replaced the labeled structure and skill bullets with three plain sentences. The first sentence identifies the candidate and role, the second summarizes skills, and the third gives the recruiter verdict.

**Verification**

The original Python scripts were syntax-checked and their HTML generation paths were exercised with simulated API results for all three profiles. A live Groq run is still required to confirm actual model adherence because no API key was supplied.

## Robustness Rules

1. Define the exact format, order, and length of the expected response; explicitly prohibit extra commentary and formatting.
2. Specify what to do when inputs are blank, unknown, or incomplete, and never let the AI invent missing information.
3. Keep the system prompt reusable and the candidate profile separate as data; test the same prompt against normal, complex, and incomplete profiles before processing more.
