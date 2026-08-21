# Working on This Repo: Notes for a Future AI Coding Session

*Distilled from: `CONTRIBUTING.md`, this repo's own commit history (`git log --oneline`), and the evidence-discipline standard embedded throughout the M7 gate ledger (`docs/macos-m7-result.md`, history-only — see [M7-Gate-and-Evidence-History](M7-Gate-and-Evidence-History.md) for its full worked example). This page is grounded in patterns actually visible in this repo's history, not generic agent-workflow advice.*

If you're an AI coding session picking up work here, the fastest way to work
the way this project already works is to look at how the last few dozen
commits are shaped, not to invent your own process. Two patterns show up
consistently enough to treat as house style.

## Work is scoped into phases/slices with names, not just tickets

Commit messages here are not generic — they name the phase and the slice
inside it:

```
M7 Phase 5: fix item-2 multi-link missing R2 enable; document soak-duration deviation
M7 Phase 4: fix three more real defects found running the first live scenario
docs: M7 Phase 5 handoff -- exit criterion not met, one real capacity finding
docs: record owner waiver of Phase 5 capacity finding, close Phase 5
```

Reading a stretch of this history top to bottom tells a story: a phase opens
with a plan document, gets implemented in small dated commits (often
`fix:`-prefixed as real hardware defects turn up), closes with a `docs:
... handoff` commit that honestly states what did and didn't get exercised,
and — where a phase doesn't cleanly pass — an explicit follow-up commit
records what the owner decided about the gap (`docs: record owner waiver of
Phase 5 capacity finding, close Phase 5`). Milestones are named `M0`–`M7`;
phases inside a milestone are numbered; branches are named after what they
do (`fix/auto-profile-existing-machine`, `feat/release-native-arm64`,
`luna/qemu-redistribution`), each usually in its own worktree.

If you're picking up a task here, look for whether it's a phase inside an
existing milestone (continue the numbering and the handoff-doc habit) or a
standalone fix (a `fix/<name>` branch with its own design note if it's
non-trivial, same as `docs/macos-auto-profile-existing-machine-fix.md` was
for a launcher regression).

## Plan → adversarial review → implement → gate

The design docs behind any non-trivial change in this repo (the ones still
on disk under `docs/macos-*-plan.md`, and the ones only reachable through
history now) follow a consistent shape: a written plan, an adversarial review
by a second model (this repo's convention names Codex `gpt-5.6-sol` at medium
reasoning effort) *before* the plan is treated as final, then implementation,
then a gate — a document that checks the implementation against what was
promised, with raw evidence, not prose.

The review step isn't cosmetic. Every plan-level document in this repo's
history that went through it records what changed as a result — real
blockers found (a missing dependency-closure package, an unpinned
Multi-Arch version-lock risk, a build artifact that would have silently
leaked into the wrong release channel), and, just as importantly, what the
author disagreed with and why, recorded rather than silently overridden. If
you write a plan-level document for a non-trivial change here, that's the
bar: get it reviewed adversarially, and write down both what you accepted
and what you pushed back on.

## The evidence-discipline norm: UNEVALUATED is not a pass

This is the single most important norm in this repo, and it's worth stating
in the exact words the M7 gate ledger uses, because a future AI session is
exactly the kind of author who might reach for the opposite instinct
("state confidently that it works based on the design"):

> **An unrun check is UNEVALUATED, not a pass.**

Concretely, from that ledger's own scoring rules:

- A claim whose only support is a handoff document's prose is `UNEVALUATED`,
  no matter how confident the prose sounds. "No gate may cite only a prose
  summary."
- Evidence that exists only on a physical test machine and was never copied
  into the repository does not close anything.
- A missing measurement is `UNEVALUATED`, never assumed to be zero or
  passing.
- A completed run that fails an approved threshold is scored `FAIL`
  immediately and cannot later be softened to "insufficient sample" or "an
  edge case" — later inconvenience doesn't get to downgrade an observed
  failure.
- An owner's decision to proceed anyway (a waiver, an override) is recorded
  *beside* the mechanical result, never as a retroactive rescoring of it.

[M7-Gate-and-Evidence-History](M7-Gate-and-Evidence-History.md) is the full
worked example of this discipline in practice: a track that measured mostly
clean results but also two genuine failures and 29 unevaluated rows out of
66, was scored mechanically as `NO-PROMOTE` on exactly that basis, and then
shipped anyway — but only because the owner read the actual gap list and
made an explicit, disclosed call, not because anyone rounded the ledger up.
That's the standard: state what actually ran, state what didn't, and let the
human make the judgment call the evidence doesn't make for them.

## Practical takeaways for a new session

- Look at `git log --oneline -30` before writing your first commit; match
  the phase-naming and `docs:`/`fix:` conventions already in use rather than
  inventing new ones.
- If you're doing hardware-dependent or otherwise unverifiable work, say so
  explicitly in your handoff rather than implying it passed — "not
  attempted", "UNEVALUATED", and "believed but unverified" are all better
  answers than silence.
- Non-trivial plans get an adversarial review pass before they're final. If
  you don't have access to a second reviewing model, at minimum write the
  plan so a human reviewer can perform that role, and leave room in the
  document to record disagreement rather than only agreement.
- Work in its own worktree/branch per slice — this repo's history shows
  parallel phases and fixes routinely developed in separate worktrees
  (`iolab-m7-phase4-wt`, `iolab-release-native-wt`,
  `iolab-autoprofile-fix-wt`, `iolab-qemu-redist-wt`, and this wiki's own
  `iolab-m7-phase8-wt`), merged back deliberately rather than developed
  in-place on a shared branch.
