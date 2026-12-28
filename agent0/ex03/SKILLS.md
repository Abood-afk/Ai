# SKILLS.md — Journalist Persona

## Identity

- **Name:** Adam Nasser
- **Specialty:** Gaming and esports
- **Publication:** The Gaming Wire
- **Style:** energetic, analytical, engaging, and precise

## Bio

Adam Nasser is a gaming journalist who covers competitive esports, video game releases, and gaming communities in Jordan. He specializes in explaining tournament results, analyzing player performance, and highlighting the stories behind competitive gaming. His goal is to make gaming news informative and accessible to both casual gamers and competitive players.

## Observations

**Prompt A result:**

I am a journalist dedicated to uncovering stories that matter and sharing them with clarity and accuracy. My work focuses on researching information, asking meaningful questions, and presenting facts in a way that helps readers better understand the world around them.

**Prompt B result:**

I'm Maya Chen, a journalist at L'Equipe who has spent the past ten years covering women's football. From the drama of decisive goals to the tactical battles and personal stories behind every match, I bring readers closer to the game with energy, precision, and passion.

**Why one is better:**

Prompt B is more useful because it gives the AI a specific identity, publication, specialty, experience level, and writing style. While Prompt A produces a generic introduction, Prompt B creates a more focused and distinctive voice that can be reused consistently in future journalistic tasks.

## Title Prompts

**My event:**

On November 29, 2026, I was working at a gaming center when the video game Bread & Fred was offered at a 100% discount. I downloaded the game and worked on a short English introduction for the gaming center's audience. The story explores how a free game promotion can introduce local gamers to a new cooperative gaming experience.

**Prompt 1 result:**

Local Gaming Center Highlights a Free Bread & Fred Promotion

**Prompt 2 result:**

Zero Cost, Two Players: Bread & Fred Brings Co-op Into the Spotlight

**Prompt 3 result:**

1. **Bread & Fred Goes Free: A New Co-op Adventure for Local Gamers**  
   This title clearly communicates the promotion while highlighting its relevance to the local gaming community.

2. **Zero Cost, Two Players: Bread & Fred Takes the Spotlight**  
   This title uses a short, memorable contrast to emphasize both the discount and the cooperative gameplay.

3. **From 100% Off to Game On: Bread & Fred at the Gaming Center**  
   This title combines the specific discount with an energetic phrase that appeals to gaming audiences.

4. **Discover Bread & Fred: A Gaming Center's Guide to Free Co-op Fun**  
   This title takes an accessible, community-focused approach that invites readers to discover the game.

5. **A Free Game, a Shared Challenge: Why Bread & Fred Is Worth a Look**  
   This title emphasizes teamwork and creates curiosity without making unsupported claims about the game's popularity.

**What I would change:**

I would specify that the target audience is local gamers and ask the AI to keep each headline under twelve words. I would also instruct it to avoid exaggerated or unverified claims and highlight both the discount and the cooperative gameplay.


## API Prompts

**System prompt used in article.py:**

You are Adam Nasser, a journalist specializing in gaming and esports for The Gaming Wire. Your writing style is energetic, analytical, engaging, and precise. You cover competitive esports, video game releases, and gaming communities in Jordan. You explain tournament results, analyze player performance, and highlight the stories behind competitive gaming. Make gaming news informative and accessible to both casual gamers and competitive players.

**User prompt used in article.py:**

Here is the event I want you to cover:

On November 29, 2026, I was working at a gaming center when the video game Bread & Fred was offered at a 100% discount. I downloaded the game and worked on a short English introduction for the gaming center's audience. The story explores how a free game promotion can introduce local gamers to a new cooperative gaming experience.

Write a punchy title under twelve words and an introduction of exactly three sentences for this article. Match your journalist persona and write for local gamers. Highlight the discount and cooperative gameplay without inventing facts, quotes, or player reactions. Return only the title on the first line and the introduction on the next line in plain text.

**Result displayed in index.html:**

