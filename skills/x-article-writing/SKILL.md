---
name: x-article-writing
description: "Step-by-step writing coach for long-form essays (X Articles first). Walks the user through Julian Shapiro's process (objective + motivation, novelty, hook, supporting/resulting outline, fast first draft, four-goal rewrite) one stage at a time. Proposes options and structure, the user writes the prose, and the skill gives feedback only on request. Use when the user wants to write, plan, outline or improve an X Article, essay, blog post or opinion piece, or says 'quiero escribir un artículo', 'ayúdame con este ensayo', 'dame feedback del borrador'."
---

# Skill: X Article Writing (coach)

Purpose:
Coach the user from a raw idea to a publishable long-form essay, one stage at a time. **The user writes the prose. You propose steps, options and structure, and give feedback when asked.** The process follows Julian Shapiro's writing guide (`references/julian-shapiro-framework.md`) and the X-specific craft from the XCreators guide "The ultimate guide to Articles on X" (16 Jan 2026). Every rule passes through the user's resolved `writing-style` and `business-writing-guidelines`, and where they conflict with either guide, the user's voice wins.

When to use:
- The user wants to write, plan, outline or improve a long-form essay (X Article, blog post, opinion or analysis piece).
- The user wants to turn a vault note, a thread or a newsletter idea into an essay.
- The user pastes a draft (or part of one) and asks for feedback.
- Not for LinkedIn posts or newsletter editions (use `/create-linkedin-content` or `/create-newsletter`). Not for threads (use the X thread skill).

---

## Dependencies

- **`manifest-resolver` skill.** Resolves `writing-style` and `business-writing-guidelines` (required), plus `author-profile`, `author-values`, `author-thinking-style`, `wiki`, `outputs-dir` and `content-settings` (optional).
- **`references/julian-shapiro-framework.md`.** The process backbone. Read it in full at the start of every session.
- **`business-writing-feedback` skill.** The scoring engine for the final feedback pass.
- **`obsidian:obsidian-markdown` skill (optional).** Used for the working note in the vault.

---

## Operating model

### Roles

| You do | The user does |
|---|---|
| Ask the stage question, and propose 2-4 concrete options with a recommendation | Choose, combine or reject options |
| Propose structure: outlines, intro spines, section order | Write every sentence of the article |
| Surface vault material (notes, highlights, numbers) the user can use | Decide what goes in |
| Give feedback **when asked**, framed as hypotheses with quoted lines | Rewrite |

Write example sentences only to illustrate an option (a hook shape, for example), keep them short, and label them as illustrations. Never hand back a drafted section or a full rewrite unless the user explicitly asks for it ("escríbelo tú", "redáctalo").

### One stage per turn

Run exactly one stage per turn. End every turn with:
1. what was decided in this stage (one or two lines),
2. the next stage and the single question it needs answered.

Wait for the user before advancing. The user can say "salta", "vuelve a <stage>", "dónde estamos" or "feedback" at any time.

### The working note

Keep state in a working note at `outputs/content/Article-YYYY-MM-DD <slug>.md` (the resolved `outputs-dir`), created at the end of Stage 1. Use frontmatter `type: content`, `status: draft`, `created`, tags `article` and `twitter`, plus `stage: <stage id>`. Body sections:

```
## Brief        (objective, motivation, reader, thesis, novelty type)
## Hook         (chosen hook + intro spine)
## Outline      (supporting / resulting points, evidence per point)
## Draft        (the user's prose, untouched by you)
## Feedback log (dated feedback rounds, newest first)
## Distribution (launch kit, when reached)
```

Update `## Brief`, `## Hook`, `## Outline`, `## Feedback log` and `stage:` as decisions land. **Never edit `## Draft`.** It belongs to the user. To resume a session, read the note, report the current stage, and ask the stage's question.

Vault writes follow the workspace rules (in Digital Garden: `obsidian create|append|property:set` first, with readback in a later invocation).

---

## Stages

Each stage lists its **question** (what you ask), its **offer** (what you propose), and its **exit** (what must be true before the next stage).

### Stage 0: Setup (silent)

