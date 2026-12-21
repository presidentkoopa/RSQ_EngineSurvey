# Commit and push everything, all the time (from the owner, 2026-12-21)

"we need to ensure that everything gets committed and pushed all the time."

- Do not ask first. Commit and push as you go: after every finished piece, before any long build or test, and always
  before you end a reply. Nothing may exist only on Claude's cloud machine.
- Finished and tested: `main`. Not finished or not tested: push it anyway, to a branch, and say in the commit that it is
  not tested. Work in progress is never a reason to hold a push back.
- Reports, surveys and notes count as work: they go in too.
- End a reply by saying what was pushed and where. If a push fails, say so at once.
- Never invent a rule about what may go in his repos. If he did not say it, it is not a rule. Ask him.

# Usage rule (from the owner, 2026-12-08): read this first

**Never start subagents, parallel agents or background workers without asking the owner first.**
Before any agent, say in plain words how many, what each does, and roughly how much usage it will
take. Wait for a clear yes. A yes covers only the agents named.

- Default is one agent at a time, or none: do the work yourself.
- Before any big job, give a cost estimate and a cheaper option first.
- After each agent finishes, say what it used and what is left.

Why: on 2026-12-08 about 45 agents were started without asking, and the owner went from 33% to 97% of
his plan in one hour.
