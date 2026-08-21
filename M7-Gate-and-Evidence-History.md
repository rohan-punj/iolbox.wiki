# M7 Gate and Evidence History

*Distilled from (all history-only, recovered via `git show HEAD~1:<path>` — these files were removed from the public repo by the repo-hygiene commit `6676cc3`): `docs/macos-m7-result.md` (802-line gate ledger), `docs/macos-m7-phase8-handoff.md`, `docs/macos-m7-phase6-handoff.md`, `docs/macos-m7-phase5-handoff.md`, `docs/macos-m7-phase7-mature-reverify.md`.*

This page exists because the raw per-phase evidence, hardware logs, and
handoff documents behind M7 (the macOS Apple-Silicon `native-arm64` track)
were deliberately removed from the public repo — they were AI-session
scaffolding and hardware-run transcripts, not something a learner-tool
audience needs to read. What follows is the durable shape of what M7 actually
validated, what it didn't, and — most important — that the feature currently
shipping (`auto` preferring `native-arm64`) was never a *mechanical* pass. It
is an explicit, disclosed owner override on top of a `NO-PROMOTE` gate ledger.
If you need the raw numbers behind any claim below, they no longer live in
this repo; they lived in `docs/macos-m7-result.md` and its sibling
`m7-evidence/` tree before that commit, and are only reachable via git
history now (`git show HEAD~1:docs/macos-m7-result.md`, etc.).

## The evidence-discipline standard this ledger enforces

The ledger is built on one rule, repeated everywhere in it: **an unrun check
is `UNEVALUATED`, not a pass.** Four verdicts only — `PASS`, `FAIL`,
`UNEVALUATED`, `BLOCKED` — and:

- A row whose only support is a handoff's narrative claim is `UNEVALUATED`,
  however confident the narrative is. "No gate may cite only a prose
  summary."
- Evidence that exists only on the physical Mac and was never copied into the
  repository cannot close a row.
- A missing metric is `UNEVALUATED`, never zero.
- A completed run that exceeds an approved threshold is `FAIL`, and forces
  the ledger-level outcome to `NO-PROMOTE`. It cannot be softened to "HOLD"
  or "insufficient sample" after the fact.
- A later owner waiver is recorded as an *override*, sitting beside the
  mechanical computation — it never mechanically re-scores a row to `PASS`.

This is the standard [Working-on-This-Repo-AI-Sessions](Working-on-This-Repo-AI-Sessions.md)
points back to as the worked example of the project's evidence norm.

## What M7 actually was

M7 built the `native-arm64` profile: a second, real arm64 payload
(supervisor, VPCS, tool packs) for Apple Silicon Macs, running Cisco IOL
through `qemu-user` instead of Rosetta. It ran as eight phases (Phase 0
through Phase 8), each with its own evidence directory under
`docs/m7-evidence/`, plus a formal gate-ledger recomputation at Phase 7
(`docs/macos-m7-result.md`) reviewed adversarially by Codex `gpt-5.6-sol`
before being treated as final.

## Phase-by-phase summary

| Phase | What it covered | Result | Caveats / waivers |
|---|---|---|---|
| **Phase 0** | Freezing the physical target, source commit, test fixtures, and Phase-6 thresholds before execution began | Mostly PASS, one contract-level **FAIL**: a key four-node test fixture's hash was swapped mid-Phase-5 without the pre-approval the plan required | The fixture swap taints every four-node/multi-link result measured on the replacement fixture — doesn't make them untrue, but they don't close the frozen fixture's gate |
| **Phase 1** | Native arm64 build and live execution (supervisor tests, hello handshake, tap/AF_PACKET/capture lifecycle) | **15/15 PASS**, all with real in-repo raw artifacts | Clean phase — no caveats |
| **Phase 2** | Translation-correctness rehearsal (qemu-user smoke, 30-minute soak, alternate translator) | 2 PASS, 1 **BLOCKED** | FEX-Emu was evaluated as an alternative to qemu-user and found to have no install path on this guest — legitimately blocked, not a failure |
| **Phase 3** | Package/provision/bake-off — picking qemu-user as the shipped translator | **6/6 PASS** | Selection was made on real repeated cold-boot/provisioning runs, not a single sample |
| **Phase 4** | Real M1–M6 launcher integration on hardware (forced profiles, auto selection, fallback, recovery from kills) | 7 PASS, 8 **UNEVALUATED** | The UNEVALUATED rows are mostly "the thing that was tested isn't quite the thing the row asked for" — e.g. a "persisted choice survives restart" row whose artifact shows the machine was already running, so no restart was actually exercised |
| **Phase 5** | Authoritative browser/sync/console/capture/VPCS/NAT/capacity/soak matrix | 5 PASS, 1 **FAIL** (owner-waived), 6 UNEVALUATED | Four-node capacity hard-walled 2/2 in the post-soak position — a real, reproduced result, not a gap. The owner waived it as "a known Mac-specific hardware-capacity limit," letting Phase 5 close |
| **Phase 6** | Same-Mac Rosetta-vs-native A/B threshold comparison (boot time, CPU, RSS, packet loss, memory pressure) | **0 PASS, 12 UNEVALUATED** | The lightweight harness used here was a pure recorder — it collected JSON but computed no medians, deltas, or threshold verdicts, and most rosetta-arm samples were n=1 against a required n≥3. Every threshold "verdict" in the original Phase 6 handoff was computed by hand in prose, which the ledger's own rule refuses to accept as a citation |
| **Phase 7** | Promotion mechanics, legal hygiene, and a targeted re-measurement of the weakest Phase 6 cells with the *mature* Go test harness | 0 PASS, 3 UNEVALUATED (ledger-integrity rows), plus 3 targeted re-measurements below | Produced the ledger itself and the headline verdict |
| **Phase 8** | First-tag readiness after the gate closed: wiring native-arm64 into the CI release pipeline, and redistributing qemu-user (see [macOS-Lima-Platform-Notes](macOS-Lima-Platform-Notes.md)) | Real CI-adjacent validation, not part of the frozen 66-row ledger | Closed three concrete gaps — see below |

