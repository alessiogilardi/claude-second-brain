# Design — `second-brain:read`, a skill front for the reader subagent

- **Date:** 2026-09-04
- **Status:** Approved, pending implementation plan
- **Scope:** plugin runtime (`skills/`, `agents/`), bootstrap payload
  (`claude-md-block.md`), this repo's own Second Brain

## Context

Consulting `docs/second-brain/` is today driven by a bespoke prose mandate
inside the injected `CLAUDE.md` block:

> ### Before Non-Trivial Work (MANDATORY)
> Before any analysis, code review, planning, or implementation, delegate to
> the `second-brain:second-brain-reader` subagent […]

Seven always-on lines, in a block that is injected into every session of
every consuming project. It is the only lifecycle phase in that block treated
as hand-written policy: `update` and `adr` are already expressed as skills
with explicit triggers.

Nothing is broken — the delegation works. The problems are structural:

1. **Asymmetry.** Three of four lifecycle phases are skills; reading is prose.
2. **Always-on cost.** The policy sits in the context of every consuming
   project's every session, whether or not reading is about to happen.
3. **No manual entry point.** There is no way to ask the Second Brain a
   question by name; the user must hope the model delegates on its own.
4. **No written protocol.** How to formulate a question for the reader, how
   to handle `Not found in docs`, what to do when a `> Placeholder` marker is
   reported — none of it is documented anywhere. Each caller improvises.

## Decision

Add a fourth skill, `second-brain:read`, that *fronts* the existing
`second-brain-reader` agent, and slim the `CLAUDE.md` block accordingly.

The skill does **not** read the docs. Its body dispatches the subagent and
encodes the query protocol. Context isolation — the reason reading was a
subagent in the first place — is preserved unchanged.

### What this buys, and what it does not

**Does not buy:** invocation reliability. A skill description is a line in a
long list; the `CLAUDE.md` block is verbatim context every turn. Moving the
obligation from the block to a description would *weaken* it. That is why the
one load-bearing sentence stays in the block (see §3).

**Buys:** block uniformity, always-on context savings in consumers, a manual
`/second-brain:read` entry point, and a home for the query protocol.

### Non-goals

- Deterministic enforcement via a hook. Rejected: a hook cannot distinguish
  trivial from non-trivial work, so it is either noisy or useless.
- Removing or replacing the reader agent.
- Changing what the reader agent does, its tools, model, or output format.

## Design

### 1. The skill

`skills/read/SKILL.md`, invoked as `second-brain:read`.

No file under `commands/` is needed: that directory holds thin `!bash`
runners (`bootstrap.md`, `refresh.md`), while a plugin skill is already
invocable by name as `/second-brain:read`. Adding a command would duplicate
the entry point.

No `references/` subdirectory: the whole procedure is needed on every run,
and `layout.md` is explicit that anything always needed belongs in
`SKILL.md`. The directory name is kebab-case and does not repeat the plugin
namespace, per `patterns.md`.

The name `read` names the action the skill exists to *intercept*. That is a
hazard, and it is handled in the body's first line rather than by renaming:
the opening statement under the title must be that this skill does not read
the docs — it delegates. This is the single most likely failure mode of the
design (the model invokes the skill, then reads the files itself anyway), so
it gets the most prominent position in the file, not a mid-procedure mention.

#### Required content of `SKILL.md`

1. **The anti-shortcut rule, first.** Never `Read`/`Grep` on
   `docs/second-brain/*.md`. Always dispatch `second-brain:second-brain-reader`.
2. **Applicability.** Applies before analysis, code review, planning,
   implementation, refactors. Skipped for pure formatting, questions about
   the conversation itself, and — explicitly — for a question already put to
   the reader earlier in the same session. Re-dispatching for an answer
   already in context is waste, not diligence.
3. **How to formulate the query.** One dispatch carrying several numbered
   questions rather than several dispatches; name the topic area so the
   reader can pick files from the `README.md` navigation table; ask for
   verbatim quotes with `path:line`.
4. **How to consume the reply.** The reader returns
   `Answer / Evidence / Gaps / Flags`:
   - `Not found in docs` — a gap. Do not fill it by inference. Proceed,
     state the assumption, and treat it as a candidate for
     `second-brain:update` at the end of the work.
   - A reported `> Placeholder` marker — stop; the project was never
     onboarded. Run `second-brain:onboard` instead.
   - A contradiction in `Flags` — surface it to the user. The skill does not
     silently pick a winner; neither does the reader.
5. **Handoff.** Point at `second-brain:update` and `second-brain:adr` for
   what happens after the work, mirroring how those two point at each other.

### 2. The agent description

The `description:` in `agents/second-brain-reader.md` is strengthened to
carry the obligation and to name the skill. The current wording is soft
("typically before designing or implementing a change"); it becomes mandatory
in tone, and adds that the agent is the engine behind `second-brain:read`.

This creates **two entry points onto one engine**, deliberately. Whichever
surface the model notices first — the skill in the skills list, or the agent
in the agent-types list — leads to the same subagent. A model that dispatches
the agent directly, bypassing the skill, lands exactly on today's behaviour:
no regression, only a missed protocol.

