---
name: iim-class-summarizer
description: Summarize YouTube class recordings (from a pasted transcript or transcript file) into structured study notes for an IIM MBA program. Produces a polished Word document organized around concepts, frameworks, case discussions, and managerial takeaways. Use this skill whenever the user provides a class transcript, lecture transcript, YouTube class recording text, IIM session notes, or asks for "class notes", "lecture summary", "session summary", or "study notes" from a recording — even if they don't explicitly say "IIM" or "MBA". Trigger especially when the user mentions a course name (finance, marketing, OB, strategy, operations, etc.) alongside a transcript or recording.
---

# IIM Class Summarizer

This skill turns a raw class recording transcript into clean, study-ready notes saved as a Word document. It is tuned for the kind of class taught in an Indian Institute of Management (IIM) MBA program — concept-heavy, framework-driven, and case-method oriented — but it works for any MBA-style lecture.

## When to use

Use this skill when the user provides a transcript (pasted text, .txt, .md, .vtt, .srt, or similar) of a class recording and wants structured notes. The user may not say "IIM" explicitly — if they say "summarize this lecture", "make notes from this class recording", or upload a transcript file, that's enough.

If the user provides a YouTube **link** instead of a transcript, tell them this skill works from transcripts; ask them to paste the transcript or upload a transcript file (YouTube's "Show transcript" → copy-paste works fine).

## Inputs

- A class recording transcript. May be:
  - Pasted text in the chat
  - A file in the uploads folder (.txt, .md, .vtt, .srt, .docx)
  - Auto-generated YouTube captions (often noisy — no timestamps required, but the skill should tolerate them and Indian-English speech-to-text quirks)

If anything important is missing (course name, session topic), ask the user for **just those** before producing the doc — don't ask a long battery of questions.

## What to ask before writing

Keep this short. Ask only the things you can't infer from the transcript:

1. **Course name** (e.g., "Corporate Finance", "Marketing Management", "Organizational Behaviour") — sometimes the professor says it; if so, skip.
2. **Session number or topic** — same: infer if possible, otherwise ask.

Don't ask about length, tone, structure, or template — use the default below.

## Output format

Always produce a **Word document** (.docx) using the `docx` skill. The filename should be:

`IIM_<CourseShortCode>_Session<NN>_<TopicSlug>.docx`

Example: `IIM_CorpFin_Session04_CapitalStructure.docx`

If the user hasn't given a session number, omit `Session<NN>` and just use course + topic.

### Document structure

Use this exact section order. Skip a section only if the transcript truly has nothing for it — don't pad.

1. **Title block** (top of page 1)
   - Course name
   - Session topic
   - Professor (if mentioned)
   - Date (if mentioned; otherwise omit — don't guess)

2. **Snapshot** (3–5 bullets)
   - The shortest possible answer to "what was this class about?"
   - One sentence per bullet. Punchy.

3. **Key concepts & definitions**
   - Each concept as a short heading, then a 1–3 sentence definition in the speaker's framing.
   - If the professor used a specific phrasing that's worth preserving ("think of NPV as the price you'd pay today for tomorrow's cash"), keep it as a short quote.

4. **Frameworks & models**
   - Name the framework, list its components, explain when to use it.
   - If the framework is visual (a 2x2, a process diagram, a curve), describe the axes/steps clearly enough that the reader can redraw it from memory.
   - If the professor sketched a diagram on the board and the transcript hints at it (e.g., "as you can see on the board…"), flag that the visual is referenced but not captured, so the student knows to fill it in.

5. **Case discussion** (only if a case was discussed)
   - Case name and protagonist
   - The decision/problem at the heart of the case
   - Key facts the class focused on
   - Arguments made by different sides (the case method is dialectical — capture the disagreement, not just the conclusion)
   - Where the discussion landed, and any unresolved tension

6. **Worked examples & numerical illustrations** (only if relevant)
   - For finance/ops/stats sessions especially. Show the setup, the calculation, and the punchline.
   - Use a table if it's a comparison.

7. **Managerial takeaways**
   - 4–7 bullets, written as practical implications: "When pricing a new product, …", "Before approving a capex proposal, …"
   - These should be the things a working manager would actually do differently after this class.

8. **Likely exam / quiz points**
   - 3–5 bullets covering what the professor emphasized, repeated, or flagged with "this is important". Often the speaker telegraphs these.

9. **Open questions & further reading**
   - Anything the professor said "we'll come back to this" or "go read X".
   - Genuine ambiguities you noticed while summarizing (worth surfacing — the student can ask in the next class).

10. **Glossary** (only if 5+ jargon terms appeared)
    - One-line definitions, alphabetized.

## Style guide

- **Write for a busy MBA student revising the night before an exam.** Dense, scannable, no filler.
- Use the professor's voice where it adds flavor — short quoted phrases (≤15 words) are great. Don't fabricate quotes.
- Prefer concrete over abstract. If the professor said "like when Reliance entered telecom", keep the example; it's the hook the student will remember.
- Numbers, percentages, and named entities are sacred — copy them exactly.
- Avoid "the professor said" / "the speaker mentioned" framing in the body. Just state the idea. The reader knows it's from class.
- No emoji. No marketing fluff. No "in conclusion" wrap-ups.

## Handling messy transcripts

Auto-generated YouTube captions for Indian-English lectures often have:

- Missing punctuation and run-on sentences
- Mistranscribed proper nouns (especially Indian company names, professor names, Sanskrit/Hindi terms)
- Cut-off words at chunk boundaries
- Filler ("uh", "you know", "actually") and tangents
- Numbers spelled phonetically ("twenty five lakh") that the listener probably wrote on a slide as "25 lakh"

Strategy:

- **Reconstruct meaning, don't quote verbatim.** A transcript is a noisy record of what was said; your job is to recover the lesson, not preserve the noise.
- If a name is clearly mistranscribed and you can infer the correct spelling from context, fix it silently. If you genuinely can't tell, write `[unclear]` rather than guessing.
- Strip filler aggressively when summarizing.
- If two sections of the transcript contradict each other (the speaker corrected themselves later), trust the later version.

## Length

Aim for notes that are **shorter than the transcript by ~5–10x**. A 90-minute class typically yields 3–6 pages of notes. Don't pad to look thorough; don't truncate to look terse.

## Workflow

1. Read the transcript (the file in uploads, or the pasted text).
2. If course name or topic isn't obvious, ask the user — briefly.
3. Read the `docx` skill's SKILL.md to learn the Word-document creation pattern.
4. Build the .docx in the outputs folder using the structure above.
5. Share the file with a `computer://` link and a 1–2 sentence note on what's inside.

## Examples of triggering phrases

These should activate the skill:

- "Here's the transcript from today's marketing class, can you make notes?"
- "Summarize this lecture for me" (with a transcript attached)
- "I have a YouTube recording transcript for my finance session, need study notes"
- "Make me study notes from this" (with a class transcript pasted)
- "Class summary please" + transcript

These should NOT activate the skill:

- "Summarize this article" (not a class)
- "Make me a presentation about marketing" (no transcript, not class notes)
- "Summarize this meeting" (use a meeting-notes skill if available)