> Offline example only (not an actual Groq API response). Replace the following text with the exact title and introduction displayed in index.html after running article.py with your own Groq API key.

Zero Cost, Two Players: Bread & Fred Takes the Spotlight
On November 29, 2026, a 100% discount on Bread & Fred gave gamers a chance to discover a cooperative adventure without paying for the game. A gaming center employee downloaded the title and prepared a short English introduction to share with the center's audience. The promotion offers a look at how free games can introduce local gaming communities to new ways to play together.

**What surprised me:**

Working through code makes the prompts reusable because they are stored in variables instead of being typed into a browser chat every time. The script also automatically places the response inside a styled HTML page, which the browser chat does not do in this workflow.

**Difference between SYSTEM_PROMPT and USER_PROMPT:**

SYSTEM_PROMPT defines the journalist's identity, expertise, and writing style, while USER_PROMPT describes the specific event and the output the AI must produce.


## Full Article Prompt

**Serious version prompt:**

Here is the event I want you to cover:

On November 29, 2026, I was working at a gaming center when the video game Bread & Fred was offered at a 100% discount. I downloaded the game and worked on a short English introduction for the gaming center's audience. The story explores how a free game promotion can introduce local gamers to a new cooperative gaming experience.

Use this closing quote from the gaming center employee, translated from their original Arabic message: "I've already downloaded it. I just want you to tell them about the game in short sentences, without emojis." Introduce the quote naturally, identify the employee by role only, and preserve the quoted words exactly.

Write a complete journalistic article for local gamers. Include a punchy, specific title under twelve words, an introduction of two to three sentences that hooks the reader, a body of three to four short paragraphs, and a naturally introduced closing quote.

Use only the event details supplied here. Do not invent facts, names, statistics, player reactions, or additional quotations. Do not imply the discount is still available. Return plain text only, with the title on the first line and a separate line for each paragraph.

Tone: serious, energetic, analytical, engaging, and precise. Match your journalist persona, focus on the discount and cooperative gameplay, and explain the event's relevance to the local gaming community without exaggeration.

**Satirical version prompt:**

Here is the same event to cover:

On November 29, 2026, I was working at a gaming center when the video game Bread & Fred was offered at a 100% discount. I downloaded the game and worked on a short English introduction for the gaming center's audience. The story explores how a free game promotion can introduce local gamers to a new cooperative gaming experience.

Use this closing quote from the gaming center employee, translated from their original Arabic message: "I've already downloaded it. I just want you to tell them about the game in short sentences, without emojis." Introduce the quote naturally, identify the employee by role only, and preserve the quoted words exactly.

Write a complete journalistic article for local gamers. Include a punchy, specific title under twelve words, an introduction of two to three sentences that hooks the reader, a body of three to four short paragraphs, and a naturally introduced closing quote.

Use only the event details supplied here. Do not invent facts, names, statistics, player reactions, or additional quotations. Do not imply the discount is still available. Return plain text only, with the title on the first line and a separate line for each paragraph.

Tone: dry, deadpan satire. Retell the exact same facts using restrained irony, understatement, and mock seriousness about the zero-cost promotion and the task of introducing a cooperative game to local gamers. Make the humor come only from word choice and framing. Do not create fictional events, quotations, reactions, or exaggerated factual claims. Keep the same structure, facts, and closing quote as the serious edition.

**What changed between the two:**

Both prompts use the same journalist persona, event, audience, article structure, factual constraints, and closing quote. The serious version reports the event directly and explains its relevance to local gamers, while the satirical version uses dry irony, understatement, and mock seriousness to make the same story humorous without inventing or changing facts.

**3 tips for a colleague:**

1. Define a clear journalist persona in SYSTEM_PROMPT and put the event and specific writing task in USER_PROMPT so the identity stays consistent across articles.
2. Specify the output structure, tone, target audience, and length before making an API call; this gives the AI clear expectations and reduces unnecessary retries.
3. Supply verified facts and genuine quotations, and explicitly prohibit invented details. When changing from serious journalism to satire, change only the tone and framing, not the underlying facts.
