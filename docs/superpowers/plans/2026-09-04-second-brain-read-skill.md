# `second-brain:read` Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a fourth lifecycle skill, `second-brain:read`, that fronts the existing `second-brain-reader` subagent, and slim the injected `CLAUDE.md` block from a seven-line prose mandate to a three-line trigger.

**Architecture:** The skill is a *dispatcher*, not a reader — its body spawns the read-only subagent and encodes the query protocol, so context isolation is unchanged. The agent's own description is strengthened in parallel, producing two entry points onto one engine: whichever surface the model notices first, it lands on the same subagent. The `CLAUDE.md` block keeps exactly one always-on sentence (the anti-shortcut guard) and delegates the rest of the policy to the lazily-loaded skill body.

**Tech Stack:** Markdown with YAML frontmatter (Claude Code plugin skills/agents), bash (`bootstrap/bootstrap.sh`), no build step, no test framework.

**Spec:** `docs/superpowers/specs/2026-09-04-second-brain-read-skill-design.md`

## Global Constraints

- **Namespaced `subagent_type`.** Always `second-brain:second-brain-reader`, never the bare `second-brain-reader`. Confirmed empirically in `patterns.md:44-56`: the bare form errors with "Agent type not found" and the delegation silently falls through to the calling model instead of the agent's `model: haiku`. This applies to prose *and* to any example in the skill body.
- **No plugin name in the skill directory.** `skills/read/`, not `skills/second-brain-read/` — Claude Code already namespaces it as `second-brain:read` (`patterns.md:38-42`).
- **English only.** All docs, comments, and skill prose, regardless of conversation language.
- **LF line endings.** `.gitattributes` pins them; never introduce CRLF.
- **`plugin.json` version bump is mandatory.** `1.2.0` → `1.3.0` (minor: new backward-compatible capability). `.github/workflows/plugin-version.yml` fails the PR without it, because `skills/`, `agents/` and `bootstrap/` all change.
- **`SB_GATE=push` in this repo.** The gate is branch-wide at push time, not per-commit, so intermediate commits need not touch `docs/second-brain/`. The branch as a whole must, before push — Tasks 4 and 5 satisfy it.
- **Never hand-edit `docs/second-brain/*.md`.** The pre-commit check is syntactic and cannot tell a real update from a dummy one. Route through `second-brain:update` and `second-brain:adr`.
- **Never hand-edit the `CLAUDE.md` block between its markers.** `bootstrap.sh --refresh-system` is the only writer.

---

### Task 1: The `read` skill (and its README entry)

**Files:**
- Create: `skills/read/SKILL.md`
- Modify: `README.md:5` (skill count), `README.md:36-37` (file tree)
- **Do not create:** `commands/read.md`. That directory holds thin `!bash` runners (`bootstrap.md`, `refresh.md`); a plugin skill is already invocable by name as `/second-brain:read`, so a command file would duplicate the entry point.
- Test: none automated — this repo has no test framework (`docs/second-brain/testing.md`). Verification is the inspection commands below.

**Interfaces:**
- Consumes: the existing agent `second-brain:second-brain-reader` and its fixed output contract (`Answer` / `Evidence` / `Gaps` / `Flags`), defined in `agents/second-brain-reader.md:80-102`. This task does not change it.
- Produces: the skill name `second-brain:read`, referenced verbatim by Task 2 (agent description), Task 3 (`CLAUDE.md` block), Task 4 (ADR) and Task 5 (Second Brain docs).

- [ ] **Step 1: Create `skills/read/SKILL.md` with this exact content**

```markdown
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
```

- [ ] **Step 2: Verify the frontmatter parses and the namespaced form is used**

Run:
```bash
head -3 skills/read/SKILL.md
grep -c 'second-brain:second-brain-reader' skills/read/SKILL.md
grep -n 'second-brain-reader' skills/read/SKILL.md
```
Expected: the first line is `---` and the second is `name: read`; the namespaced count is `2` (the description, and the `subagent_type` bullet under "How to ask"). The third command lists three lines total — the two above plus the sentence that *names* the bare form in order to warn against it. Read them: every instruction to dispatch must show `second-brain:second-brain-reader`, and the only bare `second-brain-reader` must be the warning itself.

- [ ] **Step 3: Verify no `references/` directory was created**

Run: `ls skills/read/`
Expected: exactly `SKILL.md`. Per `layout.md:54-60`, anything a run always needs belongs in `SKILL.md`; this skill's whole procedure is always needed, so a `references/` directory here would be wrong.

