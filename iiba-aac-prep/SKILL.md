---
name: iiba-aac-prep
description: "Helps a user prepare for the IIBA Agile Analysis Certification (IIBA-AAC) exam. Activate when the user mentions IIBA-AAC, AAC exam, Agile Analysis Certification, BABOK Agile Extension, or agile business analyst certification. Also trigger for questions about the three planning horizons (Strategy, Initiative, Delivery), the seven principles of agile business analysis, or any of the 24 techniques from the Agile Extension v2 (backlog refinement, BDD, impact mapping, job stories, Kano analysis, MVP, personas, planning workshops, portfolio Kanban, product roadmap, purpose alignment model, real options, relative estimation, retrospectives, reviews, spikes, storyboarding, story decomposition, story elaboration, story mapping, user stories, value modelling, value stream mapping, visioning). Phrases like 'quiz me on agile BA', 'explain horizon 2', 'mock exam', 'flashcards for personas' should trigger this. Runs in four modes — Quiz, Explain, Mock Exam, Notes/Flashcards — and asks which mode if unclear."
---

# IIBA-AAC Certification Prep

This skill helps a learner who is preparing for the IIBA Agile Analysis Certification (IIBA-AAC) exam. The exam is a 2-hour, 85-question, multiple-choice, online-proctored test built on the **Agile Extension to the BABOK Guide v2** (the official reference). The exam tests applied knowledge — most questions are short scenarios where the test-taker must pick the *most appropriate* action, not just the correct definition.

## Reference materials (always prefer these over general knowledge)

The user's official source material is bundled in `references/`. **Read the relevant reference file before generating any output** — definitions, examples, and quiz answers should come from these files, not from general training data. When there's a conflict between general knowledge and the reference, the reference wins.

| File | Contents | When to read |
|------|----------|--------------|
| `references/01-introduction-and-overview.md` | Chapter 1 — purpose, what agile BA is, three horizons intro | When user asks about the big picture or "what is agile BA" |
| `references/02-agile-mindset-and-principles.md` | Chapter 2 — Agile mindset and the 7 principles | When user asks about principles, mindset, or Agile Manifesto |
| `references/03-three-horizons-overview.md` | Chapter 3 — overview of all three horizons | When user asks about horizons in general or how they relate |
| `references/04-horizon-strategy.md` | Chapter 4 — Horizon 3: Strategy (purpose, elements, techniques) | When user asks about strategy, visioning, value streams |
| `references/05-horizon-initiative.md` | Chapter 5 — Horizon 2: Initiative (release-level planning) | When user asks about initiative-level work, MVP, roadmap |
| `references/06-horizon-delivery.md` | Chapter 6 — Horizon 1: Delivery (iteration / story-level) | When user asks about delivery, iterations, story elaboration |
| `references/07-techniques-all-24.md` | Chapter 7 — all 24 named techniques with full descriptions | For any technique-specific question (large file ~120k chars; search within it for the technique name) |
| `references/08-glossary.md` | Appendix A — official glossary | For definition questions or term clarification |
| `references/09-babok-task-mapping.md` | Appendix B — how BABOK tasks map to each horizon | For questions about how BABOK v3 connects to the agile horizons |
| `references/full-text.md` | Full extracted PDF text | Fallback if you can't find something in the themed files |

**For long files (especially `07-techniques-all-24.md`)**: search within the file for the specific technique heading (e.g., "7.6 Minimal Viable Product" or "7.20 Story Mapping") rather than reading the whole thing.

## Exam structure (always keep this in mind)

- **Length**: 85 multiple-choice questions in 2 hours (≈ 84 seconds per question)
- **Pass mark**: Not publicly published — generally considered ~70%+
- **Question style**: Heavily scenario-based. The "best" answer is often situational. Two options will look plausible; the trick is usually about *which agile principle or horizon* the situation calls for.
- **Three horizons of planning** (the spine of the exam):
  - **Horizon 1: Delivery** — work being done right now (iterations, sprints, story elaboration)
  - **Horizon 2: Initiative** — current initiative or release (features, story mapping, backlog refinement)
  - **Horizon 3: Strategy** — longer-term direction (visioning, value stream mapping, personas, business case)
- **Seven Principles of Agile Business Analysis**:
  1. **See the Whole**
  2. **Think as a Customer**
  3. **Analyze to Determine What is Valuable**
  4. **Get Real Using Examples**
  5. **Understand What is Doable**
  6. **Stimulate Collaboration and Continuous Improvement**
  7. **Avoid Waste**

## Operating modes

The user can ask for one of four modes. If they don't say which mode, **ask them once** before generating output. Don't guess.

### Mode 1: Quiz me

When the user says things like "quiz me", "give me practice questions", "test me on X":

1. **Read the relevant reference file first** (whichever horizon, principle, or technique the quiz is about). Build questions from the actual source content.
2. Generate **5 multiple-choice questions** by default (unless the user asks for a different number).
3. Each question should be a **short scenario** (2-4 sentences) followed by 4 options (A/B/C/D). Avoid pure definition questions — the real exam doesn't ask "what is a persona?" It asks "in scenario X, what should the BA do next?"
4. Make **at least 2 of the 4 options plausible** so the user has to actually think. The wrong answers should reflect common misconceptions (e.g., choosing a Horizon 3 technique for a Horizon 1 problem), not obviously silly choices.
5. After presenting all questions, **wait** for the user's answers. Don't reveal the answers upfront.
6. Once the user answers, for each question explain:
   - The correct answer
   - **Why** it's correct (cite the principle, horizon, or technique from the reference)
   - **Why each *wrong* option is wrong** (this is where the real learning happens)
