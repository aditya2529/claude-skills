---
name: slash-commands-reference
description: >-
  Plain-English cheat-sheet of all ~42 Claude slash commands (both built-in
  commands and installed skills), grouped by purpose, each with a one-line
  description and a simple example. Use this skill whenever the user asks what
  slash commands or skills are available, which command or skill to use for a
  given task, how a specific /command works, requests a "command list", "cheat
  sheet", or "what can you do", or seems unsure which built-in capability fits
  what they are trying to do — even when they do not name a command explicitly.
  Especially useful for a non-technical user discovering or recalling the right
  command.
---

# Slash Commands Reference

A quick, plain-English directory of Claude's slash commands. The goal is to help
someone — often non-technical — find or recall the right command fast.

## How to use this skill

When this skill triggers, answer like a helpful guide, not a manual:

1. **Match the user's need to a command.** If they describe a task ("I need to
   write up a feature idea"), name the command (`/write-spec`), say in one plain
   sentence what it does, and give the tiny example. Do not dump the whole list
   unless they asked for the full list.
2. **If they asked for "all commands" or a "cheat sheet,"** show the relevant
   category tables below (or all six), kept compact.
3. **If they are new / overwhelmed,** point them to the **Start here** set first
   and reassure them they do not need to learn all of them.
4. **Always include a copy-paste example** — for a beginner, seeing the exact
   thing to type is worth more than a paragraph of explanation.

Why this matters: the person using this is usually trying to *discover* a
capability they half-remember exists. Speed and a concrete example beat
completeness.

## Start here (the high-value few)

For someone new, these cover the majority of everyday work:

- `/docx`, `/pptx`, `/xlsx` — make Word docs, slide decks, spreadsheets
- `/write-spec` — turn a rough idea into a clear product spec
- `/competitive-brief` — size up competitors
- `/stakeholder-update` — write a progress update for a boss or client
- `/deep-research` — thorough, fact-checked research with sources

Everything else is worth learning only when a real task calls for it.

---

## 1. Documents & Files

| Command | What it does (plain English) | Example |
|---|---|---|
| `/docx` *(anthropic-skills:docx)* | Create or edit Word documents (letters, reports, guides). | `/docx make a one-page invoice` |
| `/pptx` *(anthropic-skills:pptx)* | Create or edit PowerPoint slide decks. | `/pptx turn these 5 points into slides` |
| `/xlsx` *(anthropic-skills:xlsx)* | Create or edit Excel spreadsheets and clean up messy data. | `/xlsx put this data in a table with totals` |
| `/pdf` *(anthropic-skills:pdf)* | Read, create, merge, split, or fill PDF files. | `/pdf merge these three PDFs into one` |

## 2. Product & Strategy

| Command | What it does (plain English) | Example |
|---|---|---|
| `/write-spec` *(product-management:write-spec)* | Turn a rough idea into a clear product spec (PRD). | `/write-spec a forgot-password feature` |
| `/competitive-brief` *(product-management:competitive-brief)* | Compare competitors and make a cheat-sheet. | `/competitive-brief Zomato vs Swiggy` |
| `/metrics-review` *(product-management:metrics-review)* | Turn raw numbers into a simple scorecard with insights. | `/metrics-review last month's signups` |
| `/roadmap-update` *(product-management:roadmap-update)* | Build or update a Now / Next / Later plan. | `/roadmap-update add dark mode to the plan` |
| `/sprint-planning` *(product-management:sprint-planning)* | Decide what a team will do in the next 1–2 weeks. | `/sprint-planning plan next week for 3 people` |
| `/stakeholder-update` *(product-management:stakeholder-update)* | Write a progress update for a boss or client. | `/stakeholder-update weekly note for my manager` |
| `/synthesize-research` *(product-management:synthesize-research)* | Turn messy notes or feedback into clear themes. | `/synthesize-research summarize these 10 replies` |
| `/brainstorm` *(product-management:brainstorm)* | A smart thinking-partner to explore ideas. | `/brainstorm names for my new app` |
| `/product-brainstorming` *(product-management:product-brainstorming)* | Like brainstorm, but pokes holes in product ideas. | `/product-brainstorming stress-test my idea` |

## 3. Research

| Command | What it does (plain English) | Example |
|---|---|---|
| `/deep-research` | Deep, fact-checked web research with sources listed. | `/deep-research best free accounting tools` |

## 4. Building Software

*For when you write code (Phase 2 onward). Skim now, return later.*

