---
name: enhance-prompt
argument-hint: <task>
description: "Enhance the user's prompt with reframe and sharpen, confirm the result once, then do the work. Use when the user invokes /enhance-prompt or $enhance-prompt."
disable-model-invocation: true
---

# Enhance prompt

Turn the user's task into a better prompt, then do the work from that prompt.

1. **Reframe.** Read and apply the [reframe skill](../reframe/SKILL.md) to the
   task. Start from the user's files, code, and words, as that skill says.
2. **Sharpen.** Read and apply the [sharpen skill](../sharpen/SKILL.md) to the
   reframed description from step 1, not the original wording.
3. **Confirm once.** Show the final prompt, then the choices sharpen left for the
   user, one line each: **Choice** - your recommendation and why. Wait for one
   confirmation. Corrections change only the affected parts of the prompt.
4. **Work.** Treat the confirmed prompt as the task. If a matching skill exists,
   such as issue-planning or orchestrate-implementation, follow it with that
   prompt.
