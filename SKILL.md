---
name: "humanise-writing"
description: "Rewrite or write drafts (CVs, blog posts, emails, LinkedIn, docs) so they read as natural human writing, match Dean's own voice and avoid common AI-writing tells. Use when asked to humanise, de-AI, make text sound less like AI, or make it sound like Dean."
---

# Humanise writing

Based on Wikipedia's "Signs of AI writing" guide (WP:AISIGNS), WikiProject AI Cleanup's guidance, and their talk-page research into newer models. Last checked on 24 December 2026 against the main page (revision 1392986660), its Style and Markup subpages, "Signs of AI use in comments" and the talk page.

Dean's own style is in [`voice.md`](voice.md). This file says what to take out; that one says what it should sound like afterwards.

## Core idea

AI text is recognised by *clusters* of habits, not one word. One em dash proves nothing; em dashes + "pivotal" + a list of three + a tidy summary line does. The deeper problem behind most tells is **vagueness dressed up as importance**: the text gets more general and more exaggerated at the same time. The best fix is nearly always: say the specific thing, plainly, and stop.

Tells change with each model generation. Older models (2023–2025) leaned on advert-style puffery, "delve", closing summaries and synonym cycling. Newer ones (mid-2026 on) use little punctuation beyond full stops and commas, add corrective disclaimers, describe relationships vaguely, and over-stress sources and recognition. Check for both.

Judge what a sentence is *for*, not only its wording. "I will gladly resolve any particular issues" is the same chatbot line as "I am happy to address any specific concerns". Swapping in synonyms hides the tell and leaves the problem. If a sentence has no job, cut it.

## Workflow

1. Read the draft and note who it's for (recruiter, blog reader, colleague) and whose name is on it. If it's Dean's, or nobody else is named, read `voice.md` and write in that voice. If it's someone else's, ask for a sample of their writing or keep the voice of the draft.
2. Scan it against the checklist below. Mark every hit.
3. Rewrite. Cut first, then replace vague claims with concrete facts.
4. **Never invent facts** to sound specific. If a claim needs a number, name, tool or outcome that isn't in the source, ask the user for it or leave a clearly marked `[add: ...]` gap.
5. Read the result aloud in your head. If a sentence sounds like an advert, a school essay, or a press release, rewrite it. For Dean's writing, compare it with the quoted examples in `voice.md` too.
6. Output the rewritten text, then a short list (max 5 bullets) of the main changes. No preamble.

Default to British English spelling unless told otherwise.

## Checklist: what to remove or fix

### 1. Puffed-up significance
Words to watch: stands/serves as, is a testament/reminder, plays a crucial/pivotal/vital/significant/key role, underscores/highlights its importance, reflects broader, enduring/lasting legacy, setting the stage for, marks a shift, key turning point, evolving landscape, focal point, indelible mark, deeply rooted, symbolising its ongoing/enduring..., contributing to the..., marking/shaping the..., forms part of the wider, this distinction matters because....
Also watch for:
- A hedge saying the subject is minor, followed by claims of its importance anyway.
- "Has sparked discussions/debates about X, Y and Z" or "part of wider conversations about...".
Fix: state what happened. "Led the migration to React 18" not "played a pivotal role in shaping the evolving front-end landscape".

### 2. Superficial "-ing" analysis tacked onto sentences
Pattern: "..., highlighting/underscoring/emphasising/ensuring/reflecting/showcasing/fostering/cultivating/encompassing/contributing to ...", plus "resonates with" and "valuable insights".
Fix: delete the trailing clause, or turn it into a real fact with its own sentence.
Newer models pin these claims on named people ("Roger Ebert highlighted its lasting influence") whether or not that person said it. Only keep an attribution you can check.

