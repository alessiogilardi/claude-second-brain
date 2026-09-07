---
name: read
description: >
  Answers a question from this project's "Second Brain" documentation
  (docs/second-brain/: architecture.md, database.md, patterns.md,
  glossary.md, layout.md, testing.md, adr/) by dispatching the read-only
  second-brain:second-brain-reader subagent — this skill never reads those
  files itself. Trigger it BEFORE any analysis, code review, planning,
  refactor or implementation, to recover existing conventions, past
  architectural decisions and their rationale, domain terms, folder layout,
  or testing strategy; and whenever the user asks what the docs say ("what
  pattern do we use for X", "why was Y decided", "what does term Z mean",
  "where does new code for W belong", "what's our testing approach for V").
  Do NOT use it to write or change documentation: second-brain:update owns
  the state documents, second-brain:adr owns docs/second-brain/adr/, and
  second-brain:onboard populates a doc set that still carries
  `> Placeholder` markers.
---

# Read the Second Brain

**This skill does not read the Second Brain. It delegates.**

While running it, never open `docs/second-brain/*.md` with `Read`, `Grep` or
`Glob`. The docs are consulted through a read-only subagent that returns a
short quoted answer instead of the files themselves. That indirection is the
entire point: it keeps six documents and a growing ADR directory out of this
session's context, and it is why a direct read is a regression, not a
shortcut — even when it looks faster.

Skipping the lookup altogether is worse than either: it means acting on stale
assumptions about architecture that has already been decided, and discovering
the conflict at review time.

## When this applies

Before analysis, code review, planning, refactors and implementation — any
work where a prior convention or decision could change what you build.

Skip it for:

- Pure formatting, renames, or typo fixes.
- Questions about this conversation rather than about the project.
- **A question already answered by the reader earlier in this session.** The
  answer is still in context. Re-dispatching for it is waste, not diligence.

## How to ask

Dispatch the subagent with the Agent tool:

- `subagent_type`: `second-brain:second-brain-reader` — the namespaced form,
  always. The bare `second-brain-reader` errors with "Agent type not found",
  and a mistyped dispatch degrades to the calling model instead of the
  agent's cheap `model: haiku`.
- Send **one dispatch carrying several numbered questions**, not one dispatch
  per question. The reader opens `docs/second-brain/README.md` and picks
  files from its navigation table on every run; N dispatches pay that cost N
  times.
- Name the topic area ("the ingestion pipeline", "the hooks"), so the reader
  can map the question onto a file.
- Ask for verbatim quotes with `path:line`. Do not accept a paraphrase as
  evidence.

Example dispatch prompt:

    I need context before changing the export pipeline. Answer from
    docs/second-brain/ only, quoting verbatim with path:line:

    1. What pattern do we use for streaming large result sets?
    2. Is there an ADR about the export format? Number, title, decision.
    3. Where does a new exporter belong in the folder layout?
    4. What's the testing approach for pipeline code?

## How to consume the reply

The reader returns exactly four sections: `Answer`, `Evidence`, `Gaps`,
`Flags`. Handle them as follows.

| Reply | What to do |
|---|---|
| A quoted answer | Use it. Cite the `path:line` when the decision it drives is not obvious. |
| `Not found in docs` in `Gaps` | A gap, not a licence to infer. Proceed, state the assumption out loud, and treat the gap as a candidate for `second-brain:update` once the work lands. |
| A `> Placeholder` marker reported | **Stop.** This project was never onboarded, so the docs are template text. Run `second-brain:onboard` instead of continuing. |
| A contradiction in `Flags` | Surface both quoted passages to the user. Neither the reader nor this skill picks a winner — that is a judgment call for the user. |

Never fill a gap with general knowledge and present it as project context.
If the docs do not say it, the project has not decided it.

## After the work

This skill is the read phase. When the work itself changes reality, hand off:

- `second-brain:update` — schema changes, structural refactors, new recurring
  patterns, testing-strategy changes.
- `second-brain:adr` — a decision with real alternatives and trade-offs.

A change often needs both.
