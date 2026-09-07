# Push-Time Gate (`SB_GATE`) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add an opt-in `SB_GATE=push` mode that moves the blocking docs-in-sync check from commit time to push time, evaluated over the whole branch diff, so a multi-commit implementation plan is no longer forced to produce a Second Brain update per task.

**Architecture:** A new key `SB_GATE` (`commit` | `push`, default `commit`) is added to the existing `.second-brain.conf` reader. In `commit` mode nothing changes. In `push` mode the bootstrapped `pre-commit` degrades to a non-blocking notice and a new bootstrapped `pre-push` hook becomes the blocking gate, computing `merge-base(<remote>/<default-branch>, <pushed sha>)..<pushed sha>` — the same range the CI backstop already checks — and applying the identical source/docs filter logic. The plugin's Stop hook and the CI workflow are behaviourally unchanged in both modes: the Stop hook is advisory and orthogonal, and CI is already branch-level.

**Tech Stack:** POSIX `sh` (the bootstrapped hooks), `bash` (`bootstrap/bootstrap.sh`, the plugin's Stop hook), `git`, GitHub Actions. No `uv`, no Python, no `jq` — the runtime floor is bash + git only.

**Spec:** No separate spec file. The design was ratified interactively on 2026-08-28; every decision is recorded in "Design decisions" below. This plan amends ADR 0002 (triple-mirrored enforcement) and must produce ADR 0009 recording the new decision.

---

## ⚠️ READ THIS FIRST — the gate you are changing will block you while you change it

This repo runs the Second Brain system on itself. `core.hooksPath` is
`.claude/hooks`, its `pre-commit` is an installed copy of
`bootstrap/payload/git-pre-commit`, and `.second-brain.conf` has **no active
keys** — so the built-in defaults apply.

What that means concretely for you, the implementer:

- **`bootstrap/`, `hooks/`, `skills/`, `commands/`, `agents/` and `README.md`
  all count as SOURCE.** The default denylist excludes `.github/`, `docs/`,
  `.claude/`, `.githooks/`, `.gitattributes`, `.second-brain.conf`, lockfiles
  and `tests?/` — nothing else. Every task in this plan touches at least one
  source path.
- **Only `docs/second-brain/**` and `CLAUDE.md` count as DOCUMENTATION.** This
  plan file lives under `docs/superpowers/plans/`, which is *neither* — it is
  excluded from the source side and does not satisfy the docs side. Writing or
  editing it is neutral for the gate.
- **Task 1's commit is honestly documented, not worked around.** Task 1 *is* an
  architectural decision, so it legitimately carries ADR 0009 in
  `docs/second-brain/adr/` and satisfies the gate the way the system intends.
  Do **not** hand-edit anything under `docs/second-brain/` to pass the check —
  route the fact through `skill: "second-brain:update"`, which creates the ADR,
  updates the affected files and refreshes the freshness footers.
- **Do not use `git commit --no-verify` anywhere in this plan.** It is not
  needed: Task 1 both documents itself and flips this repo to `SB_GATE=push`,
  and every later task then commits freely.
- **Task 1 ends by refreshing this repo's own installed hooks.** Editing
  `bootstrap/payload/git-pre-commit` does *not* update `.claude/hooks/pre-commit`
  — that is an installed copy. `bash bootstrap/bootstrap.sh . --refresh-system`
  is what propagates the payload into it. Skip that step and the rest of the
  plan runs against the old, always-blocking hook.
- **Between Task 1 and Task 4 there is a deliberate one-task hole**: this repo
  is in `push` mode while `.claude/hooks/pre-push` does not exist yet, so
  nothing blocks locally. The CI backstop (`.github/workflows/second-brain.yml`,
  branch-level, unaffected by `SB_GATE`) still gates the PR. Task 4 closes the
  hole by installing the pre-push here.
- **Before the final push of the branch, run `skill: "second-brain:update"` for
  real.** In `push` mode the branch diff must contain a genuine
  `docs/second-brain/` change or your own new pre-push hook will — correctly —
  reject you. Task 7 is that pass.

---

## Global Constraints

- POSIX `sh` for everything under `bootstrap/payload/` (the hooks run under
  git's shell on Windows/macOS/Linux). `bash` is allowed only in
  `bootstrap/bootstrap.sh` and `hooks/*.sh`.
- No dependency beyond `git`, `sh`/`bash`, `sed`, `awk`, `grep`. No `uv`, no
  Python, no `jq`.
- **ADR 0002 mirror invariant**: the default exclude pattern, the docs pattern,
  the `.second-brain.conf` reader and the evaluation order must stay
  byte-identical across `bootstrap/payload/git-pre-commit`,
  `bootstrap/payload/git-pre-push` (new), `hooks/session-reminder.sh` and
  `bootstrap/payload/workflows/second-brain.yml` — modulo the `_sb_` prefixes
  the two hook blocks use to stay collision-free inside a host hook. The mirror
  is now **four** files, not three.
- Variables and functions inside a hook's marker block are `_sb_`-prefixed and
  the reader is `unset -f` at the end, so an injected block never clobbers a
  host hook's own names.
- `bootstrap.sh` guarantees are unchanged and non-negotiable: create-only by
  default, never deletes, idempotent, `--refresh-system` is the only overwrite
  path and is scoped to system-owned files only.
- Hook payloads keep their `# >>> BEGIN SECOND BRAIN SYSTEM <hook-name> >>>` /
  `# <<< END SECOND BRAIN SYSTEM <hook-name> <<<` markers, so the same file can
  be installed whole or injected as a block.
- Any commit touching `hooks/`, `skills/`, `agents/`, `commands/` or
  `bootstrap/` requires a `.claude-plugin/plugin.json` version bump in the same
  PR (ADR 0005, enforced by `.github/workflows/plugin-version.yml`). The check
  is PR-level, so a single bump — Task 8 — satisfies the whole branch.
- Verification is manual but scriptable against a throwaway `git init` repo
  (`docs/second-brain/testing.md`); there is no test framework and this plan
  does not introduce one.

---

## Design decisions (ratify or override before starting)

- **AD-1 — Default stays `commit`.** `SB_GATE` is absent from every already
  bootstrapped destination, and an absent key must not change anyone's
  behaviour. `push` is opt-in, per repo, via `.second-brain.conf`.
- **AD-2 — An unknown `SB_GATE` value falls back to `commit` with a warning on
  stderr.** Fail closed: a typo (`SB_GATE=pushh`) must not silently disable the
  gate.
- **AD-3 — The pre-push range is `merge-base(<remote>/<default>, <local sha>)`,
  not the incremental `<remote sha>..<local sha>`.** The incremental range would
  miss a docs update that landed in an earlier push of the same branch, and it
  would diverge from what CI checks. Anchoring on the merge-base makes the local
  gate and the CI backstop answer the same question over the same range.
- **AD-4 — When no comparison base can be resolved** (first push of a brand-new
  repo, pushing to a bare URL rather than a named remote), the pre-push prints a
  notice and allows the push. Fail-open at exactly one point, covered by the CI
  backstop; the alternative — diffing against the empty tree — would reject
  every initial push.
- **AD-5 — `pre-commit` in `push` mode prints a non-blocking notice rather than
  staying silent.** The feedback is cheap and it is where the author is looking;
  removing it entirely would leave the drift invisible until push time.
- **AD-6 — The Stop hook and the CI workflow do not read `SB_GATE`.** The Stop
  hook is advisory and answers a different question (uncommitted drift at
  session end); CI is already branch-level, i.e. it already *is* the push-mode
  check. Adding the key to either would be a no-op at best.
- **AD-7 — Both hooks are always installed, in both modes.** The mode is read at
  runtime, not at install time, so flipping `SB_GATE` is a one-line conf edit
  with no re-bootstrap. It also means a repo that flips to `push` after
  installing has a working gate immediately.
- **AD-8 — This repo adopts `SB_GATE=push` for itself** (Task 1). It is the
  first consumer and the plan's own execution is the first real test of the
  feature.

---

## File Structure

| File | Change | Responsibility |
|---|---|---|
| `bootstrap/payload/git-pre-commit` | Modify | Reads `SB_GATE`; rejects in `commit` mode (today's behaviour), prints a non-blocking notice in `push` mode. |
| `bootstrap/payload/git-pre-push` | **Create** | The blocking gate in `push` mode: resolves the branch range per pushed ref, applies the shared filter logic, rejects. No-op in `commit` mode. |
| `bootstrap/bootstrap.sh` | Modify | Hook install/inject/refresh helpers parameterised by hook name; installs and refreshes `pre-push` alongside `pre-commit`; LF pin and shadow warning cover both. |
| `bootstrap/payload/second-brain.conf` | Modify | Documents `SB_GATE`, its two values, the default, and the trade-off. |
| `.second-brain.conf` (this repo) | Modify | Sets `SB_GATE=push` — this repo's own adoption. |
| `hooks/session-reminder.sh` | Modify (comments only) | Header note: deliberately does not read `SB_GATE`; the mirror is now four files. |
| `bootstrap/payload/workflows/second-brain.yml` | Modify (comments only) | Header note: already branch-level, i.e. the `push`-mode equivalent; ignores `SB_GATE` by design. |
| `skills/update/SKILL.md` | Modify | `SB_GATE` in the "Hook exclusions and legitimate bypasses" section; when to propose `push` mode; `push` mode is not a licence to skip the update. |
| `README.md` | Modify | The two modes, the pre-push hook, the file tree entry. |
| `bootstrap/payload/claude-md-block.md` | Modify | The generated CLAUDE.md block mentions the gate; keep it accurate for both modes. |
| `docs/second-brain/adr/0009-configurable-gate-timing.md` | **Create** (via skill) | The decision, amending ADR 0002. |
| `docs/second-brain/architecture.md`, `patterns.md`, `testing.md`, ADR 0002 | Modify (via skill) | Four enforcement points; new verification cases; ADR 0002 consequences. |
| `.claude-plugin/plugin.json` | Modify | `1.0.0` → `1.1.0` (new backwards-compatible feature). |

---

## Task 1: `SB_GATE` in the pre-commit payload, and this repo's adoption

**Files:**
- Modify: `bootstrap/payload/git-pre-commit`
- Modify: `.second-brain.conf` (this repo's own)
- Create (via `second-brain:update`): `docs/second-brain/adr/0009-configurable-gate-timing.md`

**Interfaces:**
- Produces: the conf key `SB_GATE` with values `commit` (default) and `push`,
  read via the existing `_sb_conf_get` reader. Tasks 3 and 5 depend on this
  name and on the fallback semantics in AD-2.

- [ ] **Step 1: Write the failing verification script**

Write to your scratch directory as `verify-gate-precommit.sh`:

```bash
#!/usr/bin/env bash
# Verifies SB_GATE handling in bootstrap/payload/git-pre-commit.
set -u
SB="/c/Users/alessio.gilardi/PycharmProjects/Personal/claude-second-brain-skill"
T="$(mktemp -d)"
cd "$T" || exit 1
git init -q .
git config user.email t@t; git config user.name t; git config commit.gpgsign false
mkdir -p .githooks src docs/second-brain
cp "$SB/bootstrap/payload/git-pre-commit" .githooks/pre-commit
chmod +x .githooks/pre-commit
git config core.hooksPath .githooks

fail=0
check() { # check <label> <expected: pass|reject>
  if [ "$2" = pass ]; then
    if git commit -qm "$1" >/dev/null 2>&1; then echo "OK   $1 (passed)"; else echo "FAIL $1 (expected pass, was rejected)"; fail=1; fi
  else
    if git commit -qm "$1" >/dev/null 2>&1; then echo "FAIL $1 (expected reject, was committed)"; fail=1; else echo "OK   $1 (rejected)"; fi
  fi
}

echo a > src/a.txt; git add src/a.txt
check "no conf -> reject" reject

printf 'SB_GATE=commit\n' > .second-brain.conf
check "SB_GATE=commit -> reject" reject

printf 'SB_GATE=bogus\n' > .second-brain.conf
check "SB_GATE=bogus -> reject (fail closed)" reject
printf 'SB_GATE=bogus\n' > .second-brain.conf
git commit -m x 2>&1 | grep -q "unknown SB_GATE" && echo "OK   unknown value warns" || { echo "FAIL unknown value did not warn"; fail=1; }

printf 'SB_GATE=push\n' > .second-brain.conf
check "SB_GATE=push -> pass" pass
echo b > src/b.txt; git add src/b.txt
git commit -m y 2>&1 | grep -q "SB_GATE=push" && echo "OK   push mode prints a notice" || { echo "FAIL push mode printed no notice"; fail=1; }

printf 'SB_GATE=push\n' > .second-brain.conf
echo c > src/c.txt; echo note > docs/second-brain/architecture.md
git add src/c.txt docs/second-brain/architecture.md
check "SB_GATE=push + docs -> pass, no notice" pass

echo "--- scratch repo: $T"
exit "$fail"
```

- [ ] **Step 2: Run it to verify it fails**

Run: `bash <scratchpad>/verify-gate-precommit.sh`
Expected: FAIL on the `SB_GATE=push -> pass` and both notice/warning cases —
the current hook rejects unconditionally and knows nothing about `SB_GATE`.

- [ ] **Step 3: Teach the pre-commit payload about `SB_GATE`**

In `bootstrap/payload/git-pre-commit`, inside the marker block, add the gate
read immediately after the three pattern reads (`_sb_include`, `_sb_exclude`,
`_sb_extra`) and before the "Evaluation order" comment:

```sh
# Gate timing (SB_GATE, see .second-brain.conf): 'commit' -- the default and
# the historical behaviour -- rejects here; 'push' downgrades this hook to a
# non-blocking notice and lets the pre-push hook gate the whole branch
# instead. An unrecognised value falls back to 'commit': a typo must not
# silently disable the gate.
_sb_gate=$(_sb_conf_get "$_sb_conf" SB_GATE)
[ -n "$_sb_gate" ] || _sb_gate='commit'
if [ "$_sb_gate" != 'commit' ] && [ "$_sb_gate" != 'push' ]; then
    echo "  [SECOND BRAIN SYSTEM] unknown SB_GATE='$_sb_gate' in .second-brain.conf; falling back to 'commit'." >&2
    _sb_gate='commit'
fi
```

Then replace the rejection branch's body so it forks on the mode. The block
currently reads `if [ -n "$_sb_source" ] && [ -z "$_sb_docs" ]; then` followed
by the banner and `exit 1`; it becomes:

```sh
    if [ -n "$_sb_source" ] && [ -z "$_sb_docs" ] && [ "$_sb_gate" = 'push' ]; then
        echo ""
        echo "  [SECOND BRAIN SYSTEM] NOTICE (SB_GATE=push)"
        echo "  Staged source changes with no docs/second-brain/ or CLAUDE.md update."
        echo "  Not blocking: this repo gates at push time, over the whole branch."
        echo "  Run the second-brain:update skill before you push."
        echo ""
    fi
    if [ -n "$_sb_source" ] && [ -z "$_sb_docs" ] && [ "$_sb_gate" = 'commit' ]; then
        echo ""
        echo "=================================================================="
        echo "  [SECOND BRAIN SYSTEM] COMMIT REJECTED"
        echo "=================================================================="
        echo ""
        echo "  You have staged source code changes, but no change in"
        echo "  docs/second-brain/ or in the CLAUDE.md file."
        echo ""
        echo "  Claude, run the second-brain:update skill, then retry the"
        echo "  commit -- do not hand-edit docs/second-brain/ just to pass"
        echo "  this check, that skips the skill's routing/footer/ADR steps."
        echo "  If this is a false positive, add the path to"
        echo "  SB_EXCLUDE_EXTRA in .second-brain.conf. For a legitimate"
        echo "  one-off exception, see the second-brain:update skill and use"
        echo "  git commit --no-verify."
        echo ""
        echo "=================================================================="
        unset -f _sb_conf_get 2>/dev/null || true
        exit 1
    fi
```

Two flat `if`s, not an `if/else` inside the outer one: the block is injected
into arbitrary host hooks and shallower nesting is easier to read in a diff.

- [ ] **Step 4: Update the payload's header comment**

In the same file, extend the `TUNING:` list (which today names
`SB_INCLUDE_PATTERN`, `SB_EXCLUDE_EXTRA`, `SB_EXCLUDE_PATTERN`) with:

```
#   * SB_GATE           -- 'commit' (default) rejects here; 'push' makes this
#     hook advisory and moves the blocking check into the pre-push hook, which
#     evaluates the whole branch instead of one commit. An unknown value falls
#     back to 'commit'.
```

and change the "Keep the default patterns … byte-identical with the plugin's
session-reminder.sh and the CI workflow (ADR 0002)" sentence to name **four**
files: `bootstrap/payload/git-pre-push`, `hooks/session-reminder.sh` and
`bootstrap/payload/workflows/second-brain.yml`.

- [ ] **Step 5: Run the verification script to verify it passes**

Run: `bash <scratchpad>/verify-gate-precommit.sh`
Expected: every line `OK`, exit 0.

- [ ] **Step 6: Propagate the payload into this repo's own installed hook**

Run: `bash bootstrap/bootstrap.sh . --refresh-system`
Expected: `[REFRESH] .claude/hooks/pre-commit (block between markers)` plus
`[REFRESH]` for the CI workflow and the CLAUDE.md block, and
`[SKIP] .second-brain.conf (create-only; your path filters are preserved)`.
Confirm with `git diff --stat` that only `.claude/hooks/pre-commit` changed
(the workflow and the CLAUDE.md block are rewritten from an unchanged payload,
so they must come out byte-identical).

- [ ] **Step 7: Adopt `push` mode in this repo**

Append to `.second-brain.conf` (this repo's own, at the repo root):

```
# --- SB_GATE ----------------------------------------------------------------
# Where the blocking check runs. 'commit' (default) rejects a commit that
# changes source without a docs/second-brain/ or CLAUDE.md change; 'push' makes
# the pre-commit advisory and gates the whole branch at push time instead --
# the same range the CI backstop checks.
#
# This repo runs 'push': the work here arrives as multi-commit plans, and a
# per-commit gate forces either doc-touch or documenting states that a later
# commit overturns. See docs/second-brain/adr/0009-configurable-gate-timing.md.
#
SB_GATE=push
```

- [ ] **Step 8: Record the decision through the skill**

Invoke `skill: "second-brain:update"`. Facts it must route:

- New conf key `SB_GATE` (`commit` | `push`, default `commit`), read by the
  bootstrapped `pre-commit` and (from Task 3) the bootstrapped `pre-push`.
- The gate's unit of enforcement is now configurable: one commit, or the whole
  branch diff (`merge-base(<remote>/<default>, HEAD)..HEAD`).
- Rationale: the enforcement unit (a commit) did not match the Second Brain's
  unit of truth (a completed architectural change ≈ a branch); a per-commit gate
  on a multi-task plan produces doc-touch or transient documentation.
- This is an ADR (`0009-configurable-gate-timing.md`) and it **amends ADR 0002**:
  the mirrored implementation count goes from three to four, and the local gate
  can now be branch-level like the CI backstop.
- This repo adopts `SB_GATE=push` for itself.

Do not hand-write the ADR — let the skill create it, cross-reference ADR 0002
and refresh the freshness footers.

- [ ] **Step 9: Commit**

Use the `commit-moji` skill. The commit stages the payload hook, the conf and
the skill-produced `docs/second-brain/` changes together — the gate is
satisfied honestly, by a real decision record.

```bash
git add bootstrap/payload/git-pre-commit .second-brain.conf docs/second-brain/
```

---

## Task 2: Parameterise the hook helpers in `bootstrap.sh`

Pure refactor, no behaviour change. It is its own task so a reviewer can reject
the refactor while keeping Task 1, and so Task 4's diff shows only the new
wiring.

**Files:**
- Modify: `bootstrap/bootstrap.sh:59-63` (marker constants), `:158-256`
  (`hook_is_ours`, `hook_is_legacy_ours`, `payload_hook_block`,
  `inject_hook_block`, `refresh_hook_block`, `install_or_inject_precommit`),
  `:436-450` (the `--refresh-system` hook branch)

**Interfaces:**
- Consumes: nothing from Task 1.
- Produces, for Task 4:
  - `hook_markers <hook-name>` — echoes `BEGIN<TAB>END` for that hook.
  - `hook_is_ours <hook-file> <begin-marker>`
  - `payload_hook_block <payload-file> <begin> <end>`
  - `inject_hook_block <hook-file> <payload-file> <begin> <end>`
  - `refresh_hook_block <hook-file> <payload-file> <begin> <end>`
  - `install_or_inject_hook <hook-name>` — `pre-commit` | `pre-push`; installs
    from `$PAYLOAD/git-<hook-name>` into `$HOOKS_DIR/<hook-name>`.

- [ ] **Step 1: Write the failing regression baseline**

Write to your scratch directory as `verify-bootstrap-baseline.sh`:

```bash
#!/usr/bin/env bash
# Asserts bootstrap.sh's pre-commit behaviour is unchanged by the refactor.
set -u
SB="/c/Users/alessio.gilardi/PycharmProjects/Personal/claude-second-brain-skill"
T="$(mktemp -d)"; cd "$T" || exit 1
fail=0

# A. fresh install
git init -q fresh; cd fresh
git config user.email t@t; git config user.name t
bash "$SB/bootstrap/bootstrap.sh" . > out1.txt 2>&1
grep -q '\[CREATE\] .githooks/pre-commit' out1.txt || { echo "FAIL fresh install"; fail=1; }
grep -qF '# >>> BEGIN SECOND BRAIN SYSTEM pre-commit >>>' .githooks/pre-commit || { echo "FAIL markers"; fail=1; }
[ "$(git config core.hooksPath)" = ".githooks" ] || { echo "FAIL hooksPath"; fail=1; }
grep -qF '.githooks/pre-commit text eol=lf' .gitattributes || { echo "FAIL lf pin"; fail=1; }
h1="$(git hash-object .githooks/pre-commit)"

# B. idempotency
bash "$SB/bootstrap/bootstrap.sh" . > out2.txt 2>&1
grep -q '\[SKIP\] .githooks/pre-commit' out2.txt || { echo "FAIL idempotent skip"; fail=1; }
[ "$(git hash-object .githooks/pre-commit)" = "$h1" ] || { echo "FAIL hook mutated on re-run"; fail=1; }
cd ..

# C. injection into a foreign hook
git init -q foreign; cd foreign
git config user.email t@t; git config user.name t
mkdir -p .githooks
printf '#!/bin/sh\necho HOST-LOGIC-RAN\n' > .githooks/pre-commit; chmod +x .githooks/pre-commit
bash "$SB/bootstrap/bootstrap.sh" . > out3.txt 2>&1
grep -q '\[INJECT\]' out3.txt || { echo "FAIL inject"; fail=1; }
grep -qF 'HOST-LOGIC-RAN' .githooks/pre-commit || { echo "FAIL host logic dropped"; fail=1; }
head -1 .githooks/pre-commit | grep -q '^#!' || { echo "FAIL shebang not first"; fail=1; }
cd ..

# D. legacy marker-less hook is upgraded wholesale
git init -q legacy; cd legacy
git config user.email t@t; git config user.name t
mkdir -p .githooks
printf '#!/bin/sh\n# SECOND BRAIN SYSTEM old\nexit 0\n' > .githooks/pre-commit
bash "$SB/bootstrap/bootstrap.sh" . > out4.txt 2>&1
grep -q '\[UPGRADE\]' out4.txt || { echo "FAIL legacy upgrade"; fail=1; }
cd ..

# E. refresh rewrites only the block
git init -q refresh; cd refresh
git config user.email t@t; git config user.name t
bash "$SB/bootstrap/bootstrap.sh" . > /dev/null 2>&1
printf '\necho TRAILING-HOST-LINE\n' >> .githooks/pre-commit
bash "$SB/bootstrap/bootstrap.sh" . --refresh-system > out5.txt 2>&1
grep -q '\[REFRESH\] .githooks/pre-commit' out5.txt || { echo "FAIL refresh"; fail=1; }
grep -qF 'TRAILING-HOST-LINE' .githooks/pre-commit || { echo "FAIL refresh ate host content"; fail=1; }

echo "--- scratch: $T"
exit "$fail"
```

- [ ] **Step 2: Run it against the current code to capture the green baseline**

Run: `bash <scratchpad>/verify-bootstrap-baseline.sh`
Expected: exit 0, no `FAIL` lines. This is a refactor — the script must be green
*before* you touch anything. If it is not, stop and fix the script, not the code.

- [ ] **Step 3: Replace the marker constants with a per-hook resolver**

In `bootstrap/bootstrap.sh`, replace the two `HOOK_BEGIN`/`HOOK_END` constants
with:

```bash
# Shell-comment markers delimiting our check inside a bootstrapped hook. Each
# hook carries its own name in the marker, so a repo can host both without the
# injector confusing one block for the other. The payload ships with them so
# the same block is used whether the whole file is installed fresh or only the
# block is injected into a host hook.
hook_markers() {
    printf '# >>> BEGIN SECOND BRAIN SYSTEM %s >>>\t# <<< END SECOND BRAIN SYSTEM %s <<<\n' "$1" "$1"
}
```

- [ ] **Step 4: Parameterise the five helpers**

```bash
# True if a hook file already carries our marker block.
hook_is_ours() { grep -qF "$2" "$1" 2>/dev/null; }

# True if a hook is a pre-0.3 Second Brain hook: our old standalone format,
# which carries the "SECOND BRAIN SYSTEM" tag but not the block markers. Such
# a hook is ours to replace wholesale on upgrade (no user logic to preserve).
# Only pre-commit can be legacy -- pre-push never had a marker-less format.
hook_is_legacy_ours() {
    grep -qF "SECOND BRAIN SYSTEM" "$1" 2>/dev/null && ! hook_is_ours "$1" "$2"
}

# Emit the marker-delimited block (inclusive) from a payload hook.
payload_hook_block() {
    awk -v b="$2" -v e="$3" '
        index($0, b) { p = 1 }
        p            { print }
        index($0, e) { p = 0 }
    ' "$1"
}
```

`inject_hook_block` and `refresh_hook_block` take the same three extra
arguments and pass them through to `payload_hook_block`; their `awk` bodies are
otherwise unchanged. Their signatures become:

```bash
inject_hook_block()  { local hook="$1" payload="$2" begin="$3" end="$4" ... }
refresh_hook_block() { local hook="$1" payload="$2" begin="$3" end="$4" ... }
```

In `inject_hook_block`, the `[INJECT]` message keeps the hook path but now says
which hook: `SECOND BRAIN block added to existing $hook`.

- [ ] **Step 5: Generalise the installer**

Replace `install_or_inject_precommit` with:

```bash
# Install one of our hooks into HOOKS_DIR without ever overwriting a user hook:
#   * HOOKS_DIR/<hook> already ours (markers) -> skip;
#   * HOOKS_DIR/<hook> is a pre-0.3 ours hook -> replace wholesale;
#   * HOOKS_DIR/<hook> exists (foreign)       -> inject block;
#   * foreign .git/hooks/<hook> present        -> copy it into HOOKS_DIR
#                                                (original untouched), inject;
#   * nothing there                            -> install the payload as-is.
install_or_inject_hook() {
    local name="$1" markers begin end payload target
    markers="$(hook_markers "$name")"
    begin="${markers%%$'\t'*}"
    end="${markers##*$'\t'}"
    payload="$PAYLOAD/git-$name"
    target="$HOOKS_DIR/$name"
    if [ -s "$target" ]; then
        if hook_is_ours "$target" "$begin"; then
            echo "  [SKIP] $target (SECOND BRAIN block already present)"
        elif hook_is_legacy_ours "$target" "$begin"; then
            cp "$payload" "$target"
            echo "  [UPGRADE] $target (replaced pre-0.3 Second Brain hook)"
        else
            inject_hook_block "$target" "$payload" "$begin" "$end"
        fi
    elif [ -s ".git/hooks/$name" ] && ! grep -qF "SECOND BRAIN SYSTEM" ".git/hooks/$name" 2>/dev/null; then
        mkdir -p "$HOOKS_DIR"
        cp ".git/hooks/$name" "$target"
        echo "  [MIGRATE] copied .git/hooks/$name -> $target (original left in place; core.hooksPath will shadow it)"
        inject_hook_block "$target" "$payload" "$begin" "$end"
    else
        mkdir -p "$HOOKS_DIR"
        cp "$payload" "$target"
        echo "  [CREATE] $target"
    fi
    chmod +x "$target" 2>/dev/null || true
}
```

- [ ] **Step 6: Update the two call sites (still pre-commit only)**

At `bootstrap.sh` step 3, `install_or_inject_precommit` becomes
`install_or_inject_hook "pre-commit"`.

In the `--refresh-system` branch, extract the per-hook logic into a helper so
Task 4 can call it twice:

```bash
refresh_hook() {
    local name="$1" markers begin end payload hook
    markers="$(hook_markers "$name")"
    begin="${markers%%$'\t'*}"
    end="${markers##*$'\t'}"
    payload="$PAYLOAD/git-$name"
    hook="$HOOKS_DIR/$name"
    if [ ! -f "$hook" ]; then
        mkdir -p "$HOOKS_DIR"
        cp "$payload" "$hook"
        echo "  [REFRESH] $hook (installed; was missing)"
    elif hook_is_ours "$hook" "$begin"; then
        refresh_hook_block "$hook" "$payload" "$begin" "$end"
        echo "  [REFRESH] $hook (block between markers)"
    elif hook_is_legacy_ours "$hook" "$begin"; then
        cp "$payload" "$hook"
        echo "  [REFRESH] $hook (upgraded pre-0.3 Second Brain hook)"
    else
        inject_hook_block "$hook" "$payload" "$begin" "$end"
    fi
    chmod +x "$hook" 2>/dev/null || true
}
```

and the refresh branch calls `refresh_hook "pre-commit"`.

Also update `resolve_hooks_dir`, which greps `"$current/pre-commit"` for the
`SECOND BRAIN SYSTEM` tag: leave it on `pre-commit` (it is the marker of an
existing install and every install has one), but add a comment saying so — a
reader who has just seen two hooks will ask.

- [ ] **Step 7: Run the baseline to verify nothing changed**

Run: `bash <scratchpad>/verify-bootstrap-baseline.sh`
Expected: exit 0, identical output to Step 2.

- [ ] **Step 8: Commit**

Use the `commit-moji` skill. Pure refactor, no docs change needed — this repo is
already in `push` mode, so the pre-commit only prints a notice.

```bash
git add bootstrap/bootstrap.sh
```

---

## Task 3: The `pre-push` payload hook

**Files:**
- Create: `bootstrap/payload/git-pre-push`

**Interfaces:**
- Consumes: `SB_GATE` (Task 1), the `_sb_conf_get` reader and the default
  patterns (byte-identical copies from `bootstrap/payload/git-pre-commit`).
- Produces: a hook whose markers are
  `# >>> BEGIN SECOND BRAIN SYSTEM pre-push >>>` /
  `# <<< END SECOND BRAIN SYSTEM pre-push <<<`, installed by Task 4 at
  `$HOOKS_DIR/pre-push`.

- [ ] **Step 1: Write the failing verification script**

Write to your scratch directory as `verify-pre-push.sh`:

```bash
#!/usr/bin/env bash
set -u
SB="/c/Users/alessio.gilardi/PycharmProjects/Personal/claude-second-brain-skill"
T="$(mktemp -d)"; cd "$T" || exit 1
fail=0
git init -q --bare remote.git
git init -q work; cd work || exit 1
git config user.email t@t; git config user.name t; git config commit.gpgsign false
git remote add origin ../remote.git
mkdir -p .githooks src docs/second-brain
cp "$SB/bootstrap/payload/git-pre-commit" .githooks/pre-commit
cp "$SB/bootstrap/payload/git-pre-push"   .githooks/pre-push
chmod +x .githooks/pre-commit .githooks/pre-push
git config core.hooksPath .githooks
printf 'SB_GATE=push\n' > .second-brain.conf

echo seed > seed.txt; git add seed.txt; git commit -qm seed
git branch -M main
git push -q origin main 2>&1 | grep -q "no comparison base" && echo "OK   first push skips (no base)" || echo "NOTE first push produced no skip notice (acceptable if a base resolved)"
git push -q origin main || { echo "FAIL first push blocked"; fail=1; }

git checkout -qb feature
echo a > src/a.txt; git add src/a.txt; git commit -qm "source only"
if git push origin feature >/dev/null 2>&1; then echo "FAIL source-only push accepted"; fail=1; else echo "OK   source-only push rejected"; fi

echo note > docs/second-brain/architecture.md
git add docs/second-brain/architecture.md; git commit -qm "docs"
if git push -q origin feature >/dev/null 2>&1; then echo "OK   branch with docs accepted"; else echo "FAIL branch with docs rejected"; fail=1; fi

# A second push of the same branch must still see the docs from the first push.
echo b > src/b.txt; git add src/b.txt; git commit -qm "more source"
if git push -q origin feature >/dev/null 2>&1; then echo "OK   incremental push still sees earlier docs"; else echo "FAIL merge-base range not used"; fail=1; fi

# Deleting a branch is never gated.
if git push -q origin :feature >/dev/null 2>&1; then echo "OK   branch deletion not gated"; else echo "FAIL deletion gated"; fail=1; fi

# commit mode -> pre-push is a no-op
git checkout -qb feature2
printf 'SB_GATE=commit\n' > .second-brain.conf
echo c > src/c.txt; git add src/c.txt; git commit -qm "src" --no-verify
if git push -q origin feature2 >/dev/null 2>&1; then echo "OK   SB_GATE=commit -> pre-push inert"; else echo "FAIL pre-push blocked in commit mode"; fail=1; fi

echo "--- scratch: $T"
exit "$fail"
```

Note the single `--no-verify` in the last block: it exists only to stage a
commit-mode fixture inside the harness, and it is in a throwaway repo — not in
this project's history.

- [ ] **Step 2: Run it to verify it fails**

Run: `bash <scratchpad>/verify-pre-push.sh`
Expected: FAIL immediately — `bootstrap/payload/git-pre-push` does not exist,
so the `cp` errors out.

- [ ] **Step 3: Create `bootstrap/payload/git-pre-push`**

```sh
#!/bin/sh
#
# [SECOND BRAIN SYSTEM] pre-push hook
#
# The blocking half of SB_GATE=push. It answers the same question as the
# pre-commit hook -- "source changed without a matching docs/second-brain/ or
# CLAUDE.md change?" -- but over the whole branch instead of one commit:
# merge-base(<remote>/<default branch>, <pushed sha>)..<pushed sha>, which is
# exactly the range the CI backstop checks. That is the point of the mode: the
# unit of enforcement matches the unit of truth (a completed change), so a
# multi-commit plan is not forced to document intermediate states.
#
# Inert unless SB_GATE=push in the repo's .second-brain.conf. With the default
# SB_GATE=commit this hook exits 0 immediately and the pre-commit rejects
# instead, so installing it changes nothing for an existing project.
#
# The merge-base anchor, not the incremental <remote sha>..<local sha> range:
# a docs update pushed earlier on the same branch must still count, and the
# local gate must not disagree with CI about what it is checking. When no
# anchor can be resolved (first push of a brand-new repo, or a push straight to
# a URL rather than a named remote) the hook prints a notice and allows the
# push -- the CI backstop still applies.
#
# The check lives in the marker-delimited block below, same contract as the
# pre-commit: on a fresh repo the whole file is installed as the pre-push; if
# the destination already has one, bootstrap.sh injects ONLY the block at the
# top. The block exits non-zero ONLY to reject, so a host hook's own logic
# still runs on success. `bootstrap.sh --refresh-system` rewrites just the
# content between the markers.
#
# TUNING: do NOT edit the patterns below -- they are rewritten by every
# --refresh-system. Project-specific filters (SB_INCLUDE_PATTERN,
# SB_EXCLUDE_EXTRA, SB_EXCLUDE_PATTERN) and the gate timing (SB_GATE) live in
# the committed .second-brain.conf at the repo root.
#
# Keep the default patterns, the evaluation order and the .second-brain.conf
# reader byte-identical with bootstrap/payload/git-pre-commit,
# hooks/session-reminder.sh and bootstrap/payload/workflows/second-brain.yml
# (ADR 0002, amended by ADR 0009). Variables and functions are _sb_-prefixed,
# and the reader is unset at the end, so the block never clobbers a host hook's
# own names when injected.

# >>> BEGIN SECOND BRAIN SYSTEM pre-push >>>
_sb_default_exclude='^(\.github/|docs/|.*\.lock$|package-lock\.json$|yarn\.lock$|pnpm-lock\.yaml$|poetry\.lock$|uv\.lock$|Cargo\.lock$|Gemfile\.lock$|\.claude/|\.githooks/|\.gitattributes$|\.second-brain\.conf$)|(^|/)tests?/'
_sb_docs_pattern='^docs/second-brain/|^CLAUDE\.md$'

# Read KEY from the .second-brain.conf-style file $1. Last assignment wins;
# surrounding single/double quotes and trailing blanks are stripped; a missing
# file or key yields the empty string (caller falls back to the default).
_sb_conf_get() {
    [ -f "$1" ] || return 0
    sed -n "s/^[[:space:]]*$2[[:space:]]*=[[:space:]]*//p" "$1" |
        sed -e 's/[[:space:]]*$//' -e 's/^\(['"'"'"]\)\(.*\)\1$/\2/' |
        tail -n 1
}

_sb_root=$(git rev-parse --show-toplevel 2>/dev/null) || _sb_root="."
[ -n "$_sb_root" ] || _sb_root="."
_sb_conf="$_sb_root/.second-brain.conf"

# Inert unless this repo opted into push-time gating.
_sb_gate=$(_sb_conf_get "$_sb_conf" SB_GATE)
if [ "$_sb_gate" != 'push' ]; then
    unset -f _sb_conf_get 2>/dev/null || true
    exit 0
fi

_sb_include=$(_sb_conf_get "$_sb_conf" SB_INCLUDE_PATTERN)
_sb_exclude=$(_sb_conf_get "$_sb_conf" SB_EXCLUDE_PATTERN)
_sb_extra=$(_sb_conf_get "$_sb_conf" SB_EXCLUDE_EXTRA)
[ -n "$_sb_exclude" ] || _sb_exclude="$_sb_default_exclude"
if [ -n "$_sb_extra" ]; then
    _sb_exclude="($_sb_exclude)|($_sb_extra)"
fi

_sb_remote="${1:-origin}"
_sb_zero='0000000000000000000000000000000000000000'
_sb_rejected=0

# The anchor the branch range is measured from: the remote's default branch.
# refs/remotes/<remote>/HEAD only exists when someone ran `git remote set-head`,
# so fall back to the conventional names before giving up.
_sb_anchor=$(git symbolic-ref --quiet "refs/remotes/$_sb_remote/HEAD" 2>/dev/null) || _sb_anchor=''
if [ -z "$_sb_anchor" ]; then
    for _sb_candidate in main master; do
        if git rev-parse --verify --quiet "refs/remotes/$_sb_remote/$_sb_candidate" >/dev/null 2>&1; then
            _sb_anchor="refs/remotes/$_sb_remote/$_sb_candidate"
            break
        fi
    done
fi

# git feeds "<local ref> <local sha> <remote ref> <remote sha>" per pushed ref
# on stdin. Read it all first, then loop over a here-doc: a pipe would run the
# loop in a subshell and lose _sb_rejected.
_sb_refs=$(cat)

while read -r _sb_local_ref _sb_local_sha _sb_remote_ref _sb_remote_sha; do
    # Skip the empty line a here-doc adds, and branch deletions (all-zero local).
    if [ -n "$_sb_local_sha" ] && [ "$_sb_local_sha" != "$_sb_zero" ]; then
        _sb_base=''
        if [ -n "$_sb_anchor" ]; then
            _sb_base=$(git merge-base "$_sb_anchor" "$_sb_local_sha" 2>/dev/null) || _sb_base=''
        fi
        # Pushing the anchor itself (or anything the anchor already contains):
        # the merge-base IS the tip, so there is no branch range -- fall back to
        # what this push actually adds.
        if [ -z "$_sb_base" ] || [ "$_sb_base" = "$_sb_local_sha" ]; then
            _sb_base=''
            if [ -n "$_sb_remote_sha" ] && [ "$_sb_remote_sha" != "$_sb_zero" ]; then
                _sb_base="$_sb_remote_sha"
            fi
        fi

        if [ -z "$_sb_base" ]; then
            echo "  [SECOND BRAIN SYSTEM] no comparison base for $_sb_local_ref; skipping the push gate (the CI backstop still applies)."
        else
            _sb_changed=$(git diff --name-only "$_sb_base" "$_sb_local_sha" 2>/dev/null)
            if [ -n "$_sb_changed" ]; then
                # Evaluation order: the docs/source split runs on the RAW file
                # list, and the denylist is applied to the source side only --
                # the same asymmetry SB_INCLUDE_PATTERN already has. A filter
                # that answers "is this a source change?" must not be able to
                # remove a file from the "documentation changed" set; that is
                # what lets the broad `docs/` entry in the denylist coexist with
                # docs/second-brain/ (ADR 0008, amending ADR 0007).
                _sb_docs=$(printf '%s\n' "$_sb_changed" | grep -E "$_sb_docs_pattern") || true
                _sb_source=$(printf '%s\n' "$_sb_changed" | grep -vE "$_sb_docs_pattern") || true
                _sb_source=$(printf '%s\n' "$_sb_source" | grep -vE "$_sb_exclude") || true
                if [ -n "$_sb_include" ]; then
                    _sb_source=$(printf '%s\n' "$_sb_source" | grep -E "$_sb_include") || true
                fi
                if [ -n "$_sb_source" ] && [ -z "$_sb_docs" ]; then
                    echo ""
                    echo "=================================================================="
                    echo "  [SECOND BRAIN SYSTEM] PUSH REJECTED"
                    echo "=================================================================="
                    echo ""
                    echo "  Ref:   $_sb_local_ref"
                    echo "  Range: $_sb_base..$_sb_local_sha"
                    echo ""
                    echo "  This branch changes source code, but nothing under"
                    echo "  docs/second-brain/ and not CLAUDE.md."
                    echo ""
                    echo "  Claude, run the second-brain:update skill, commit the"
                    echo "  result, then push again -- do not hand-edit"
                    echo "  docs/second-brain/ just to pass this check, that skips"
                    echo "  the skill's routing/footer/ADR steps."
                    echo "  If this is a false positive, add the path to"
                    echo "  SB_EXCLUDE_EXTRA in .second-brain.conf."
                    echo ""
                    echo "=================================================================="
                    _sb_rejected=1
                fi
            fi
        fi
    fi
done <<SB_REFS
$_sb_refs
SB_REFS

unset -f _sb_conf_get 2>/dev/null || true
[ "$_sb_rejected" = 0 ] || exit 1
# <<< END SECOND BRAIN SYSTEM pre-push <<<
```

- [ ] **Step 4: Run the verification script to verify it passes**

Run: `bash <scratchpad>/verify-pre-push.sh`
Expected: every line `OK` (the first-push line may print `NOTE`), exit 0.

- [ ] **Step 5: Verify the ADR-0002 mirror invariant by hand**

Run:

```bash
grep -n "_sb_default_exclude=\|DEFAULT_EXCLUDE_PATTERN=" bootstrap/payload/git-pre-commit bootstrap/payload/git-pre-push hooks/session-reminder.sh bootstrap/payload/workflows/second-brain.yml
```

Expected: the four regex literals are character-for-character identical (only
the variable name differs). Same check for the docs pattern
(`_sb_docs_pattern=` / `DOCS_PATTERN=`) and for the `conf_get` function body.

- [ ] **Step 6: Commit**

Use the `commit-moji` skill.

```bash
git add bootstrap/payload/git-pre-push
```

---

## Task 4: Wire `pre-push` into `bootstrap.sh`

**Files:**
- Modify: `bootstrap/bootstrap.sh` — the install step, `ensure_gitattributes_lf`,
  `warn_shadowed_git_hooks`, the `--refresh-system` branch, the header comment

**Interfaces:**
- Consumes: `install_or_inject_hook` / `refresh_hook` (Task 2),
  `bootstrap/payload/git-pre-push` (Task 3).

- [ ] **Step 1: Write the failing verification script**

Write to your scratch directory as `verify-bootstrap-prepush.sh`:

```bash
#!/usr/bin/env bash
set -u
SB="/c/Users/alessio.gilardi/PycharmProjects/Personal/claude-second-brain-skill"
T="$(mktemp -d)"; cd "$T" || exit 1
fail=0

git init -q fresh; cd fresh
git config user.email t@t; git config user.name t
bash "$SB/bootstrap/bootstrap.sh" . > out1.txt 2>&1
grep -q '\[CREATE\] .githooks/pre-push' out1.txt || { echo "FAIL pre-push not installed"; fail=1; }
grep -qF '# >>> BEGIN SECOND BRAIN SYSTEM pre-push >>>' .githooks/pre-push || { echo "FAIL pre-push markers"; fail=1; }
[ -x .githooks/pre-push ] || { echo "FAIL pre-push not executable"; fail=1; }
grep -qF '.githooks/pre-push text eol=lf' .gitattributes || { echo "FAIL pre-push lf pin"; fail=1; }
grep -qF '.githooks/pre-commit text eol=lf' .gitattributes || { echo "FAIL pre-commit lf pin lost"; fail=1; }
hc="$(git hash-object .githooks/pre-commit)"; hp="$(git hash-object .githooks/pre-push)"
ga="$(git hash-object .gitattributes)"

bash "$SB/bootstrap/bootstrap.sh" . > out2.txt 2>&1
grep -q '\[SKIP\] .githooks/pre-push' out2.txt || { echo "FAIL pre-push not idempotent"; fail=1; }
[ "$(git hash-object .githooks/pre-push)" = "$hp" ] || { echo "FAIL pre-push mutated"; fail=1; }
[ "$(git hash-object .githooks/pre-commit)" = "$hc" ] || { echo "FAIL pre-commit mutated"; fail=1; }
[ "$(git hash-object .gitattributes)" = "$ga" ] || { echo "FAIL gitattributes grew on re-run"; fail=1; }
cd ..

git init -q foreign; cd foreign
git config user.email t@t; git config user.name t
mkdir -p .githooks
printf '#!/bin/sh\necho HOST-PREPUSH\n' > .githooks/pre-push; chmod +x .githooks/pre-push
bash "$SB/bootstrap/bootstrap.sh" . > out3.txt 2>&1
grep -qF 'HOST-PREPUSH' .githooks/pre-push || { echo "FAIL host pre-push logic dropped"; fail=1; }
grep -qF '# >>> BEGIN SECOND BRAIN SYSTEM pre-push >>>' .githooks/pre-push || { echo "FAIL block not injected"; fail=1; }
head -1 .githooks/pre-push | grep -q '^#!' || { echo "FAIL shebang not first"; fail=1; }
cd ..

git init -q refresh; cd refresh
git config user.email t@t; git config user.name t
bash "$SB/bootstrap/bootstrap.sh" . > /dev/null 2>&1
rm .githooks/pre-push
bash "$SB/bootstrap/bootstrap.sh" . --refresh-system > out4.txt 2>&1
grep -q '\[REFRESH\] .githooks/pre-push (installed; was missing)' out4.txt || { echo "FAIL refresh does not restore pre-push"; fail=1; }

echo "--- scratch: $T"
exit "$fail"
```

- [ ] **Step 2: Run it to verify it fails**

Run: `bash <scratchpad>/verify-bootstrap-prepush.sh`
Expected: FAIL on every `pre-push` assertion — nothing installs it yet.

- [ ] **Step 3: Install both hooks**

In `bootstrap.sh` step 3, after `install_or_inject_hook "pre-commit"`, add:

```bash
install_or_inject_hook "pre-push"
```

- [ ] **Step 4: Pin both hooks to LF**

`ensure_gitattributes_lf` currently handles one entry. Make it loop:

```bash
ensure_gitattributes_lf() {
    local name entry
    for name in pre-commit pre-push; do
        entry="$HOOKS_DIR/$name text eol=lf"
        normalize_gitattributes_entry "$entry"
        if [ -f .gitattributes ] && grep -qF "$entry" .gitattributes; then
            echo "  [SKIP] .gitattributes ($HOOKS_DIR/$name eol=lf present)"
        else
            {
                [ -s .gitattributes ] && printf '\n'
                printf '%s\n' "$GITATTR_COMMENT"
                printf '%s\n' "$entry"
            } >> .gitattributes
            echo "  [CREATE] .gitattributes ($HOOKS_DIR/$name eol=lf)"
        fi
    done
}
```

`normalize_gitattributes_entry`'s self-heal regex targets `*/pre-commit … eol=lf`
specifically — a dead *absolute* pin can only exist for `pre-commit`, since
`pre-push` never shipped before this change. Leave the regex alone and add a
one-line comment saying why it is pre-commit-only.

- [ ] **Step 5: Extend the shadow warning**

In `warn_shadowed_git_hooks`, the `case` that skips `*.sample` and `pre-commit`
becomes:

```bash
        case "$name" in *.sample | pre-commit | pre-push) continue ;; esac
```

- [ ] **Step 6: Refresh both hooks**

In the `--refresh-system` branch, `refresh_hook "pre-commit"` is followed by:

```bash
    refresh_hook "pre-push"
```

- [ ] **Step 7: Update `bootstrap.sh`'s header comment**

The header lists what is scaffolded ("the `docs/second-brain/` set, the
`CLAUDE.md` marker block, the git `pre-commit` hook (+ `core.hooksPath`
wiring), and the CI workflow") and what `--refresh-system` is scoped to. Both
lists gain the `pre-push` hook. Add one sentence: the pre-push is inert unless
`SB_GATE=push`, so installing it into an existing project changes nothing.

- [ ] **Step 8: Run both bootstrap verification scripts**

Run: `bash <scratchpad>/verify-bootstrap-prepush.sh`
Expected: every line `OK`, exit 0.

Run: `bash <scratchpad>/verify-bootstrap-baseline.sh`
Expected: still exit 0 — pre-commit behaviour is unchanged.

- [ ] **Step 9: Install the pre-push in this repo**

Run: `bash bootstrap/bootstrap.sh . --refresh-system`
Expected: `[REFRESH] .claude/hooks/pre-push (installed; was missing)`.
Then `git status` must show `.claude/hooks/pre-push` as a new untracked file and
`.gitattributes` gaining `.claude/hooks/pre-push text eol=lf`.

This closes the gap flagged in the header note: from here on, this branch is
gated at push time by the very hook it is adding.

- [ ] **Step 10: Commit**

Use the `commit-moji` skill. Stage the bootstrap change together with the
installed hook and the LF pin — they are one logical change.

```bash
git add bootstrap/bootstrap.sh .claude/hooks/pre-push .gitattributes
```

---

## Task 5: Document `SB_GATE` in the shipped conf and the two mirrors

**Files:**
- Modify: `bootstrap/payload/second-brain.conf`
- Modify: `hooks/session-reminder.sh` (header comment only)
- Modify: `bootstrap/payload/workflows/second-brain.yml` (header comment only)

- [ ] **Step 1: Add the `SB_GATE` section to the shipped conf**

`bootstrap/payload/second-brain.conf` documents one key per section, each
commented out so the built-in default applies. Append, after the
`SB_EXCLUDE_PATTERN` section:

```
# --- SB_GATE ----------------------------------------------------------------
# WHERE the blocking check runs. Unlike the three keys above (which decide WHAT
# counts as a source change), this one decides WHEN the answer blocks you.
#
#   commit  (default) -- the git pre-commit hook rejects a commit that changes
#                        source without a docs/second-brain/ or CLAUDE.md
#                        change. Tightest feedback loop; one commit at a time.
#
#   push              -- the pre-commit degrades to a non-blocking notice and
#                        the git pre-push hook becomes the gate, checking the
#                        WHOLE branch (merge-base with the remote's default
#                        branch .. the pushed commit) -- the same range the CI
#                        backstop checks.
#
# Choose 'push' when work arrives as multi-commit plans: a per-commit gate then
# forces either a doc-touch or documenting an intermediate state that a later
# commit overturns. The trade-off is a looser local loop -- source can sit
# undocumented across several commits, and only the push (or CI) says so.
#
# An unrecognised value falls back to 'commit'. The Stop-hook reminder and the
# CI workflow ignore this key by design: the reminder is advisory, and CI is
# already branch-level, i.e. it is already the push-mode check.
#
#SB_GATE=commit
```

Also update the file's opening paragraph, which says "This is the ONE place to
tune what counts as a 'source change'": it is now also the one place to tune
*when* the check blocks.

- [ ] **Step 2: Note the exemption in the Stop hook**

In `hooks/session-reminder.sh`, extend the header comment block that names the
mirrored files:

```
# This hook deliberately does NOT read SB_GATE: it is advisory (it never
# rejects anything) and it answers a different question -- uncommitted drift at
# session end, before anything is staged. Its behaviour is identical in both
# gate modes.
```

and change the "Keep the defaults … byte-identical with
bootstrap/payload/git-pre-commit and bootstrap/payload/workflows/
second-brain.yml (ADR 0002)" sentence to also name
`bootstrap/payload/git-pre-push`.

- [ ] **Step 3: Note the exemption in the CI workflow**

In `bootstrap/payload/workflows/second-brain.yml`, extend the header comment:

```
# This workflow ignores SB_GATE. It already checks the full PR diff, which is
# exactly what SB_GATE=push checks locally -- so in 'push' mode CI and the
# pre-push hook answer the same question over the same range, and in 'commit'
# mode CI remains the branch-level backstop it has always been.
```

and add `bootstrap/payload/git-pre-push` to the "keep mirrored with" list.

- [ ] **Step 4: Verify the comment-only changes changed no behaviour**

Run: `bash <scratchpad>/verify-gate-precommit.sh`
Run: `bash <scratchpad>/verify-pre-push.sh`
Run: `bash <scratchpad>/verify-bootstrap-prepush.sh`
Expected: all three exit 0.

Then confirm the Stop hook still runs clean:

```bash
printf '{"stop_hook_active": false}' | bash hooks/session-reminder.sh
```

Expected: either no output (tree clean or docs staged) or the single-line
`{"decision":"block",…}` JSON — never a shell error.

- [ ] **Step 5: Commit**

Use the `commit-moji` skill.

```bash
git add bootstrap/payload/second-brain.conf hooks/session-reminder.sh bootstrap/payload/workflows/second-brain.yml
```

---

## Task 6: Update the skill, the README and the generated CLAUDE.md block

**Files:**
- Modify: `skills/update/SKILL.md` — the "Hook exclusions and legitimate
  bypasses" section
- Modify: `README.md`
- Modify: `bootstrap/payload/claude-md-block.md`

- [ ] **Step 1: Add `SB_GATE` to the skill's conf section**

In `skills/update/SKILL.md`, after the `SB_EXCLUDE_PATTERN` bullet in the
"Hook exclusions and legitimate bypasses" section, add:

```markdown
- `SB_GATE` — **when** the check blocks, not what it matches. `commit`
  (default) rejects at commit time; `push` makes the pre-commit advisory and
  moves the block to a pre-push hook that checks the whole branch. Propose
  `push` when the project's work arrives as multi-commit implementation plans:
  a per-commit gate there produces doc-touch or documentation of intermediate
  states. It does **not** reduce what must eventually be documented — it moves
  the deadline from "this commit" to "before this branch is pushed", so this
  skill still has to run, just once per branch instead of once per commit.
```

- [ ] **Step 2: Reframe the bypass guidance**

The section currently offers two `--no-verify` reasons ("a WIP commit on a
private branch that will be squashed later" and "a doc-only follow-up commit
made immediately after the source commit it documents"). Keep both, and add:

```markdown
If a project keeps reaching for `--no-verify` because its commits arrive in
batches, that is not a bypass problem — it is the wrong gate timing. Propose
`SB_GATE=push` instead: it makes those commits legal by design rather than by
exception, and keeps `--no-verify` meaning what it should (a rare, deliberate
one-off).
```

- [ ] **Step 3: Update the README**

Three edits:

1. The file tree (`bootstrap/payload/` block) gains
   `git-pre-push  # the git pre-push hook source (blocking gate in SB_GATE=push)`.
2. The numbered bootstrap description ("3. installs the git `pre-commit` into a
   committed, configurable hooks dir …") says both hooks are installed, and that
   the pre-push is inert unless `SB_GATE=push`.
3. The `.second-brain.conf` paragraph ("one file, read by all three enforcement
   points") gains a short **Gate timing** subsection with the two modes, the
   default, the trade-off, and a pointer to ADR 0009. "Three enforcement points"
   becomes four wherever it appears.

- [ ] **Step 4: Update the generated CLAUDE.md block**

`bootstrap/payload/claude-md-block.md` is what every destination gets in its
own `CLAUDE.md`, and its "Strict Commit Rule" is written as if the gate were
always per-commit. Make it mode-aware without making it longer than it is:

```markdown
**Strict Commit Rule**
Commits touching code **MUST** stage an update to `docs/second-brain/` **or
this file**. (If the project sets `SB_GATE=push` in `.second-brain.conf`, the
requirement applies to the branch rather than to each commit — the pre-push
hook checks the whole branch diff.) If rejected: 1. Run skill -> 2. Stage docs
-> 3. Retry. Never use dummy updates.
```

Keep every other line of the block byte-identical: `--refresh-system` rewrites
this block in every destination, so gratuitous rewording churns other people's
`CLAUDE.md`.

- [ ] **Step 5: Verify the block refresh is clean**

Run: `bash bootstrap/bootstrap.sh . --refresh-system`
Then: `git diff CLAUDE.md`
Expected: only the "Strict Commit Rule" paragraph changed in this repo's own
`CLAUDE.md` — proof the marker-scoped rewrite still works and touched nothing
else.

- [ ] **Step 6: Commit**

Use the `commit-moji` skill.

```bash
git add skills/update/SKILL.md README.md bootstrap/payload/claude-md-block.md CLAUDE.md
```

---

## Task 7: Second Brain pass — architecture, testing, ADR 0002 amendment

**Files:**
- Modify (via `second-brain:update`): `docs/second-brain/architecture.md`,
  `docs/second-brain/testing.md`, `docs/second-brain/patterns.md`,
  `docs/second-brain/adr/0002-triple-mirrored-enforcement.md`,
  `docs/second-brain/adr/0009-configurable-gate-timing.md`

- [ ] **Step 1: Run the skill**

Invoke `skill: "second-brain:update"`. Facts it must route:

- **architecture.md** — there are now **four** mirrored enforcement points, not
  three: the bootstrapped `pre-commit`, the bootstrapped `pre-push` (new), the
  plugin's Stop hook, and the CI workflow. The bootstrap scaffolds and refreshes
  two hooks; the LF pin and the shadow warning cover both. The gate's unit of
  enforcement is selectable per repo via `SB_GATE`.
- **testing.md** — add the new deterministic verification cases to the existing
  list: `SB_GATE` parsing (absent / `commit` / `push` / unknown-falls-back);
  pre-commit notice-instead-of-reject in `push` mode; pre-push rejecting a
  source-only branch, accepting once docs are in the branch range, still seeing
  docs from an earlier push of the same branch (the merge-base anchor), ignoring
  branch deletions, staying inert in `commit` mode, and skipping with a notice
  when no anchor resolves; bootstrap installing/injecting/refreshing/LF-pinning
  `pre-push` symmetrically to `pre-commit`. Extend the existing ADR-0002 mirror
  invariant check to four files.
- **patterns.md** — the marker-block convention is now per-hook
  (`SECOND BRAIN SYSTEM <hook-name>`), and the install/inject/refresh helpers
  are parameterised by hook name; a future hook is added by dropping a
  `bootstrap/payload/git-<name>` file and one `install_or_inject_hook` /
  `refresh_hook` call.
- **ADR 0002** — amend the Consequences: the mirror is four files, and the
  "fast local feedback at commit time" property is now mode-dependent. Reference
  ADR 0009. Do not rewrite the Decision — 0002 stands, 0009 extends it.
- **ADR 0009** — created in Task 1; verify it is still accurate against what
  was actually built, and that it records AD-3 (merge-base anchor, not the
  incremental range) and AD-4 (fail-open when no anchor resolves) explicitly.
  Those two are the non-obvious parts a future reader will question.

- [ ] **Step 2: Verify the docs match reality**

Read the diff. Every claim must be checkable against a file in this branch:
four enforcement points, two installed hooks, one conf key with two values.
If the skill wrote something the code does not do, fix the docs, not the memory.

- [ ] **Step 3: Commit**

Use the `commit-moji` skill.

```bash
git add docs/second-brain/
```

---

## Task 8: Version bump and full-branch verification

**Files:**
- Modify: `.claude-plugin/plugin.json`

- [ ] **Step 1: Bump the plugin version**

`1.0.0` → `1.1.0`. Minor: a new, backwards-compatible feature —
`SB_GATE` is absent from every existing destination and the default preserves
today's behaviour exactly.

```json
{
  "name": "second-brain",
  "version": "1.1.0",
```

Also extend the manifest `description` so it names the pre-push hook alongside
the pre-commit — the description is what `/plugin` shows.

- [ ] **Step 2: Re-run every verification script**

```bash
bash <scratchpad>/verify-gate-precommit.sh
bash <scratchpad>/verify-pre-push.sh
bash <scratchpad>/verify-bootstrap-baseline.sh
bash <scratchpad>/verify-bootstrap-prepush.sh
```

Expected: four exit-0 runs, no `FAIL` lines. Paste the output into the task
report — a claim of "all green" without it is not evidence.

- [ ] **Step 3: Verify the branch satisfies its own new gate**

```bash
git diff --name-only "$(git merge-base origin/main HEAD)" HEAD
```

Expected: the list contains at least one `docs/second-brain/…` path (Tasks 1 and
7 put several there). If it does not, the branch is not done — go back to
Task 7, do not push.

- [ ] **Step 4: Commit and push**

Use the `commit-moji` skill for the version bump, then push. The pre-push hook
you just built runs against your own branch: a clean push is the acceptance
test.

```bash
git add .claude-plugin/plugin.json
```

Expected on push: no `PUSH REJECTED` banner. If it fires, it is right and you
are wrong — run `second-brain:update`, commit, push again.

- [ ] **Step 5: Confirm CI is green**

Both workflows must pass on the PR: `Second Brain docs check` (branch diff
contains docs — unchanged logic, and it should agree with your pre-push hook)
and `Plugin version bump check` (runtime paths changed, version bumped).

---

## Task 9: Roll out to the consuming project (separate repo)

This task happens in `C:\Users\alessio.gilardi\PycharmProjects\Personal\guidami-ai-patente`,
not here. It needs no plugin change — only the newly released plugin.

**Files (in that repo):**
- Modify: `.second-brain.conf`
- Modify: `.claude/rules/commits.md`

- [ ] **Step 1: Update the plugin and refresh the repo's system files**

In that project: `/plugin marketplace update`, then `/second-brain:refresh`.
Expected: `[REFRESH] .claude/hooks/pre-commit (block between markers)` and
`[REFRESH] .claude/hooks/pre-push (installed; was missing)`.

- [ ] **Step 2: Opt into push-time gating**

Append to that repo's `.second-brain.conf`:

```
SB_GATE=push
```

- [ ] **Step 3: Resolve the rule conflict this exposes**

`.claude/rules/commits.md` there forbids `--no-verify` (a commit-moji Hard
Rule), while its plans instruct the agent to satisfy the per-commit gate on
every task — a contradiction with no legal way out. With `SB_GATE=push` the
contradiction disappears; record why, so nobody reintroduces it:

```markdown
## Second Brain gate — branch-level, not per-commit

This repo sets `SB_GATE=push` in `.second-brain.conf`: the pre-commit hook only
warns, and the blocking check runs at push time over the whole branch diff.

Task-level commits inside a `docs/superpowers/plans/` plan therefore do **not**
each need a `docs/second-brain/` update, and `--no-verify` stays forbidden —
there is no longer any reason to reach for it. What is still required is one
real `second-brain:update` pass before the branch is pushed; the pre-push hook
(and the CI backstop) will reject the branch without it.
```

- [ ] **Step 4: Verify against a scratch branch**

In that repo, on a throwaway branch: commit a source-only change (expect the
`SB_GATE=push` notice, commit succeeds), try to push (expect `PUSH REJECTED`),
run `second-brain:update`, commit, push (expect success). Then delete the
branch.

- [ ] **Step 5: Commit**

Use the `commit-moji` skill in that repo, staging `.second-brain.conf` and
`.claude/rules/commits.md`. Note that `.claude/` and `.second-brain.conf` are
both in the default denylist, so this commit is docs-neutral and passes either
way.

---

## Self-review notes

- **Coverage** — every design decision AD-1…AD-8 maps to a task: AD-1/AD-2 →
  Task 1; AD-3/AD-4 → Task 3; AD-5 → Task 1; AD-6 → Task 5; AD-7 → Tasks 3+4;
  AD-8 → Task 1 step 7.
- **Names used consistently across tasks** — `SB_GATE`, `_sb_gate`, `_sb_anchor`,
  `hook_markers`, `hook_is_ours <file> <begin>`, `payload_hook_block <file>
  <begin> <end>`, `inject_hook_block <hook> <payload> <begin> <end>`,
  `refresh_hook_block <hook> <payload> <begin> <end>`,
  `install_or_inject_hook <name>`, `refresh_hook <name>`.
- **Known fail-open** — AD-4 (no resolvable anchor) and `git push --no-verify`.
  Both are covered by the CI backstop, which is unaffected by `SB_GATE`.
- **Not in scope** — introducing a test framework (`testing.md` explicitly
  defers it), sharing the check between the four implementations (ADR 0002
  rejected that and this plan does not revisit it), and any change to what
  counts as source or documentation.
