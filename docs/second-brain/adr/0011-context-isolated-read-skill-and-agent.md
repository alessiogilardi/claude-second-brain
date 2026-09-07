# ADR 0011: Context-isolated read skill and agent for the Second Brain's read phase

## Status

Proposed

## Context

There is today no ADR about the reader agent at all. Its existence is
noted inside ADR 0003 (hybrid plugin + bootstrap distribution) as one
component among several, so *why reading is delegated to a context-isolated
subagent* has never been written down. This ADR is the first place it is
stated: six documents plus a growing ADR directory would otherwise be
pulled into the caller's context on every consultation.

Separately, the read phase was the odd one out among the Second Brain's
four lifecycle phases: three of the four (`second-brain:update`,
`second-brain:adr`, `second-brain:onboard`) were already skills, while
"read before non-trivial work" was enforced only through a prose mandate
inlined into the consuming project's `CLAUDE.md` — seven always-on lines
in every session, with no manual entry point of its own.

## Decision

Front the Second Brain's read phase with a `second-brain:read` skill that
dispatches the existing read-only `second-brain-reader` subagent, and
reduce the injected `CLAUDE.md` mandate to a single always-on guard
sentence.

## Alternatives considered

- **Keep the prose mandate (status quo)**: asymmetric with the other three
  lifecycle phases, which were already skills, and kept seven lines of
  always-on context in every consuming project's every session.
- **Strengthen only the agent description and delete the paragraph**: same
  context saving as the chosen decision, with zero new surface. Rejected
  because it yields neither a manual entry point nor anywhere to write the
  query protocol; adopted in part, as the strengthened agent description
  delivered alongside this skill.
- **Deterministic hook enforcement**: the strongest guarantee, and
  consistent with ADR 0002's mirrored-enforcement philosophy. Rejected
  because a hook cannot distinguish trivial from non-trivial work, so it
  is either noisy (fires on trivial work too) or useless (fires on
  nothing).

## Consequences

- Two entry points now exist onto one engine (the skill and direct agent
  dispatch). A direct agent dispatch bypasses the skill's protocol but
  matches the previous behaviour exactly — no regression.
- One indirection hop is added, and the skill body's own text lands in
  the caller's context on invocation.
- The skill is named for the action it exists to intercept, so its body
  opens by stating that it does not read the docs itself.
- The guard sentence stays in the always-on `CLAUDE.md` block by design:
  a skill description is one line in a long list, while the block is
  verbatim context every turn. The move does not buy invocation
  reliability, and must not be described as if it did.
- Consumers that never run `/second-brain:refresh` keep the old block,
  which points at an agent that still exists — hence this ships as a
  minor version bump, not a major one.
