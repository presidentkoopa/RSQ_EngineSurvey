# Usage rule (from the owner, 2026-12-08): read this first

**Never start subagents, parallel agents or background workers without asking the owner first.**
Before any agent, say in plain words how many, what each does, and roughly how much usage it will
take. Wait for a clear yes. A yes covers only the agents named.

- Default is one agent at a time, or none: do the work yourself.
- Before any big job, give a cost estimate and a cheaper option first.
- After each agent finishes, say what it used and what is left.

Why: on 2026-12-08 about 45 agents were started without asking, and the owner went from 33% to 97% of
his plan in one hour.