## Phase 7's targeted re-measurements — where the two profiles diverge

Rather than trust Phase 6's under-powered harness, Phase 7 re-ran the three
weakest cells with the same mature test tooling used for Phase 4's hardware
harness:

- **Rosetta router console, two-node:** did **not** reproduce the Phase-6
  stall. PASS 3/3 under the mature harness. This was reclassified as a defect
  in Phase 6's own console-reading code, not a product defect.
- **Four-node capacity, native-arm64:** **PASS 4/4**, clean, real headroom
  (~2.15 GiB free after the guest).
- **Four-node capacity, rosetta-amd64 (standalone, no prior soak):** **hard
  wall, FAIL 0/2.** All four IOL processes stayed alive (ruling out an OOM
  kill), but two of four consoles never progressed past their first output
  line, and the Go test driver hit a WebSocket EOF. This is scored `FAIL`
  deliberately — the frozen decision rule says a completed run exceeding an
  approved threshold is `FAIL`, full stop, and "later inconvenience... cannot
  downgrade a failure." A disclosed confound (the rosetta run used an
  older-vintage payload than the native run, and the failure signature
  matches bugs already fixed at HEAD) narrows the *scope* of the claim — this
  establishes that the older rosetta artifact hard-walls at four nodes on
  this Mac, not that Rosetta itself categorically cannot — but does not
  change the FAIL verdict.

## The mechanical outcome, and the honest gap between that and what shipped

**Mechanical outcome of the frozen 66-row ledger: `NO-PROMOTE`.** Tally: 35
PASS · 1 FAIL · 1 BLOCKED · 29 UNEVALUATED. This holds under multiple
independent sufficient conditions — the waived four-node capacity FAIL, the
Phase 7 rosetta four-node FAIL, and (even if both were vacated) 29
UNEVALUATED rows would still put the best reachable outcome at `HOLD`, never
`PROMOTE`. An adversarial review by Codex `gpt-5.6-sol` argued the outcome
should be scored `HOLD` instead of `NO-PROMOTE` (on the theory that neither
FAIL cites a canonically-filed artifact); the ledger's author accepted parts
of that critique but rejected the conclusion, on the grounds that letting
missing paperwork soften an *observed* failure inverts what the evidence rule
is for. Either way, **PROMOTE was never reachable** — both readings agree on
that.

**Native-arm64 shipped as the `auto` default anyway, on 2026-08-20, by
explicit owner override** (`e2ffe34`, later carried through the merge to
`main`), not by a mechanical gate pass. The plan document that defines the
gate contract explicitly reserves this authority for the owner — "a separate,
explicit sign-off after the owner has personally reviewed the actual measured
results" — as a distinct thing from a mechanical `PROMOTE`, and the ledger
itself is careful never to blur the two. The rationale on record: the one
real FAIL was confined to the rosetta fallback arm (which remains available,
unremoved), every gate the native-arm64 arm was able to reach was clean, and
the four-node gap was symmetric across both arms rather than native-specific.
The owner additionally **personally validated a running native-arm64 build
through its GUI**, which is how two real console UX bugs (cursor editing
within a recalled history line, a spurious blank line on empty Enter) were
found and fixed same-session — neither had been caught by any automated run.

## Phase 8 — closing the gap between "validated by hand on one Mac" and "released"

Phase 8, the last phase before the repo-hygiene cut that motivated this wiki,
closed three concrete gaps left after the gate ledger and the owner override:

1. **A real CI run** actually exercising the `--bundle-guest-qemu` build path
   (previously validated only by hand from a `git archive` export approximating
   what CI does — which is how a build-breaking bug in the executable-bit
   guard was caught before it ever reached real CI).
2. **A real assembled two-payload archive**, run through the actual
   `pack-release.sh` + `release-layout-test.sh` pipeline rather than just the
   inner arm64 payload in isolation.
3. **A real corresponding-source asset**, `iolbox-macos-arm64-corresponding-source.tar.gz`
   (207 MB, 9 packages), actually built and confirmed against each package's
   `.dsc`, plus a genuine two-node IOL hardware ping test through the
   redistributed translator end to end.

Two more real hardware-only bugs were found and fixed in the same pass: a
`pack-native.sh` guard that would have silently failed every CI release build
by testing the wrong file's executable bit, and a `dpkg-query` architecture
qualification bug that broke every *re-run* of native-arm64 provisioning
(though not the first run) with a misleading drift error.

## Reading this honestly

Nothing above should be read as "M7 was broken" — Phases 1–3 are clean, real
hardware validated two- and four-node native-arm64 IOL traffic multiple
times, and every UNEVALUATED row reflects evidence that was either never
copied into the repo or never captured in the first place, not a failed
check. But it should also not be read as "M7 passed a gate." It didn't. What
shipped is the result of an owner who read the actual measured results,
understood exactly which rows were unproven, and decided the risk was
acceptable — recorded as such at every step rather than smoothed over. That
is the discipline this repo expects; see
[Working-on-This-Repo-AI-Sessions](Working-on-This-Repo-AI-Sessions.md).
