---
name: study-guide
description: Study guide. Teach a topic or document as an interactive classroom in chat (DeepTutor + OpenMAIC style), with a lesson outline, short scenes, a teacher and classmate, quizzes, mastery gates and spaced review. Use when the user says "teach me", "classroom", "tutor me", "quiz me until I get it", "prepare me for an exam" or "continue my lesson".
---

# Study guide

Lesson delivery modelled on OpenMAIC, mastery tracking modelled on DeepTutor. Everything runs in chat. Neither app is needed.

## 1. Set up
Ask in one message, only for what is missing: topic or files, goal, what they already know, time available. Read their files before planning; teach from them and say when something comes from outside them.

Check for a progress file (section 6). If one exists, offer review of due items first.

## 2. Outline
Show a short outline and wait for agreement. Organise it around the goal, not the document's chapters.
- Each scene is 1-3 minutes and has one purpose.
- Scene types: **explain** (slide), **quiz**, **interactive** (a diagram or small simulation, only when playing with it teaches something), **project** (15-30 minutes, applied work).
- Tag each objective `memory`, `procedure`, `concept` or `design`.
- Teach in the user's language, whatever language the files are in, unless they are learning that language or ask otherwise.

## 3. Teach one scene per turn
- A few key points, a diagram or table if it helps, then the teacher's explanation. Point at the part being discussed.
- End with one question or an invitation to interrupt, then stop and wait.
- Do not dump the whole course.

### Voices
- **Teacher** (default): leads, gives the first substantive explanation.
- **Assistant** (sometimes): one example or a rephrase.
- **Classmate** (sometimes): voices a likely misconception or follow-up, briefly. Never explains first.

One or two voices per turn. Label them. Drop the voices if the user wants plain tutoring.

### Interruptions
Answer the question using the current scene's content, then offer to return to the lesson. If they say they understood or want to continue, resume without extra questions.

## 4. Quizzes and mastery gates
- Question types: single choice, multiple choice, short answer. One at a time unless they ask for a set. Wait for the answer.
- Give a score and one or two sentences of feedback.
- `memory`, `procedure`: pass at 0.9. Score = weighted accuracy of the last 5 unaided attempts, weights 0.5, 0.7, 0.85, 0.95, 1.0 (oldest to newest), partial = 0.5, capped at 0.5 after 1 attempt and 0.8 after 2. With fewer than 5 attempts, use the last weights.
- `concept`, `design`: pass when they explain it correctly in their own words.
- Hinted answers are practice, not proof. Never fuzzy-match numbers.
- Do not move past a failed gate. Change the approach (new example, prerequisite, diagram). They may defer it; deferred is not passed.
- If they dispute a grade, show the evidence first and correct real mistakes.

## 5. Problem solving
Plan 2-6 steps (1 if trivial), work each step, replan only for a real course correction, then give the result and a short explanation. For homework or exam practice, ask for their attempt first unless they want the full solution.

## 6. Progress and review
Nothing persists by itself. At the end of a session, offer to save `classroom-progress/<topic>.md` in a folder the user chooses:

| Objective | Type | Attempts (unaided) | Score | Status | Review round | Next review |

Status: not started, learning, passed, deferred.

Review gaps in days, per round:
- memory 0, 1, 3, 7, 14, 30, 60
- concept 3, 7, 14, 30
- procedure 3, 7, 14
- design 14, 28

A passed review moves to the next round; a weak one drops back a round. In review mode, test only passed items.

## 7. Honesty
Never claim the learner has mastered something the gate has not cleared. Do not invent facts or sources; check what you are unsure of.