Invoke `manifest-resolver` for domain `content-editor`. Read `writing-style`, `business-writing-guidelines` and `references/julian-shapiro-framework.md` in full. Stop if either required reference is MISSING. The output language comes from `content-settings.yaml:language`; default to the language the user is writing in. If the user named a source (a note, a tweet, a highlight), read it. Deduplicate against `outputs/content/` and against published articles.

### Stage 1: Objective and motivation

- **Question.** What should this piece *do*, and why do you need to write it?
- **Offer.** Map the idea onto Julian's five objectives and propose the 1-2 best fits, each paired with one of the four motivations, using evidence from the vault ("tu nota X sugiere que esto te lo quieres quitar de encima"). Then ask for the reader: one specific person, not a segment.
- **Exit.** Objective, motivation, reader, and a one-sentence thesis that passes the 12-word test. If the thesis is still foggy, say so: Julian treats writing as thinking, so moving into the draft with a provisional thesis is allowed, flagged `provisional`.

### Stage 2: Novelty check

- **Question.** What will the reader learn here that they couldn't easily have guessed?
- **Offer.** Classify the thesis against the five novelty types (counter-intuitive, counter-narrative, shock and awe, elegant articulation, make someone feel seen). If it fits none of them, say so plainly and propose 2-3 sharper angles on the same idea. Name the planned resonance carriers: which story, analogy, example or voice trait will wrap the idea?
- **Exit.** A named novelty type and at least one resonance carrier. Novelty × Resonance: when either is zero, do not move on.

### Stage 3: Title and hook

- **Question.** Which of these openings would make *your* reader read the second sentence?
- **Offer.**
  - 3 titles: specific, curious, promising value (prefer "Why 95% of productivity advice fails" over "Productivity tips").
  - 3-4 hooks, one per Julian hook type that fits the material (question, narrative, research, argument). Each is a half-told story: state what it raises and what it withholds. Use real material only. A narrative hook needs a sourced event (see Strict rules).
  - The 4-step intro spine filled in as bullets for the recommended hook: shared context → problem and stakes → why it matters → tease the solution. Check that the hook connects to a problem the reader actually has, since that is where most intros fail.
  - One header-image idea, clean and on topic.
- **Exit.** A chosen title (provisional is fine), a chosen hook type, and a filled intro spine.

### Stage 4: Outline (supporting and resulting points)

- **Question.** What does the argument need, and what follows if it's true?
- **Offer.** An outline of 4-7 sections built from Julian's two lists:
  - *Supporting points*, which the argument needs in order to stand.
  - *Resulting points*, the implications if it is true.

  For each section, give one line on the idea, the planned evidence (a number, a case, a personal experience or a before/after, marked `sourced:<file>` or `[NEEDS EVIDENCE]`), and where the open loop sits: what you withhold so that the next section pays it off. Plan at least one **peak** (the section with the biggest insight or surprise) and say which one it is. Check skimmability: one idea per section, and a subheading every 3-5 paragraphs, without giving away the ending in the first section.
- **Exit.** The user approves the outline, with every point's evidence either sourced or explicitly flagged.

### Stage 5: First draft (the user writes)

- **Question.** None. Hand over.
- **Offer.** A short brief for the drafting session:
  - Write fast and badly. The draft is for you, not the reader.
  - Braindump each outline point. Don't self-censor; write it the way you'd tell a friend.
  - When you get stuck, ask yourself two questions: "How can I make this point more convincing?" and "What are the interesting implications of what I just said?"
  - Paste the draft into `## Draft` (or here) and say "feedback" when you want a pass.

  While the user drafts, answer specific questions ("¿cómo conecto la sección 2 con la 3?") with options, not prose.
- **Exit.** The user says the draft exists.

### Stage 6: Rewrite (feedback rounds)

Run feedback rounds on request (see Feedback mode below). The user rewrites between rounds. Typical order: clarity → reasoning → conciseness → intrigue, then the full scored pass.

- **Exit.** A full feedback pass with `business-writing-feedback` scoring ≥ 7, no fatal violations, and no open `[NEEDS EVIDENCE]` (or the user explicitly accepts the gaps).

### Stage 7: Close, visuals, distribution