### 3. The `CLAUDE.md` block

In `bootstrap/payload/claude-md-block.md`, the `### Before Non-Trivial Work
(MANDATORY)` section is deleted and its trigger folded into `### Triggers`,
which gains a before/after shape:

```
### Triggers (IMMEDIATE ACTION REQUIRED)
**Before** any analysis, code review, planning or implementation, run
`skill: "second-brain:read"` — it queries `docs/second-brain/` through the
read-only reader subagent. Never read `docs/second-brain/*.md` yourself.

**After** schema changes, structural refactors, new recurring patterns or
conventions, testing-strategy changes — or a
`[SECOND BRAIN SYSTEM] COMMIT REJECTED` error — run
`skill: "second-brain:update"`.
```

Seven lines become three. The `adr` paragraph, the `> Placeholder`
exception, and the entire `### Strict Commit Rule` section are untouched.

`Never read docs/second-brain/*.md yourself` **stays in the block** rather
than moving into the skill body. It is the one sentence that must be
always-on: without it, a model that does not invoke the skill has nothing
holding it back from reading the files directly — and with the skill named
`read`, that failure is more likely, not less. The rationale that was in the
deleted section ("skipping this means acting on stale assumptions") moves
into the skill body, where it is read only when relevant.

### 4. Dogfooding

This repo's own root `CLAUDE.md` carries the same block and must be updated
identically. It is marker-delimited and refreshable, so the mechanical path
is `bootstrap.sh --refresh-system` against this repo — not a hand-edit.

### 5. Version

`.claude-plugin/plugin.json`: `1.2.0` → `1.3.0`. Minor: a new
backward-compatible capability. `.github/workflows/plugin-version.yml` fails
the PR without it, since `skills/`, `agents/` and `bootstrap/` all change.

### 6. The ADR

Numbered `0011` on current evidence, but the number is assigned by
`second-brain:adr` at authoring time, not fixed here.

Required, and not merely as ceremony: **there is today no ADR about the
reader agent at all**. Its existence is recorded inside ADR 0003 (hybrid
distribution) as one component among several, so *why reading is delegated to
a context-isolated subagent* has never been written down. ADR 0011 records
that, plus this decision and the alternatives rejected along the way:

- Keep the prose mandate (status quo — asymmetric, always-on).
- Strengthen only the agent description and delete the paragraph (same
  context saving, zero new surface, but no manual entry point and no
  protocol).
- Deterministic hook enforcement (strongest, but cannot judge triviality).

Consequences to record: two entry points onto one engine; one indirection
hop; the skill's name conflicts with the action it intercepts; the always-on
guard sentence retained in the block by design.

Authored through `second-brain:adr`, which owns numbering and the Status
lifecycle. Never hand-written.

### 7. Second Brain updates in this repo

Not optional — the docs make claims that this change falsifies:

- `architecture.md` quotes the "Before Non-Trivial Work" instruction
  verbatim when describing the reader agent's mandatory use.
- `patterns.md` states "skills split by lifecycle phase" over three phases.
- `layout.md` enumerates the skill directories.

Routed through `second-brain:update`, never hand-edited — the pre-commit
check is syntactic and cannot tell a real update from a dummy one.

## Compatibility and propagation

Consumers receive the new block by running `/second-brain:refresh`. A
consumer who never refreshes keeps the old block, which points at an agent
that still exists and still works: **no breakage**. That is what makes this a
minor rather than a major bump.

## Verification

Per `testing.md`, skill behaviour is acceptance-only (it needs a live
interactive session) and is not scriptable. Split accordingly:

**Deterministic (scriptable, run by hand against a scratch `git init`):**

- `bootstrap.sh --refresh-system` rewrites the marker-delimited `CLAUDE.md`
  block to the new text.
- `docs/second-brain/`, `.second-brain.conf`, and user prose outside the
  markers survive the refresh untouched.
- A fresh `bootstrap.sh` writes the new block on first install.
- CI: `plugin-version.yml` fails without the bump, passes with `1.3.0`.

**Acceptance (interactive session, by hand):**

- `/second-brain:read "why was X decided"` dispatches the subagent and
  returns its quoted answer.
- The skill body's anti-shortcut rule holds: no direct `Read` on
  `docs/second-brain/*.md` during a run.

## Files touched

| File | Action |
|---|---|
| `skills/read/SKILL.md` | new |
| `README.md` | skill count (`three` → `four`) and file tree |
| `agents/second-brain-reader.md` | `description:` strengthened |
| `bootstrap/payload/claude-md-block.md` | `Triggers` rewritten, `Before Non-Trivial Work` deleted |
| `CLAUDE.md` (this repo) | same block, via `--refresh-system` |
| `.claude-plugin/plugin.json` | `1.3.0` |
| `docs/second-brain/adr/0011-*.md` | new, via `second-brain:adr` |
| `docs/second-brain/{architecture,layout,patterns}.md` | via `second-brain:update` |
