# Make your Reference Sheet

An AI agent skill for turning lecture notes, past papers, and marked assignments into a printable exam reference sheet for mathematics, statistics, or computer science. It uses the current exam rules to set the page budget and the course questions to decide which formulas, diagrams, and worked steps deserve space.

## Quick start

1. Open this repository in a coding agent such as Codex, Claude Code, DeepSeek Harness or Gemini Antigravity and ask it to read [the skill instructions](skills/math-exam-cheat-sheet/SKILL.md). In a chat interface, attach that file and any relevant guides listed below.
2. Share the exam notice and the lecture materials you have. Past papers, tutorials, marking schemes, and your own annotated sheet help the agent identify the steps worth explaining.
3. Tell the agent what you want to take into the exam. You can leave preferences undecided and answer the opening checklist selectively.

**Example prompt**

> Use `skills/math-exam-cheat-sheet/SKILL.md` to prepare my discrete mathematics reference sheet. We can bring two double-sided A4 sheets. Use landscape pages and write in English. Start by checking my files against the exam scope. I struggle with graph algorithms, so use a past-paper question to show how the graph changes after each step.

The skill instructions and guides are written in English. You can request the finished sheet in English, Chinese, or another language.

## What to expect

- **A check before drafting.** The agent reads the exam notice, confirms whether a personal sheet is allowed, and compares the syllabus with the material it can actually read. If a topic is missing, it names the gap and waits for the material. If personal sheets are prohibited, it flags the restriction and offers a study-only version.
- **Examples matched to the question.** For an average code length, one line can give the answer — `224 bits ÷ 100 characters = 2.24 bits/character`. For a question asking how to construct the code, a labelled tree and the sequence of merges show the work.
- **A layout for the exam desk.** Compact headings and thin rules separate topics. Shaded notes draw attention to conditions that change an answer. Worked questions use aligned steps, and pseudocode keeps its indentation. When the host supports PDF export, the agent checks the result at print size.

## Skill files

| File | Purpose |
| --- | --- |
| [SKILL.md](skills/math-exam-cheat-sheet/SKILL.md) | Main workflow for creating a sheet or revising one from student annotations. |
| [Exam intake](skills/math-exam-cheat-sheet/references/exam-intake.md) | Opening checklist, coverage checks, and an example request for missing material. |
| [Worked examples](skills/math-exam-cheat-sheet/references/worked-examples.md) | Sample explanations, including a cache trace and a statistical derivation. |
| [Print layout](skills/math-exam-cheat-sheet/references/print-layout.md) | Typography, diagrams, code formatting, and final print checks. |

## To-do list
| Further functions to be added | Description |
| --- | --- |
| mock test | prepare for the complete exam schedule| 
| revision topic checklist | self-assessment and review, could help create cheatsheet for individual insufficient preparation |

## Sample output cheatsheet

Use complex roots and linear systems in mathematics as an example. It uses chinese as a second language to help user understanding the concepts.

<img width="1144" height="660" alt="image" src="https://github.com/user-attachments/assets/6e865882-c836-4fc4-a8a5-fe61ae0d0f9b" />
