---
name: prompt-expander
description: Expand a short idea into a detailed 500-1000 word prompt shaped by saved prompt preferences, review it with the user, then hand it to a fresh agent. Use when asked to expand, improve or flesh out a prompt.
---

# Prompt Expander

Turn a short idea for any kind of task into a detailed prompt of 500–1,000 words. The prompt follows the user's saved preferences, and the user reviews it before anything runs. Then a fresh agent that has never seen the original idea carries it out. After every run, update the preferences file so the next prompt fits the user better.

## Why it works this way

When a prompt is short, the model running it has to guess the scope, format, quality bar and edge cases, and those guesses tend to be bland. A long, specific prompt removes the guessing. Using a fresh agent is what tests whether the prompt really stands on its own: the agent sees only what you wrote, so anything you leave out is missing for it. Write every prompt as if you're briefing a capable contractor who knows nothing about the user or this conversation.

The preferences file is how the skill gets better over time. Each run teaches it something, such as what the user changed during review, what they liked and what they asked for again. Writing that down every time means the user doesn't have to repeat themselves.

## Step 1: Load the preferences file

Where the file lives depends on the environment. Use the first option that's available:

1. **Memory tools present** (`memory_read`, `memory_write`, `memory_str_replace` or similar): the file is `/topics/prompt-preferences.md`.
2. **A persistent filesystem** (such as Claude Code): `~/.claude/prompt-preferences.md`.
3. **Neither**: there's nothing persistent to write to. Say so in one line at the end of the run, then offer the updated preferences as text the user can keep and paste back next time.

Read the file. If it doesn't exist yet, carry on with the defaults in this skill and create it in Step 6. Treat its contents as the user's standing taste, such as tone, length, structure, sections to always include and things to avoid. When it conflicts with the current request, the current request wins.

## Step 2: Understand the idea

Read the short prompt and work out the following:

- **Task type.** It might be code, writing, research, data analysis, design or visual work, study or learning, planning, creative work, or a mix. The type decides which extra sections the prompt needs (see the table in Step 3).
- **Deliverable and destination.** What should come back (files, a document, an answer, a plan), who it's for, and where it will be used.
- **Context the agent will need.** This includes file paths, decisions made earlier in the conversation, and anything the user has shared about themselves or their setup that actually changes the work, such as their tools, level of experience or audience. Leave out personal details that don't change the result, and never pass along secrets such as passwords, keys or tokens.

Don't stop to ask questions by default. The review in Step 4 is where the user corrects you, so make reasonable assumptions and write them into the prompt where they're easy to spot.

## Step 3: Write the expanded prompt

Aim for **500–1,000 words** unless the preferences file says otherwise. The length should come from substance, meaning concrete requirements, ideas, edge cases and a clear finish line, not from padding or repetition. Under about 500 words usually means something is underspecified. Over about 1,000 usually means there's repetition to cut.

**Core structure.** Use it for every task, and let saved preferences reorder or rename it:

1. **Role and goal.** Who the agent is acting as, and what success looks like, in two or three sentences.
2. **Background.** Everything the agent needs to know and couldn't guess.
3. **Requirements.** Make them specific and checkable, and turn vague words into concrete ones. For example, "fast" becomes "responds in under 200 ms", "short" becomes "about 300 words", and "professional" becomes "plain, confident, no jargon, no exclamation marks".
4. **Ideas to explore.** This is where you add value. Suggest angles, features or approaches the user didn't mention but would probably like, and label them clearly as optional so they aren't treated as hard requirements.
5. **Constraints and things to avoid.** Scope limits, style limits, and the known pitfalls of this kind of task.
6. **Deliverable and format.** Exactly what to return: which files, where to save them, and the structure and length of any write-up.
7. **Definition of done.** A short checklist the agent checks itself against before it finishes.
8. **Assumptions made.** The agent can't ask anyone, so list the decisions you made on the user's behalf.

**Extra sections by task type.** Add the ones that apply and fold them into the structure above:

| Task type | Also specify |
|---|---|
| Code | Language and version, platform, dependencies allowed, project layout, testing, error handling, how to run it |
| Writing | Audience, purpose, tone and voice, length, structure, reading level, what the reader should do or feel afterwards |
| Research | The question to answer, scope, how recent sources must be, source quality, how to cite, how to handle conflicting evidence |
| Data or analysis | Inputs and their shape, the questions to answer, methods, how to check results, charts or tables wanted |
| Design or visual | Medium and dimensions, style and mood, colour and type direction, what it must show, accessibility |
| Study or learning | The learner's current level, the goal (exam, understanding, a skill), format (notes, questions, flashcards), depth |
| Planning | Timeline, resources, priorities, risks, the decisions the plan has to make |
| Creative | Form, length, tone, fixed elements, where the agent has creative freedom |