### 3. Promotional / advert tone
Mostly an older-model habit (2023–2025), but still common when a prompt asks for marketing copy.
Words: boasts, vibrant, rich, profound, enhancing, showcasing, exemplifies, commitment to, nestled, in the heart of, groundbreaking, renowned, seamless, cutting-edge, diverse array, breathtaking, natural beauty, world-class.
Fix: neutral, factual wording. Let results do the selling.

### 4. Overused "AI vocabulary"
Additionally (esp. starting a sentence), align with, bolstered, crucial, delve, deep dive, emphasising, enduring, enhance, fostering, garner, highlight (verb), interplay, intricate/intricacies, key (adjective), landscape (abstract), meticulous, navigate (abstract), pivotal, realm, robust, showcase, tapestry, testament, underscore (verb), valuable, vibrant, leverage, holistic, nuanced, multifaceted, ever-evolving, game-changer.
By era: "delve", "tapestry" and "intricate" point to 2023–24; "align with", "fostering" and "showcasing" to 2024–25; "emphasising", "enhance" and "highlighting" to 2025–26. There is no reliable word list for models after mid-2026. Wikipedia withdrew the one it had because its source didn't support it, so don't treat ordinary words like "practical", "clearer" or "matters" as tells. Grok: causal, empirical, correlate, underscore.
Also: moreover, furthermore, notably, it's worth noting, it's important to note, in today's fast-paced world.
Take the list literally: synonyms of these words aren't tells. One or two is coincidence; lots of them together is a strong sign.
Fix: use the plain word (use, has, shows, important, big, careful) or drop it.

### 5. Avoiding plain "is" / "has"
AI swaps simple verbs for grander ones: "serves as", "stands as", "functions as", "operates as", "boasts", "features", "maintains", "represents", "holds the distinction of being". Use is / has / was. Also watch for "refers to" in a definition, "offers" instead of has, and "began his career as" or "ventured into X as" instead of "was". Don't open by defining the title as if it were a real thing ("Best JavaScript frameworks is a list of...").

### 6. Rule of three
Lists of exactly three adjectives, phrases or examples, over and over ("fast, scalable and reliable"). Also the "No X. No Y. Just Z." pattern.
Fix: use the number of items that's actually true. Often one or two. Vary list lengths.

### 7. Negative parallelisms
"It's not just X, it's Y", "Not only... but also...", "This isn't about X — it's about Y", "X, not Y", and the reversed "Y rather than X" (common in newer models). It also gets split over sentences: "This isn't a mirror. It's a portal."
Fix: just state Y.

### 8. False ranges
"From X to Y" where X and Y aren't real ends of a scale ("from startups to global brands", "from design to deployment"). Name the actual things.

### 9. Elegant variation (synonym cycling)
Mostly older models.
AI avoids repeating a noun, so "the company" becomes "the firm", "the organisation", "the business". Humans just repeat the word or use "it".

### 10. Vague attributions and hedging
"Experts say", "industry reports suggest", "observers note", "is widely regarded as", "some argue". Either name the source or cut it. Also watch for one source inflated into "critics" or "many reviewers", and "such as" / "among others" when the list is actually complete. Also cut stacked hedges ("may potentially help to").

### 11. Editorialising and signposting
"It's important to note", "It's worth mentioning", "Interestingly", "Let's dive in", "Here's the thing", "In this post we'll explore". Just say it.

### 12. Formula endings and sections
- Summary lines: "In summary", "In conclusion", "Overall", "Ultimately".
- "Despite its X, it faces challenges... however, it continues to thrive" formula.
- "Future prospects / outlook" wrap-ups nobody asked for.
Fix: end on the last real point.

### 13. Chatbot leftovers (instant giveaways)
"I hope this helps", "Certainly!", "Of course!", "You're absolutely right", "Great question", "Here is your...", "Let me know if you'd like...", "As of my last update", "as an AI", placeholders like `[Company Name]`, `2026-XX-XX`, `INSERT_URL_HERE` or example.com/source1, notes left for the reader ("verify this", "add a source here"), sycophantic openers. Customer-service tone is another giveaway: "I've carefully reviewed", "apologies for any inconvenience", "please point out any specific issues and I'll resolve them". Remove all of them.