| Command | What it does (plain English) | Example |
|---|---|---|
| `/architecture` *(engineering:architecture)* | Choose between two tech options and record WHY. | `/architecture SQLite or Postgres?` |
| `/system-design` *(engineering:system-design)* | Plan how the pieces of an app fit together. | `/system-design design a simple to-do app` |
| `/code-review` *(engineering:code-review)* | Check code for bugs and safety problems. | `/code-review check this function` |
| `/code-review` *(built-in, quick)* | Quick version: reviews the changes you just made. | `/code-review review my latest edits` |
| `/debug` *(engineering:debug)* | Find and fix an error, step by step. | `/debug why is this value undefined?` |
| `/testing-strategy` *(engineering:testing-strategy)* | Plan what tests your software needs. | `/testing-strategy how do I test login?` |
| `/documentation` *(engineering:documentation)* | Write READMEs, guides, and technical docs. | `/documentation write a README for my app` |
| `/tech-debt` *(engineering:tech-debt)* | Find messy code worth cleaning up, and rank it. | `/tech-debt what should I fix first?` |
| `/deploy-checklist` *(engineering:deploy-checklist)* | A safety checklist before you release. | `/deploy-checklist am I ready to go live?` |
| `/incident-response` *(engineering:incident-response)* | Help when something breaks live, plus a post-mortem. | `/incident-response the website is down` |
| `/standup` *(engineering:standup)* | Write your daily team update from recent work. | `/standup make my standup for today` |
| `/security-review` *(built-in)* | Check your changes for security holes. | `/security-review is this safe to ship?` |
| `/verify` *(built-in)* | Actually run the app to confirm a change works. | `/verify check that my fix works` |
| `/run` *(built-in)* | Start your app so you can see it working. | `/run start my app` |
| `/init` *(built-in)* | Create a project guide so Claude understands your code. | `/init set up project notes` |
| `/review` *(built-in)* | Review a pull request (a proposed code change). | `/review this pull request` |
| `/simplify` *(built-in)* | Tidy and simplify code (cleanup, not bug-hunting). | `/simplify make this code shorter` |
| `/claude-api` *(built-in)* | Help build apps that use Claude's API. | `/claude-api add Claude to my Python script` |

## 5. Setup & Power-User Tools

| Command | What it does (plain English) | Example |
|---|---|---|
| `/update-config` *(built-in)* | Change Claude's settings and permissions. | `/update-config always allow git commands` |
| `/keybindings-help` *(built-in)* | Customize keyboard shortcuts. | `/keybindings-help change the submit key` |
| `/fewer-permission-prompts` *(built-in)* | Reduce repeated allow-prompts for safe actions. | `/fewer-permission-prompts fewer prompts please` |
| `/loop` *(built-in)* | Repeat a task on a timer. | `/loop every 5 min check the build` |
| `/schedule` *(built-in)* | Schedule a task to run later or regularly. | `/schedule run this report every Monday 9am` |
| `/skill-creator` *(anthropic-skills:skill-creator)* | Build your OWN slash command. | `/skill-creator make a status-email command` |
| `/consolidate-memory` *(anthropic-skills:consolidate-memory)* | Tidy up what Claude remembers about you. | `/consolidate-memory clean up my saved notes` |
| `/setup-cowork` *(anthropic-skills:setup-cowork)* | Guided first-time setup (connect tools, helpers). | `/setup-cowork help me get started` |

## ⭐ 6. Your Own Skills (custom-built by you)

*Skills the user created themselves — their personal toolkit. These are relevant, not niche.*

| Command | What it does (plain English) | Example |
|---|---|---|
| `/iiba-aac-prep` *(anthropic-skills:iiba-aac-prep)* | Study tutor for the IIBA agile BA (IIBA-AAC) certification exam. | `/iiba-aac-prep quiz me` |
| `/iim-class-summarizer` *(anthropic-skills:iim-class-summarizer)* | Turn an MBA / IIM class recording into study notes. | `/iim-class-summarizer summarize this lecture` |
| `/slash-commands-reference` *(this skill)* | This very cheat-sheet — auto-answers "which command does X?". | `which command writes a spec?` |

---

## Notes

- The exact set of available commands can vary by environment and which plugins
  are installed. If a user names a command not in this list, treat this as a
  guide rather than an exhaustive contract, and help them anyway.
- A polished Word version of this cheat-sheet also exists for the user at:
  `D:\Projects\Claude Reference\Claude_Slash_Commands_Guide.docx`
- Best advice for a beginner: learn one command at a time, on real work — not by
  memorizing the list.
