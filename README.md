# prompt-expander

A Claude skill that turns a short idea into a detailed 500–1,000 word prompt. You review the prompt, then a fresh agent carries it out. The skill learns how you like your prompts and gets better each time you use it.

## How it works

1. **You give a short idea**, for example "make a CLI tool that renames photos by date taken".
2. **Claude expands it** into a full prompt with a goal, background, requirements, optional ideas, constraints, the deliverable, a "done" checklist and any assumptions it made. The sections adapt to the kind of task: code, writing, research, data, design, study, planning or creative work.
3. **You review it.** Ask for changes or say "send it".
4. **A fresh agent runs it.** That agent sees only the prompt, never your original idea.
5. **Your preferences are saved.** After every run, the skill updates a preferences file with your style feedback and a short log of recent runs.

## Install

**Claude Code**

```bash
git clone https://github.com/markart25/prompt-expander ~/.claude/skills/prompt-expander
```

**Claude app**

Download `SKILL.md` and add it as a custom skill wherever you manage skills in Claude.

**Other AI tools**

Paste `SKILL.md` into the chat and ask the AI to follow it. Some features may not work, depending on what the tool supports.

## Usage

Ask Claude to expand, improve or flesh out a prompt:

```
expand this prompt: write a guide to setting up a home server
```

Say "just send it" to skip the review for one prompt.

## Where preferences are stored

Preferences go in the first of these that's available:

- Claude's memory, at `/topics/prompt-preferences.md`
- `~/.claude/prompt-preferences.md` on a filesystem, such as in Claude Code
- If neither is available, Claude gives you the preferences as text to paste back next time.

The skill never saves sensitive personal details or credentials.
