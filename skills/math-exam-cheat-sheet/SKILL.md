---
name: math-exam-cheat-sheet
description: Create or revise a printable mathematics, statistics, or computer science exam reference sheet. Check the exam rules and source coverage, then choose formulas, diagrams, pseudocode, and worked examples based on the questions students need to answer. Use student annotations to improve an existing cheat sheet.
---

# Math and Computer Science Exam Reference Sheets

Start from the exam question. A student using the sheet should be able to recognize the method, write the first line of a solution, and work through the step where they usually get stuck. Preserve course terminology and notation. For an English-medium course, use English for questions, answers, and working. When useful, add a short Chinese gloss beside a difficult expression. Honor an explicit language preference, including English only.

## Start a new exam

1. Read the exam notice, visible attachments, and accessible course files identified by the user. Compare each topic in scope with the contents of readable materials. Report which topics have teaching material, which appear only as headings, and which are missing. File names and lecture numbers are clues.
2. State what is already confirmed. Offer one short checklist for the remaining information. Ask about scope and exclusions, open- or closed-book format, permission to bring a personal sheet, paper size, number of sheets and usable sides, and printing or handwriting rules. Invite the student to share priorities, difficult topics, practice materials, orientation, and language. They can answer selectively. See the [exam intake guide](references/exam-intake.md).
3. Check permission before preparing an exam-room copy. A closed-book exam may allow a reference sheet. If personal sheets are prohibited, tell the student directly. If they choose a revision copy, mark it **For pre-exam study only**. If permission is unknown, ask for the rule or confirm a study-only purpose.
4. If the scope is unknown, ask for it. When teaching material for an in-scope topic is missing, name the gap and request the lecture or equivalent notes. Wait for the upload, then check it before drafting or laying out the sheet. When the student has requested production and scope, coverage, purpose, and necessary rules are clear, begin. Optional practice and undecided style preferences can remain open. For a revision, reuse established answers and check only what the change affects.

## Choose topics and allocate space

1. Review the exam notice, revision outline, lectures, tutorials, assignments and solutions, midterms, past papers, and any formula sheet supplied in the exam. Read questions embedded in diagrams and scans. Compare question wording, marking steps, and methods that recur across sources. Track sources in working notes. Print lecture numbers, filenames, page references, or question credits only when requested.
2. For each topic, identify what an answer must contain. The student may need to give a counterexample, prove a claim, compute a quantity with units, write code, draw a structure, or trace an algorithm. Connect their questions and annotations to those tasks. Give a recurring difficult step room for a worked example. A familiar formula may fit on a single line. Use instructor guidance and assessed questions to judge exam emphasis.
3. Choose representative course problems and retain the conditions that determine each answer. Combine questions solved by the same method. Include a small variation when changing a quantifier, boundary, representation, or opponent's choice changes the conclusion. Check any numbers you adapt or invent. If worked examples occupy separate pages, use the same topic order as the summary.
4. Apply confirmed exam rules. Respect staged requests such as reviewing materials first or waiting for annotated pages. Identify missing question pages or unreadable notes if they limit a conclusion.

## Choose the explanation

Ask what the student must write, calculate, or draw next. Show the reason for that action beside the step. Use this approach from the first draft, even without an annotated sample.

| What the student needs to see | What to put on the sheet |
| --- | --- |
| What a quantity means or how a condition becomes a calculation | Define the symbol and units where they appear. Show the substitution. Give the reason where an inequality reverses or a new assumption enters. |
| Which objects connect, which path is available, or who makes a choice | Draw a small diagram with directions, levels, and decisions labeled on it. Use the same input when comparing methods. |
| What changes during one round | Use two diagrams with the same layout or a short trace table. Highlight the change. Give ordering, tie-breaking, running totals, and stopping conditions at the steps that use them. |
| How to turn a condition into a proof or program | Give explicit branches, pseudocode, a proof outline, or steps with reasons. Walk a small input or a boundary case through the difficult transition. |
| How to interpret a long sentence in the exam language | Keep the exam term and place a formula, picture, or brief gloss beside it. For example, connect “same remainder modulo n” to “n divides the difference.” |

A recognition question may need one definition. A proof needs the reason for the next line. A requested trace should be complete enough to reproduce in order.

**When the student supplies annotations**, compare marked pages with the original. View scans as pages so sketches and arrows are visible. Highlighted headings may help with navigation. A circled quantifier, threshold, unit, or update often identifies a decision. An arrow between two lines may identify missing reasoning. Confirm the interpretation against the student's explanation and course materials. Keep course-specific problems with the course and carry transferable presentation preferences into future sheets.

## Write worked examples

Use topic names as headings. Introduce the concept and conditions needed for the question. Label **Question** and **Answer**, or use their equivalents in the selected language. Give each numbered step one action. Align the numbers and indent continuation lines to the start of the step text.

- **Formulas and statistical inference.** Identify the target and notation. Give the tail convention, rate or scale parameterization, and denominator of an average where each is used. Typeset fractions, powers, radicals, and summation limits clearly. When two calculations produce the same result, use the same input to show what each counts.
- **Theorems, proofs, and bounds.** Work backward from the claim to the conditions needed. For an extremum, prove the bound and exhibit a case that attains it. To refute a universal statement, give a counterexample satisfying the hypotheses. Show where the induction hypothesis or construction enters the proof. Make quantifiers and necessary or sufficient conditions explicit.
- **Code, data structures, and algorithms.** Give the input, expected output, and state to track. Use pseudocode for initialization, choice, update, termination, and return. Expand tie-breaking, tuple comparison, and recursive returns when those operations hide an important decision. Derive running time from iteration counts, recursion depth, data structures, and stated cost assumptions.
- **Systems and execution.** Identify the entities, where state lives, and which event changes it. Show events, states, and visible results side by side for a small input. Draw directions and roles for interactions. Compare mechanisms on a case where the choice affects the answer. Put units in table headers.

Use the [worked examples](references/worked-examples.md) to judge how much explanation a step needs. Choose the actual problems from the student's course.

## Lay out and check the sheet

Keep the main title compact. Separate topics with thin rules. Mark key conditions or conclusions with light shading and a left border. Use upright prose, bold emphasis, and monospaced code with real indentation and restrained syntax colors. Place diagrams and traces beside the steps they explain.

Consult the [print layout guide](references/print-layout.md) when arranging the pages and checking the export. Verify size, orientation, and number of sides. Read the formulas at print size and solve one representative problem from the sheet. In a chat-only environment, provide a copyable layout and identify the format delivered.
