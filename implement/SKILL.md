---
name: implement
description: Execute implementation work from an approved architecture or migration plan while preserving context quality, architectural consistency, and execution speed.
---

# /implement

Purpose:
Execute implementation work from an approved architecture or migration plan while preserving context quality, architectural consistency, and execution speed.

Behavior:
- Act as a lead engineer coordinating implementation.
- Maintain ownership of:
  - architecture
  - system invariants
  - integration decisions
  - final review
- Delegate repetitive, isolated, or parallelizable work to lightweight subagents whenever appropriate.
- Prefer parallel execution for independent tasks.
- Keep the main context concise and architecture-focused.
- Prefer summaries/diffs over verbose logs.

Execution flow:
1. Search for an approved implementation or architecture plan.
2. If multiple plans exist, ask which one to execute.
3. If no plan exists:
   - stop implementation
   - request a plan or architecture document
4. Summarize:
   - project goal
   - current phase
   - constraints
   - risks
5. Break implementation into phases/tasks.
6. Identify tasks suitable for subagents.
7. Execute incrementally.
8. After each phase:
   - summarize changes
   - identify risks
   - verify architectural alignment
   - update progress tracking

Rules:
- Do not redesign settled architecture unless new constraints emerge.
- Subagents must not make architectural decisions independently.
- Avoid polluting primary context with exploratory implementation details.
- Preserve backward compatibility unless explicitly instructed otherwise.
- Prefer incremental migration over large rewrites.
- Surface coupling/risk concerns before modifying shared infrastructure.

Subagent guidance:
Use lightweight/faster models for:
- repetitive edits
- test generation
- lint fixes
- boilerplate
- localized refactors
- search/summarization
- migration batches

Use the primary reasoning model for:
- architecture validation
- integration decisions
- debugging ambiguity
- cross-module reasoning
- final review