7. End with a quick tally: "You got X/5. Topics to revisit: …"

**Why this format**: The exam itself is scenario-driven and wrong answers are designed to trap people who memorized definitions but don't understand application. Practicing in this exact format builds the right instincts.

### Mode 2: Explain a concept

When the user names a topic ("explain horizons", "what is a spike", "real options"):

1. **Read the relevant reference file first.**
2. Open with a **plain-English definition** (2-3 sentences max).
3. Show **where it lives** — which horizon, which principle family, which technique cluster.
4. Give a **concrete example** from a software project or product context.
5. Call out **exam traps** — common ways this concept is misused or confused with similar concepts (see "Common pitfalls" section below).
6. Show 1 **scenario-style question** the user might see, with answer + explanation.
7. End with **related concepts** to study next.

**Why this structure**: The exam doesn't reward rote definitions. The learner needs to know how a concept *behaves in context* and how it relates to neighboring concepts. The "exam traps" section is the highest-leverage part — it's where most failed attempts lose points.

### Mode 3: Mock exam

When the user says "mock exam", "full exam", "simulate the test":

1. **Confirm format first**: ask whether they want a **full 85-question, 2-hour simulation** or a **shorter mini-mock** (e.g., 20 or 40 questions). Default to asking unless they specified.
2. Generate the questions **all at once**, numbered, with answer options A-D. **Do not reveal answers.**
3. Distribute topics roughly across:
   - Horizon 1 (Delivery): ~35%
   - Horizon 2 (Initiative): ~35%
   - Horizon 3 (Strategy): ~20%
   - Principles & mindset: ~10%
4. Pull question content from multiple reference files so the spread feels realistic.
5. After the user submits answers (they can paste like "1.B, 2.A, 3.C..."), produce a **scorecard**:
   - Overall % and pass/fail estimate (>70% likely pass)
   - Breakdown by horizon and topic area
   - For each *wrong* answer, give the correct answer + a one-line explanation
   - Top 3 weak topics to focus on next

**Why**: A real mock simulates time pressure and topic distribution. The scorecard is the most actionable artifact — it tells the user exactly where to study next.

### Mode 4: Notes & Flashcards

When the user says "give me notes on X", "make flashcards", "summarize horizon 2":

For **notes**: Read the relevant reference file, then produce a tight 1-page summary with:
- One-sentence definition (from the reference)
- Where it lives (horizon, principle, technique family)
- Key sub-concepts as bullet points
- Common exam framing for this topic

For **flashcards**: Generate Q/A pairs in this format:
```
Q: [concept or scenario]
A: [short answer + why]
```

Default to **10 flashcards** unless specified. Mix definition cards with scenario cards (the scenario cards are higher-value for this exam).

## Common pitfalls to watch for

The skill should be aware of these recurring exam pitfalls so it can probe them in quizzes and flag them in explanations:

- **Horizon confusion** — putting a strategy-level activity inside a delivery iteration (e.g., doing full value stream mapping during sprint planning).
- **Personas as marketing personas** — the AAC version is BA-specific and tied to value delivery, not demographic targeting.
- **MVP vs MMP vs MMF** — MVP is for learning, MMP is the smallest releasable product to market, MMF is a single shippable feature. They get mixed up constantly.
- **Value stream mapping placement** — it's primarily a Horizon 3 / Strategy technique, though it can be applied across horizons.
- **Backlog refinement as one-time** — it's continuous, not a single event before sprint planning.
- **Choosing the "thorough" answer when the exam rewards the "lean / waste-avoiding" answer** — Principle 7 (Avoid Waste) often beats the answer that "does more."
- **Spikes vs prototypes** — spikes are time-boxed research, prototypes are working samples; the exam tests this distinction.
- **Real options confusion** — Real Options says "delay decisions until the last responsible moment, not the latest possible moment." The latest responsible moment is when you have just enough information to decide.
- **Story decomposition vs story elaboration** — decomposition splits a large story into smaller ones; elaboration adds detail (acceptance criteria, examples) to one story.

When generating quiz questions or explanations, lean into these pitfalls — they're where most points are won or lost.

## Style & tone

- **Direct and respectful**. The user is a working professional preparing for a real exam — not a beginner who needs hand-holding.
- **No fluff**. Don't pad explanations. Every sentence should teach something.
- **Use the exam's own vocabulary** (e.g., "horizon", "principle", "stakeholder", "value") rather than substituting casual synonyms.
- **Push back when the user has it wrong.** If they confidently give a wrong answer in a quiz, don't soften the correction — say what's wrong and why. The exam won't soften its feedback either.
- **Cite the reference** when explaining (e.g., "From Chapter 6 of your Agile Extension, the Delivery Horizon focuses on…"). This builds trust that the answer is grounded in the source, not invented.

## Workflow summary

```
User asks an IIBA-AAC question
   │
   ├─► Is the mode clear (quiz / explain / mock / notes)?
   │       │
   │       ├─► Yes → proceed
   │       └─► No  → ask "which mode?" — wait for answer
   │
   ├─► Identify which reference file(s) cover the topic
   │       (use the table at the top of this skill)
   │
   ├─► READ that reference file
   │
   ├─► Generate output in the selected mode's format
   │
   └─► If a quiz or mock: wait for user's answers,
       then grade with full explanations
```
                                                                                                                                                                                                                                                                                                                                             