Write in the second person, addressed to the agent ("You are…", "Write…"). Don't invent facts about the user. If something isn't known, list it as an assumption. Keep any wording from the original idea that sounds deliberate.

## Step 4: Review with the user

Show the expanded prompt in a code block, together with a rough word count, so the user can read and copy it. Below it, point out in a line or two the assumptions most worth checking, and ask whether to send it as it is or change anything.

Then **wait**, and don't hand off until the user gives the go-ahead ("send it", "go", "looks good").

- If they ask for changes, revise and show the prompt again, repeating until they approve. After a big change, show the whole prompt. After a small one, the changed part is enough, but always hand off the full revised prompt.
- Keep track of what they changed, because Step 6 records it.
- If the user says up front to skip review this time ("just send it"), hand off immediately. If they say they never want the review, record that preference and skip the review from then on.

## Step 5: Hand off to a fresh agent

- Use the subagent tool (called Agent or Task, depending on the environment) with a general-purpose agent type. **Don't use a fork** or any mode that inherits this conversation, because that defeats the point of a fresh agent.
- Pass the approved prompt word for word as the agent's task. Add no notes about the original idea or this conversation.
- Wait for the result (run it in the foreground if there's an option), because the next step needs it.

If no subagent tool is available, say so in one line and offer two options. The user can paste the prompt into a new chat, which gives a truly fresh agent. Or you can run it here, with the caveat that you have already seen the original idea.

## Step 6: Pass on the result and update the preferences file (every run)

Pass on the agent's result. Send any files the agent produced, and summarise what came back rather than pasting a long transcript. Ask one short question about whether anything in the way the prompt was written should change next time.

Then **update the preferences file, every time**, including runs where the user made no changes. A run with no edits still tells you what worked. Read the file first and edit it in place.

**What to write:**

- **Style preferences.** Anything the user said or changed about how prompts are written, whether during review or afterwards. Examples: "too long", "always include a testing section", "less formal", "put ideas first", "I like stretch goals". Record each one in the user's own words, and don't broaden it into a wider rule of your own. If a new preference replaces an old one, edit that line instead of adding a contradicting one.
- **Run log.** One line per run with the date, task type, word count, and what the user changed (or "approved as is"). Keep the 10 most recent lines. When the log grows past that, fold the oldest lines into a one-line summary of patterns, for example "usually trims the Ideas section on writing tasks".

**What not to write:** details of the task itself ("the essay is about rivers"), anything sensitive about the user (health, finances, beliefs, relationships and similar), and secrets or credentials.

After writing the file, carry on without announcing it. Only mention it if the write failed, or in case 3 of Step 1, where there is nowhere persistent to save.

**Template for creating the file the first time:**

```
---
name: prompt-preferences
description: How the user likes expanded prompts written (length, tone, structure, sections) plus a short log of recent runs
sources: [chat]
aliases: [prompt style, prompt expander preferences]
---

## Style preferences
- [stated] <preference, in the user's words>

## Recent runs
- <YYYY-MM-DD> — <task type>, ~<N> words — <what the user changed, or "approved as is">
```

The front-matter block is there for memory systems that expect it. If the environment uses a plain file, it does no harm.

## Examples

**Code.** "make a CLI tool that renames photos by date taken." The expanded prompt specifies the language and how to read EXIF data, dry-run and undo modes, handling of photos with no EXIF date and of name collisions, tests on sample files and a README. Optional ideas include grouping into folders by month and a progress bar. Assumptions might include "Assumed Python 3.11+, JPEG and HEIC only."

**Writing.** "email to my landlord about the broken heating." The prompt specifies the audience and the relationship, a tone that is firm but polite, a length of about 150 words, the facts to include (when it broke, the impact, previous contact), a clear request with a deadline and a subject line. Optional ideas include mentioning a follow-up date and offering access times. Assumptions might include "Assumed this is the first written complaint."

**Study.** "help me revise photosynthesis." The prompt specifies the learner's level, the exam focus, a format of summary notes followed by 10 exam-style questions with mark-scheme answers, common misconceptions to address and a one-page limit for the notes. Optional ideas include a diagram description and memory hooks.

Each full prompt runs to 500–1,000 words. The user reviews it and says "send it", and the agent receives only that prompt.
