---
name: x-article-writing
description: "Plan, draft and edit a long-form essay (X Article first) from a vault idea, using the purpose, hook, skimmable structure, voice, evidence, edit and close checklist, filtered through the user's voice."
type: reference
status: active
---

# Skill: X Article Writing

Purpose:
Guide the creation of a long-form essay from idea to publishable draft. The craft checklist comes from the official XCreators guide "The ultimate guide to Articles on X" (16 Jan 2026), complemented with source-verified evidence and honesty practices. Every rule is filtered through the user's resolved `writing-style` and `business-writing-guidelines`: where any guide and the user's voice conflict, the user's voice wins.

When to use:
- When the user wants to write, outline, draft or improve a long-form essay (X Article, blog post, opinion or analysis piece).
- When turning a vault note, a thread or a newsletter idea into an essay.
- Not for LinkedIn posts or newsletter editions (use `/create-linkedin-content`, `/create-newsletter`).

---

## Dependencies

- **`manifest-resolver` skill**: resolve `writing-style` and `business-writing-guidelines` (required), plus `author-profile`, `author-values`, `author-thinking-style`, `wiki`, `outputs-dir` and `content-settings` (optional).
- **`business-writing-feedback` skill**: final quality gate (score >= 7).
- **`obsidian:obsidian-markdown` skill (optional)**: when the draft is saved as a vault note.

---

## Process

1. **Resolve config.** Invoke `manifest-resolver` for domain `content-editor`. Read `writing-style` and `business-writing-guidelines` in full. Stop if either is MISSING. Output language: `content-settings.yaml:language`.

2. **Gather the source.** Ask for or locate the idea (wiki note, tweet in `records/tweets/`, raw notes). Deduplicate against `outputs/content/` and published articles.

3. **Define the purpose (before any sentence).** Write down, and confirm with the user:
   - What should the reader think, feel or do after reading?
   - Who exactly is the reader?
   - The single thesis in one sentence (12-word test).
   Do not continue without these three answers.

4. **Title and hook.** Propose 3 titles and 3 opening sentences.
   - Titles: specific, curious, promise value. Specific beats generic ("Why 95% of productivity advice fails" over "Productivity tips for 2026").
   - The first sentence skips the warm-up and earns the second.
   - Suggest a header image idea: visually clean and relevant to the topic (never a cloned viral banner).
   - Adapt to the user's voice: a calm hook, never clickbait or hype.

5. **Outline for skimmability (without being predictable).** Before drafting, produce an outline where:
   - each section carries one clear idea,
   - there is a subheading every 3-5 paragraphs,
   - each section has a key insight that can be bolded,
   - evidence is planned for every claim (see step 7),
   - the structure does not give away the ending in paragraph one.

6. **Draft with a recognizable voice.**
   - Short paragraphs (2-4 lines), one idea per paragraph.
   - Bullets and numbered lists over walls of text, when the content is genuinely a list.
   - Bold the key insight of (almost) every section.
   - Conversational second person ("tú") where it fits the user's voice. If it sounds overly "professional", rewrite it like talking to a smart friend.
   - Prefer the concrete over the generic.

7. **Show, don't just tell (and show the mess).**
   - Follow every claim with evidence: a number, a real case, a personal experience or a before/after.
   - Pull all numbers directly from the original source (vault, analytics, X), never from memory. Never invent figures, quotes or anecdotes: mark any gap as `[NEEDS EVIDENCE]`.
   - Include an explicit honest note where relevant: what did not work, what you are still unsure about, or what you left out.
   - Where useful, suggest embedding the user's own posts or articles as living examples.

8. **Edit ruthlessly (two more passes).**
   - Pass 2: cut 20-30% of the word count, remove filler ("very", "really", "in order to" and equivalents in the output language), and read aloud to fix awkward or "too polished / AI-perfect" phrasing.
   - Pass 3: run the `business-writing-feedback` skill. If overall < 7, rewrite.

9. **Visuals and formatting.** Suggest 1-3 visuals (screenshot, chart, diagram, embedded post) with a one-line brief each. Clear subheads and generous whitespace.

10. **Close strong.** End on the highest point of insight or a sharp question that invites replies—avoid a mechanical recap or fade-out. Optional: a one-line "Next:" teaser only if the piece is part of a series.

11. **Distribution kit (suggestions only).** Produce, as plain text for the user to review:
    - a 3-line launch post (core thesis or tension, what is inside, calm invitation to read; no emojis or hype),
    - a teaser post or question to publish a few hours before,
    - 2-3 excerpt posts that link back to the article,
    - reminders to pin the article for 24-72 hours, reply to early readers, and re-share when relevant to the news cycle.
    Never post, schedule or pin anything without the user's explicit OK.

12. **Save and report.** Save to `outputs/content/Article-DD-MM-YYYY.md` with frontmatter `type: content`, `status: draft`, tags `article`, `twitter`. Report: title options, word count before and after the cut, score, and any open `[NEEDS EVIDENCE]` gaps.

---

## Pre-publish checklist

- [ ] Purpose, reader and thesis defined
- [ ] Specific title; calm hook in the first sentence
- [ ] Paragraphs 2-4 lines; subheading every 3-5 paragraphs; non-predictable structure
- [ ] Key insight bolded per section
- [ ] Every claim backed by source-verified evidence; honest limits included; no invented data
- [ ] Cut 20-30%; filler removed; read aloud; sounds human, not over-polished
- [ ] Visuals suggested; header image chosen
- [ ] Strong close (peak insight or sharp question, no mechanical recap)
- [ ] No fatal violations from `writing-style` (banned phrases, em dashes, emojis, hashtags, motivational or viral tone)
- [ ] `business-writing-feedback` score >= 7

---

## Strict rules

- Do NOT draft before the purpose, reader and thesis are confirmed.
- Do NOT fabricate evidence, numbers, quotes or anecdotes.
- Do NOT apply guide advice that violates the resolved `writing-style`. Ignore "spicy" or hype tone, viral-template headlines, cloned banners, emojis, hashtags and em dashes.
- Do NOT publish, schedule, pin or post. Drafts and suggestions only.
