<!-- BEGIN SECOND BRAIN SYSTEM (managed by the second-brain plugin: do not edit this block by hand, edit bootstrap/payload/claude-md-block.md and re-run the bootstrap with --refresh-system) -->
## Skill: Second Brain
**Source of Truth:** `docs/second-brain/` (architecture, ADRs, state).
**Full Policy:** the `second-brain:update` skill (decisions: `second-brain:adr`).

@docs/second-brain/README.md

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

### Strict Commit Rule
Commits touching code **MUST** stage an update to `docs/second-brain/` **or
this file**. (If the project sets `SB_GATE=push` in `.second-brain.conf`, the
requirement applies to the branch rather than to each commit — the pre-push
hook checks the whole branch diff.) If rejected: 1. Run skill -> 2. Stage docs
-> 3. Retry. Never use dummy updates.
**Never hand-edit `docs/second-brain/*.md` to satisfy the pre-commit check.**
The check is syntactic only — it just confirms *some* file under
`docs/second-brain/` changed, it cannot tell whether the change is real.
Always go through `skill: "second-brain:update"`, which routes the fact to
the right file, hands a decision to `second-brain:adr`, and refreshes the
freshness footer. A hand-edit that skips these steps passes the check but leaves the
docs wrong or stale, defeating the whole point of the system.
<!-- END SECOND BRAIN SYSTEM -->
