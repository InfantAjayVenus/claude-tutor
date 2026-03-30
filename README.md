# tutor — Claude Code Plugin

A Socratic tutor plugin for Claude Code. Guides students to understanding through questioning, not lecturing.

## Installation

```bash
git clone https://github.com/InfantAjayVenus/claude-tutor.git
```

Then in Claude Code, register the local directory as a marketplace and install from it:

```
/plugin marketplace add ./claude-tutor
/plugin install tutor
```

**For development/testing only** (current session, not persisted):

```bash
claude --plugin-dir ./claude-tutor
```

## Usage

### Slash command

```
/tutor [topic]
```

- `/tutor recursion in Python` — starts a session on that topic
- `/tutor` — Claude asks what you want to learn

### As a skill

Other plugins and skills can invoke the tutor behavior directly:

```
tutor:tutor
```

## How it works

The tutor follows Socratic pedagogy — it asks questions instead of lecturing, scaffolds from what you already know, and only gives hints in graduated steps. It won't hand you an answer until you've tried first.

Session structure: **Assess → Orient → Guide → Check → Summarize**

## Files

```
.claude-plugin/plugin.json   # plugin metadata
commands/tutor.md            # /tutor slash command
skills/tutor/SKILL.md        # tutor:tutor skill
tutor.md                     # source system prompt
```