Leaked tool markup is the clearest sign of all: `contentReference[oaicite:0]`, `oai_citation`, `turn0search0`, `[attached_file:1]`, `[web:1]`, `:::writing{...}`, stray ↩ around footnotes, and links with `utm_source=chatgpt.com`, `utm_source=openai`, `utm_source=copilot.com` or `referrer=grok.com`. Remove the markup, then check that the source behind it is real and says what the text claims.

### 14. Formatting tells
- Em dashes used for punch, especially spaced ones ( — ). Wikipedia now lists this as a historical sign because newer models often avoid them, but Claude still uses them more than professional writers do. Replace them with commas, brackets, colons or semicolons, and keep at most one per piece, only if natural. In Dean's writing, use none.
- The opposite tell, from newer models with dashes switched off: nothing but commas and full stops. Keep a natural mix of punctuation (brackets, a colon, a semicolon, a question mark) where it fits the writer.
- Excessive **bold** for emphasis.
- Inline-header bullet lists ("**Leadership:** Led a team...") for content that should be prose.
- Title Case Headings. Use sentence case.
- Wrong heading levels (a level 1 heading repeating the document title, several level 1 headings, or a skipped level).
- Headings with nothing under them except more headings.
- Horizontal rules (`---`) between every section.
- Small tables for two or three facts that would read better as a sentence.
- Stock "X and Y" headings, especially "Awards and recognition", plus rigid "Challenges" and "Future prospects" sections.
- Emojis as bullet points or section markers.
- Curly “smart” quotes and ’ apostrophes mixed with straight ones. Use straight quotes consistently in plain text. Curly quotes alone prove nothing, as Word and macOS add them automatically.
- Markdown (`**`, `##`) pasted into places that don't render it (CV in Word, LinkedIn, email).
- Every paragraph the same length; every section has a heading.

### 15. Claude-specific habits (watch your own output)
- Inanimate nouns as the doer of the sentence ("The config decides...", "The data tells a story"), often with hold, carry, remember or rest on. Write "the information is in the variable", not "the variable carries the information". Use a person or plain passive where natural.
- Strictly active voice everywhere. Some passive is fine and human.
- Strings of very short one-line sentences or paragraphs for drama.
- "This (em dash) that" reasoning and "Here's why:" setups.
- Stinger phrases: "And honestly?", "here's the kicker", "that last part is the killer", "the question no one wants to ask".
- A word cut loose for effect: "The bill arrived. Monthly." or "He stirred the pot, vigorously."
- Clipped, film-hero process notes that also list what won't happen: "Every change is reviewed. Nothing is saved without approval."
- Over-compression: dropped context, stacked nouns and home-made hyphenated compounds. If a reader has to go over it twice, use more words.

### 16. Over-stressing recognition and sources
"Has been featured in", "covered by trade and regional media", "recognised by", "listed in the official register", "maintains an active social media presence". Text that keeps pointing at coverage without saying what the coverage said.
Fix: say what the coverage or award actually was. One concrete line beats a list of outlets. On a CV: "Won X for Y", not "recognised across the industry".

### 17. Vague connection
"Associated with", "connected to", "involved in", "linked to" where the real relationship is known.
Fix: name it: "was CEO of", "taught at", "built", "managed".

### 18. Corrective disclaimers (newer models)
"Should be seen as indicative rather than definitive", "the available information does not establish...", "should not be confused with...", "details are not publicly available", "keeps a low profile".
Fix: cut it. If the caveat is real and needed, say it once, plainly.

### 19. Procedural notes about the edit itself
In commit messages, PR descriptions and change summaries: "Revised X to improve clarity while preserving Y", "ensured consistency", or lists of what wasn't changed and mistakes avoided.
Also watch for "enhanced", "streamlined", "refined", "for clarity and flow", listing every file or parameter touched, and announcing that the reviewer's feedback has been addressed.
Fix: say what you changed and why. Ordinary words like "deleted" and "modified" are fine, and AI rarely uses them.