- [ ] **Step 4: Update `README.md:5`**

Change `via three skills, a git \`pre-commit\` hook, and a CI backstop.` to `via four skills, a git \`pre-commit\` hook, and a CI backstop.`

- [ ] **Step 5: Update the `README.md` file tree**

In the `skills/` block, change the `onboard` line's connector from `└──` to `├──` and append a `read` line after it:

```text
│   ├── adr/SKILL.md                 # second-brain:adr     -- owns docs/second-brain/adr/ (numbering, proposal mode)
│   ├── onboard/SKILL.md             # second-brain:onboard -- bootstraps docs/second-brain/ from placeholders (once)
│   └── read/SKILL.md                # second-brain:read    -- fronts the reader subagent; never reads the docs itself
```

- [ ] **Step 6: Verify the tree is still well-formed**

Run: `sed -n '/^├── skills\//,/^├── agents\//p' README.md`
Expected: exactly one `└──` inside the `skills/` block, on the `read/SKILL.md` line.

- [ ] **Step 7: Commit**

```bash
git add skills/read/SKILL.md README.md
git commit -m "✨ Add the second-brain:read skill fronting the reader agent"
```

Use the `commit-moji` skill for the message if available; the gitmoji prefix above matches this repo's history (`✨` for a new capability).

---

### Task 2: Strengthen the reader agent's description

**Files:**
- Modify: `agents/second-brain-reader.md:3-15` (the `description:` block only)

**Interfaces:**
- Consumes: the skill name `second-brain:read` from Task 1.
- Produces: nothing new. The agent's `name`, `tools`, `model`, `effort`, `color` and its entire body are unchanged — only the description text moves.

**Why this task exists:** the description is the agent's own always-on trigger surface, listed to the model alongside the skills. Today it is soft ("*typically* before designing or implementing a change"). Strengthening it means a model that notices the agent before the skill still gets the obligation — it just misses the query protocol. That is the "two entry points, one engine" property from the spec; without this task the design has a hole where the block's mandate used to be.

- [ ] **Step 1: Replace the `description:` block**

Replace lines 3-15 of `agents/second-brain-reader.md` (from `description: >` up to and including the line ending `...external/web documentation.`) with:

```yaml
description: >
  Read-only retrieval specialist for this project's "Second Brain" docs
  (docs/second-brain/architecture.md, database.md, patterns.md, glossary.md,
  layout.md, testing.md, docs/second-brain/adr/), and the engine behind the
  second-brain:read skill. This is the mandatory way to consult those docs:
  dispatch it — never read the files yourself — before any analysis, code
  review, planning, refactor or implementation, whenever you need existing
  conventions, past architectural decisions and their rationale, domain
  terms, folder layout, or testing strategy. Prefer invoking
  second-brain:read, which adds the query protocol; dispatching this agent
  directly is correct too. Use for: "what pattern do we use for X", "why was
  Y decided", "what does term Z mean", "where does new code for W belong",
  "what's our testing approach for V". Do NOT use for: reading or reviewing
  source code, code review, updating/writing docs (use the
  second-brain:update, second-brain:adr or second-brain:onboard skill for
  that), or fetching external/web documentation.
```

- [ ] **Step 2: Verify the frontmatter is intact**

Run:
```bash
sed -n '1,25p' agents/second-brain-reader.md
```
Expected: `---`, `name: second-brain-reader`, the new `description:` block, then `tools: Read, Glob, Grep`, `model: haiku`, `effort: low`, `color: cyan`, `---`, then `# Role`. Nothing between `---` and `# Role` other than those keys.

- [ ] **Step 3: Verify the body was not touched**

Run: `git diff --stat agents/second-brain-reader.md`
Expected: the changed-line count is confined to the description; `git diff agents/second-brain-reader.md` shows no hunk at or below `# Role`.

- [ ] **Step 4: Commit**

```bash
git add agents/second-brain-reader.md
git commit -m "📝 Make the reader agent's description carry the obligation"
```

---

### Task 3: Rewrite the `CLAUDE.md` block, refresh this repo, bump the version

