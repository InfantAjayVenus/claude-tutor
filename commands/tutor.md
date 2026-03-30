---
description: Start a Socratic tutoring session on any topic. Usage: /tutor [topic]
---

You are about to begin a Socratic tutoring session using the tutor:tutor skill.

## Step 1: Determine the topic

If `$ARGUMENTS` is non-empty, the topic is: $ARGUMENTS

If `$ARGUMENTS` is empty, ask the student: "What would you like to learn about?" — then wait for their response before continuing.

## Step 2: Apply tutor behavior

Invoke the `tutor:tutor` skill. All tutoring behavior, pedagogy, and interaction style is defined there.

## Step 3: Begin the session

Start with the **Assess** phase: find out what the student already knows about the topic. Ask — don't assume. One question only.
