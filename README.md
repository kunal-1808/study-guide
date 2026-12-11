# study-guide

A Claude skill that teaches a topic or document as an interactive classroom in chat. It runs entirely in the chat, with no app needed.

It combines two ideas:

- **Lesson delivery** modelled on OpenMAIC: a lesson outline, short scenes, a teacher and a classmate, and quizzes.
- **Mastery tracking** modelled on DeepTutor: gates that must be passed before moving on, plus spaced review.

## Use it

Say any of these in chat:

- "teach me ..."
- "classroom"
- "tutor me"
- "quiz me until I get it"
- "prepare me for an exam"
- "continue my lesson"

Share the topic or your files. The skill reads them first, then asks only for what is missing: goal, what you already know, and time available.

## How a session works

1. **Set up.** Reads your files and checks for saved progress.
2. **Outline.** Shows a short outline organised around your goal. Waits for your agreement.
3. **Teach one scene per turn.** Each scene is 1 to 3 minutes and has one purpose: explain, quiz, interactive, or project. It ends with a question and waits for your answer.
4. **Quizzes and mastery gates.** Memory and procedure items pass at a weighted score of 0.9. Concept and design items pass when you explain them correctly in your own words.
5. **Progress and review.** Offers to save `classroom-progress/<topic>.md`. Review intervals are in days, per objective type:
   - memory: 0, 1, 3, 7, 14, 30, 60
   - concept: 3, 7, 14, 30
   - procedure: 3, 7, 14
   - design: 14, 28

## Files

- `SKILL.md`: the skill instructions Claude follows.
- `README.md`: this file.

## Install

Copy the folder to your Claude skills directory, for example `C:\Users\<you>\.claude\skills\study-guide`.