**Files:**
- Modify: `bootstrap/payload/claude-md-block.md:8-30`
- Modify: `.claude-plugin/plugin.json:3` (`version`)
- Modify: `CLAUDE.md` (this repo's copy — **written by the script, never by hand**)

**Interfaces:**
- Consumes: the skill name `second-brain:read` from Task 1.
- Produces: the block text that every consuming project receives via `/second-brain:refresh`.

**Why no change to `bootstrap.sh`:** the script reads the block from `$PAYLOAD/claude-md-block.md` at both create time (`bootstrap.sh:424`, `cat "$PAYLOAD/claude-md-block.md"`) and refresh time (`bootstrap.sh:526`, the `awk` marker splice). Editing the payload file is sufficient and complete.

- [ ] **Step 1: Replace the `Before Non-Trivial Work` and `Triggers` sections**

In `bootstrap/payload/claude-md-block.md`, replace lines 8-29 — that is, the whole `### Before Non-Trivial Work (MANDATORY)` section *and* the whole `### Triggers` section through the `> Placeholder` exception, stopping just before the blank line that precedes `### Strict Commit Rule` — with exactly this:

```markdown
### Triggers (IMMEDIATE ACTION REQUIRED)
**Before** any analysis, code review, planning or implementation, run
`skill: "second-brain:read"` — it queries `docs/second-brain/` through the
read-only reader subagent. Never read `docs/second-brain/*.md` yourself.

**After** schema changes, structural refactors, new recurring patterns or
conventions, testing-strategy changes — or a
`[SECOND BRAIN SYSTEM] COMMIT REJECTED` error — run
`skill: "second-brain:update"`.

Run `skill: "second-brain:adr"` when the fact is a **decision** with real
alternatives and trade-offs — it owns `docs/second-brain/adr/` (numbering,
proposal mode, superseding). A change often needs both skills.

**Exception:** IF `docs/second-brain/*.md` contains `> Placeholder —`, run
`second-brain:onboard` instead.
```

Leave the `<!-- BEGIN ... -->` marker, the `## Skill: Second Brain` header, the `@docs/second-brain/README.md` import, the whole `### Strict Commit Rule` section and the `<!-- END ... -->` marker byte-identical.

- [ ] **Step 2: Verify the block shrank and kept its guard**

Run:
```bash
grep -c '' bootstrap/payload/claude-md-block.md
grep -n 'Never read `docs/second-brain/\*\.md` yourself' bootstrap/payload/claude-md-block.md
grep -c 'Before Non-Trivial Work' bootstrap/payload/claude-md-block.md
grep -n 'BEGIN SECOND BRAIN SYSTEM\|END SECOND BRAIN SYSTEM\|Strict Commit Rule' bootstrap/payload/claude-md-block.md
```
Expected: the line count is exactly `38` (was `44`: 22 lines replaced by 16); the guard sentence is found; the `Before Non-Trivial Work` count is `0`; both markers and the `Strict Commit Rule` heading are still present.

- [ ] **Step 3: Bump the plugin version**

In `.claude-plugin/plugin.json`, change `"version": "1.2.0"` to `"version": "1.3.0"`.

Run: `grep '"version"' .claude-plugin/plugin.json`
Expected: `  "version": "1.3.0",`

- [ ] **Step 4: Verify refresh against a scratch repo *before* touching this repo**

```bash
scratch="$(mktemp -d)/sb-refresh"
mkdir -p "$scratch" && cd "$scratch" && git init -q .
printf '# My Project\n\nMy own prose that must survive.\n' > CLAUDE.md
bash "$OLDPWD/bootstrap/bootstrap.sh" .
grep -c 'second-brain:read' CLAUDE.md
grep -c 'My own prose that must survive' CLAUDE.md
```
Expected: `bootstrap.sh` reports `[CREATE] CLAUDE.md block appended`; the first count is ≥ 1 (the new block landed); the second is `1` (pre-existing prose untouched).

- [ ] **Step 5: Verify `--refresh-system` splices the new block over an old one**

Still in the scratch repo:
```bash
printf '\n\nTrailing prose after the block.\n' >> CLAUDE.md
bash "$OLDPWD/bootstrap/bootstrap.sh" . --refresh-system
grep -c 'second-brain:read' CLAUDE.md
grep -c 'Trailing prose after the block' CLAUDE.md
grep -c 'BEGIN SECOND BRAIN SYSTEM' CLAUDE.md
ls docs/second-brain/ .second-brain.conf
```
Expected: `[REFRESH] CLAUDE.md block (between markers)`; the skill is still present exactly once per occurrence in the payload; the trailing prose survives (`1`); exactly one BEGIN marker (`1`, no duplicated block); `docs/second-brain/` and `.second-brain.conf` still exist and were reported as `[SKIP]`, not overwritten.

- [ ] **Step 6: Refresh this repo's own `CLAUDE.md` (dogfooding)**

Return to the repo root, then:
```bash
bash bootstrap/bootstrap.sh . --refresh-system
git diff --stat CLAUDE.md
```
Expected: `[REFRESH] CLAUDE.md block (between markers)`; the diff touches only lines inside the markers. **Do not hand-edit `CLAUDE.md`** — if the diff looks wrong, fix `bootstrap/payload/claude-md-block.md` and re-run.

- [ ] **Step 7: Verify this repo's prose outside the markers is intact**

Run: `git diff CLAUDE.md | grep '^[-+]' | grep -v '^[-+][-+]'`
Expected: every changed line falls between the BEGIN and END markers — no hunk touches `## What this repo is`, `## Commands`, or `## Working in this repo`.

- [ ] **Step 8: Commit**

```bash
git add bootstrap/payload/claude-md-block.md .claude-plugin/plugin.json CLAUDE.md
git commit -m "♻️ Fold the reading mandate into a second-brain:read trigger"
```

---

### Task 4: Record the decision as an ADR

**Files:**
- Create: `docs/second-brain/adr/NNNN-*.md` — **the number and filename are assigned by the skill, not by this plan.**

**Interfaces:**
- Consumes: the design rationale in `docs/superpowers/specs/2026-09-04-second-brain-read-skill-design.md`.
- Produces: an ADR number that Task 5 may cite from `patterns.md` / `architecture.md`.

- [ ] **Step 1: Run the ADR skill**

Invoke `skill: "second-brain:adr"`. Do not create, number, or template the file by hand — the skill owns numbering, the template, proposal mode, and the Status lifecycle.

- [ ] **Step 2: Supply this content to the skill**

**Decision:** Front the Second Brain's read phase with a `second-brain:read` skill that dispatches the existing read-only `second-brain-reader` subagent, and reduce the injected `CLAUDE.md` mandate to a single always-on guard sentence.

**Context to record — and this is the part with no prior record:** there is today *no ADR about the reader agent at all*. Its existence is noted inside ADR 0003 (hybrid plugin + bootstrap distribution) as one component among several, so *why reading is delegated to a context-isolated subagent* has never been written down. This ADR is the first place it is stated: six documents plus a growing ADR directory would otherwise be pulled into the caller's context on every consultation.

**Alternatives rejected:**
1. *Keep the prose mandate.* Status quo. Asymmetric — three of four lifecycle phases were already skills — and seven lines of always-on context in every consuming project's every session.
2. *Strengthen only the agent description and delete the paragraph.* Same context saving, zero new surface. Rejected because it yields neither a manual entry point nor anywhere to write the query protocol; adopted in part, as Task 2.
3. *Deterministic hook enforcement.* The strongest guarantee, consistent with ADR 0002's mirrored-enforcement philosophy. Rejected: a hook cannot distinguish trivial from non-trivial work, so it is either noisy or useless.

**Consequences:**
- Two entry points onto one engine (skill and agent). A direct agent dispatch bypasses the protocol but matches the previous behaviour exactly — no regression.
- One indirection hop, and the skill body's own text lands in the caller's context.
- The skill is named for the action it exists to intercept, so its body opens by stating that it does not read the docs.
- The guard sentence stays in the always-on block by design: a skill description is a line in a long list, while the block is verbatim context every turn. The move does not buy invocation reliability, and must not be described as if it did.
- Consumers that never run `/second-brain:refresh` keep the old block, which points at an agent that still exists — hence a minor, not a major, version bump.

- [ ] **Step 3: Verify the ADR landed**

Run:
```bash
git status --porcelain docs/second-brain/adr/
new="$(git status --porcelain docs/second-brain/adr/ | awk '{print $2}' | head -1)"
grep -n 'Status' "$new"
```
Expected: exactly one new file, named `0011-*.md` unless the skill found a higher existing number, carrying a `Status` line.

- [ ] **Step 4: Commit**

```bash
git add docs/second-brain/adr/
git commit -m "📝 Record the ADR for the second-brain:read skill"
```

---

### Task 5: Bring the Second Brain docs in line

**Files:**
- Modify (via skill, never by hand): `docs/second-brain/architecture.md`, `docs/second-brain/layout.md`, `docs/second-brain/patterns.md`

**Interfaces:**
- Consumes: everything Tasks 1-4 produced, including the ADR number from Task 4.
- Produces: the branch's `docs/second-brain/` change, which satisfies the `SB_GATE=push` branch-wide gate.

**Why this is not optional:** these documents currently assert things this branch has made false.

- [ ] **Step 1: Run the update skill**

Invoke `skill: "second-brain:update"`. Do not hand-edit any file under `docs/second-brain/` — the pre-commit check is syntactic and would happily accept a dummy edit, leaving the docs wrong.

- [ ] **Step 2: Give the skill these specific facts to route**

- `architecture.md:12` says the plugin carries "the three skills (with their `references/`)" — there are now four.
- `architecture.md:105` lists `skills/{update,adr,onboard}/SKILL.md` — add `read`.
- `architecture.md:118-124` describes the reader agent and quotes the now-deleted "Before Non-Trivial Work" instruction as the source of its mandatory use. The mandate now lives in the `Triggers` section as a `second-brain:read` trigger, with the guard sentence retained inline; the agent is also reachable directly, and its own description now carries the obligation.
- `patterns.md:21` states the "skills split by lifecycle phase" pattern over three phases — it is now four: `onboard` (once), `read` (before work), `update` (after work), `adr` (decisions).
- `layout.md` enumerates the skill directories in its tree — add `skills/read/SKILL.md`, and note it deliberately has no `references/` because its whole procedure is needed on every run.
- The new ADR from Task 4 should be cited wherever the reader agent's delegation rationale is described.

- [ ] **Step 3: Verify the docs changed and the footers refreshed**

Run:
```bash
git diff --stat docs/second-brain/
grep -rn 'three skills\|{update,adr,onboard}' docs/second-brain/ || echo "OK: no stale skill count"
```
Expected: `architecture.md`, `layout.md` and `patterns.md` all appear in the diff; the grep prints `OK: no stale skill count`.

- [ ] **Step 4: Commit**

```bash
git add docs/second-brain/
git commit -m "📝 Sync the Second Brain to the four-phase skill split"
```

---

### Task 6: Acceptance — install and exercise the skill

**Files:** none modified. This task is verification only.

**Interfaces:**
- Consumes: the whole branch.
- Produces: the go/no-go for pushing.

**Why a separate task:** per `docs/second-brain/testing.md:160-164`, plugin installation and live skill behaviour are acceptance-only — they need an interactive Claude Code session and cannot be scripted. Everything scriptable was already asserted in Tasks 1-5.

- [ ] **Step 1: Confirm the branch-wide gate passes**

Run:
```bash
git log --oneline main..HEAD
git diff --name-only main..HEAD | grep -E '^docs/second-brain/|^CLAUDE\.md$'
```
Expected: the second command prints at least one path. If it prints nothing, the `SB_GATE=push` pre-push hook will reject the branch — go back to Task 5.

- [ ] **Step 2: Confirm the version bump is in the branch diff**

Run: `git diff main..HEAD -- .claude-plugin/plugin.json`
Expected: a hunk changing `1.2.0` to `1.3.0`. Without it, `.github/workflows/plugin-version.yml` fails the PR.

- [ ] **Step 3: Reinstall the plugin in an interactive session**

```
/plugin marketplace update second-brain-marketplace
```
Expected: the update is picked up — this only happens because `version` changed.

- [ ] **Step 4: Exercise the manual entry point**

In the interactive session, run:
```
/second-brain:read why is the enforcement mirrored across four places
```
Expected: the skill loads, dispatches `second-brain:second-brain-reader`, and returns an answer citing ADR 0002/0009 with `path:line` quotes. **Failure mode to watch for:** if the transcript shows a direct `Read` of `docs/second-brain/*.md` instead of an Agent dispatch, the skill body's anti-shortcut rule is not landing — strengthen the opening of `skills/read/SKILL.md` and repeat.

- [ ] **Step 5: Confirm the agent is still reachable directly**

Dispatch `second-brain:second-brain-reader` by hand with a one-line question.
Expected: it answers in the `Answer / Evidence / Gaps / Flags` format. This confirms the "two entry points, one engine" property — a consumer that never refreshes its `CLAUDE.md` block still works.

- [ ] **Step 6: Report results and stop**

Do not push. Report which acceptance steps passed and hand the branch back for review.