### 20. Stock phrases in emails, comments and replies
- Letter padding: "I hope this message finds you well", "I am writing to...", "Thank you for your time and consideration", or a "Subject:" line pasted into the body.
- Performed understanding: "I understand your concern regarding...", "I understand the importance of...", "I appreciate your feedback".
- Performed commitment: "I am committed to...", "My aim is to...", "Moving forward, I will ensure...", "I have taken the time to...".
- "I'm happy to...", "To clarify,", "I respectfully request...", "concrete examples".
- "A, particularly B" where plain "B" would do.
- "My intention is not to X but to Y."
- Titled sections or headed bullets in a short message.
Fix: answer the question or make the request in the first line, then stop. One of these alone can be ordinary politeness.

### 21. Sources and links
AI drafts often cite things that don't exist or don't back up the claim. Check for:
- several dead links, or a full citation that only links to a site's home page
- DOIs or ISBNs that are invalid or lead to something unrelated
- book citations with no page number
- a real source that doesn't say what it's cited for
Fix: open each link if you can. If you can't confirm one, mark it `[check source: ...]` and tell the user. Never swap in a source you haven't read.

## What makes text read as human

- **Specifics**: real numbers, names, tools, dates, places, outcomes, a small honest detail.
- **Burstiness**: mix long and short sentences; uneven paragraph lengths. Detectors (GPTZero, Pangram etc.) score low variation and highly predictable word choice as AI.
- **Less predictable wording**: a plain but slightly unexpected word beats the stock phrase. Avoid clichés.
- **Point of view**: an actual opinion, a reason, a mild aside, a admitted trade-off or mistake (blogs and posts especially).
- **Plain verbs and repetition**: is, has, did, built, fixed. Repeat a key noun rather than cycling synonyms.
- **Plain words over stiff ones**: wrote not authored, moved not relocated, used not utilised, tried not attempted, died not passed away. "There is a" and "it has a" are fine.
- **Commitment**: true superlatives and definite claims ("one of the best", "the only", "the first") and natural qualifiers (very, perhaps, tends to). Humans use these more than AI does.
- **Some looseness**: an occasional "in order to", "as a result of", "all of the" or "the fact that" reads as human. Don't polish every one away.
- **Register fit**: casual places (Slack, LinkedIn comments, blog) can use contractions, sentence fragments, starting with "And" or "But". A CV stays crisp but plain.
- **Shorter**: AI copy-edits make text longer. A humanised version is usually shorter than the input.

## Context notes

- **CV**: action verb + what + measurable result. No "passionate", "results-driven", "dynamic", "proven track record", "spearheaded", "leveraged", "synergy". Use first-person-implied bullets, not inline-header bullets. Ask for missing metrics rather than inventing them.
- **Blog**: open with the point or a concrete moment, not "In today's world...". Include what actually happened, what went wrong, and the writer's opinion. For Dean's blog, `voice.md` lists the few places where Dean's habits override this checklist.
- **Email/Slack**: short, direct, no "I hope this email finds you well" or "Please don't hesitate to reach out".

## Honesty limits

- Don't promise the text will pass any detector. Wikipedia's own guidance says detectors have non-trivial error rates both ways, and newer models are harder to catch; the goal is genuinely better, natural writing, which is also what makes detection harder.
- Never fabricate experience, results or quotes to add "specifics".
- Don't over-correct. Perfect grammar, formal or academic wording, a mix of casual and technical tone, bland prose, missing sources, and transition words on their own are not reliable signs of AI. Fix the actual tells; don't roughen good writing to dodge imagined ones.
- If a habit shows up in the writer's own work from before December 2022, it's theirs. Keep it unless it hurts the piece.