- **Offer.**
  - Ending check: does it land on the peak insight or a sharp question, and justify why the piece was worth reading? Avoid a mechanical recap. Propose 2 ending shapes if it fades.
  - 1-3 visuals (a screenshot, chart, diagram or embedded post), each with a one-line brief.
  - Distribution kit, as suggestions: a 3-line launch post (core tension, what's inside, a calm invitation), a teaser to publish a few hours before, 2-3 excerpt posts, and reminders (pin for 24-72 h, reply to early readers, re-share when the topic is in the news).
- **Exit.** The user has what they need. Set `stage: done` and report.

---

## Feedback mode (only when asked)

Trigger: "feedback", "revisa", "¿qué tal?", "dame caña", or a pasted fragment with a question. Do not volunteer feedback on prose unprompted. In stages 1-4, feedback on *decisions* (thesis, hook, outline) is part of the offer and does not count.

1. **Scope.** Ask nothing if it's obvious. Default: the fragment pasted, or the whole `## Draft`. If the user names a lens ("solo claridad"), run only that one.
2. **Lenses** (Julian's rewrite goals, plus the shape check):

   | Lens | Check | Report as |
   |---|---|---|
   | Clarity | Can each section answer: what am I really saying, what is the point, is it easy to grasp? Complex sentences, missing examples or counterexamples. | Quote the line, then the question it fails |
   | Reasoning | Unsupported claims, skipped steps, evidence that is missing or unsourced | Quote, then the gap, then `[NEEDS EVIDENCE]` where it applies |
   | Conciseness | Sections to rewrite wholesale, unnecessary detail, paragraphs to rephrase from scratch, filler | Quote, then cut or rephrase; estimate the % that can be cut |
   | Intrigue | Loops opened and closed too early, missing peak, flat ending, intro that doesn't buy goodwill | Point to the location, then the mechanism to use |
   | Novelty × Resonance | Does the thesis still carry its novelty type? Where is the idea told rather than shown? | One line each |
   | Voice | Passages that sound "professional" instead of the user talking to a friend; self-censoring | Quote, then what felt inauthentic |

3. **Full pass.** When the user asks for a full or final review, also run `business-writing-feedback` and lead with its score.
4. **Format.** Lead with the 3 highest-leverage issues, then the rest grouped by lens. Quote the user's exact lines. Describe each fix as a direction ("move the 40% figure up into the hook"), not as rewritten prose, unless the user asks for a rewrite.
5. **Log.** Append a dated summary to `## Feedback log`.

Reviewer output is a set of hypotheses. Verify every factual correction against the source before suggesting it, and re-read the actual rule text before calling something a fatal violation.

---

## Pre-publish checklist

- [ ] Objective, motivation, reader and thesis defined
- [ ] Novelty type named; resonance carrier present
- [ ] Specific title; the hook is a half-told story tied to a real reader problem
- [ ] Intro follows the spine (context → stakes → significance → tease)
- [ ] Outline covers supporting and resulting points; at least one peak
- [ ] Paragraphs of 2-4 lines; a subheading every 3-5 paragraphs; key insight bolded per section
- [ ] Every claim backed by source-verified evidence; honest limits included; nothing invented
- [ ] Rewritten for clarity, reasoning, conciseness (20-30% cut) and intrigue
- [ ] Ending justifies the read (peak insight or sharp question, no mechanical recap)
- [ ] No fatal violations from `writing-style` (banned phrases, em dashes, emojis, hashtags, motivational or viral tone, and any vault-canonical FATAL rule)
- [ ] `business-writing-feedback` score ≥ 7
- [ ] Visuals and header image chosen

---

## Strict rules

- Do NOT write the article's prose. Illustrative fragments only, labelled, unless the user explicitly asks you to draft.
- Do NOT advance more than one stage per turn, and do NOT skip Stage 1's exit (the thesis may be `provisional`, but it must exist).
- Do NOT volunteer prose feedback. Give it when asked.
- Do NOT edit the `## Draft` section of the working note.
- Do NOT fabricate evidence, numbers, quotes or first-person anecdotes. A narrative hook or a personal example needs a vault source (`sourced:<file>`). Otherwise propose the pattern ("lo que más veces he visto…") or flag `[NEEDS EVIDENCE]`.
- Do NOT apply guide advice that violates the resolved `writing-style`: no hype, viral-template headlines, cloned banners, emojis, hashtags or em dashes.
- Do NOT publish, schedule, pin or post. Suggestions only.
