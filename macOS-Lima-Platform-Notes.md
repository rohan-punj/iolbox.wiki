# macOS / Lima Platform Notes

*Distilled from `docs/macos-arm64-plan.md`, `docs/macos-native-arm64-qemu-redistribution-plan.md`, `docs/macos-release-native-arm64-plan.md`, and `docs/macos-auto-profile-existing-machine-fix.md` — all now history-only, removed from the public tree once this page absorbed their durable content (`git show <pre-removal-commit>:<path>` to recover any of them).*

iolbox has no macOS-native VM layer of its own. On Apple Silicon it hands the
Linux runtime off to a user-installed [Lima](https://lima-vm.io/) VM and drives
it with a dependency-free Go launcher. Two independent *profile families* exist
for that VM, and this page explains why both exist and how a Mac decides
between them.

## Why two profile families

**Rosetta profiles (`debian13` default, `jammy` compatibility).** The original
Apple Silicon plan (M0, proven on real hardware) found that the *existing,
unmodified* linux/amd64 supervisor+VPCS payload runs correctly inside an arm64
Lima VZ guest under Apple's Rosetta-for-Linux translation — no arm64 port of
anything was required for a working release. The catch is a specific
compatibility wall: Rosetta on macOS 13.5 aborts every amd64 binary under a
6.8-series guest kernel on `AT_RSEQ_ALIGN` (auxv type 28), while a 5.15-series
kernel works. So the guest is pinned to a kernel line, not just an Ubuntu/Debian
release, and the launcher runs a loader canary
(`/lib64/ld-linux-x86-64.so.2 --version`) before every install and start —
a failed canary is a hard, actionable error, never a silent degrade.

**`native-arm64`.** A later track (M7) built a *real* second payload: arm64
builds of the supervisor, VPCS, and tool packs, running as native code with no
Rosetta involved. The one thing that still can't be arm64 is Cisco IOL itself
— nobody ships an aarch64 IOL — so `native-arm64` runs x86_64 IOL through
**qemu-user** *inside the Lima guest*, instead of relying on Apple's Rosetta.
This removes the Rosetta/kernel coupling entirely for everything except the
IOL binary, and it was validated on real hardware to boot two- and four-node
IOL labs with clean bidirectional traffic (see
[M7-Gate-and-Evidence-History](M7-Gate-and-Evidence-History.md) for how that
was measured and the caveats attached to it).

## Why native-arm64 carries its own qemu-user translator

The guest could instead `apt-get install qemu-user-static` at provisioning
time — early native-arm64 provisioning did exactly that. The owner decided to
change this because **iolbox is a learner tool**: an archive that works
offline and reproducibly for a student matters more than minimizing what
iolbox ships, and if iolbox is going to depend on GPL'd QEMU either way, doing
so as a deliberate, fully-compliant redistribution is the more honest posture
than leaning on "the guest fetched it, not us."

Two corrections came out of implementing this:

- The two packages originally on record (`qemu-user-static`,
  `binfmt-support`) don't actually contain a translator in Debian 13/trixie —
  `qemu-user-static` is an empty transitional package there. The real
  emulator is in `qemu-user` (64 MB), pulled in silently by `apt`. The
  redistribution bundle had to be corrected to the real 12-package dependency
  closure (translator + the amd64 runtime libraries the translated IOL binary
  links against: glibc, libgcc, OpenSSL, zlib, etc.), pinned against a
  `snapshot.debian.org` timestamp matching the guest image's own build date
  so `Multi-Arch: same` versions agree by construction.
- Bundling makes **package installation** offline, not the whole profile:
  Lima still downloads the digest-locked Debian cloud image on first run. The
  accurate claim is that native-arm64 provisioning no longer depends on
  Debian's mirrors being reachable, and no longer breaks when a trixie point
  release moves `libc6` out from under a pinned guest — which for a learner
  tool is arguably the bigger win over "offline" as a checkbox.

Full GPL treatment ships alongside the bundle: Debian's own per-package
copyright files, the license texts they reference (not present on a bare
archive), and a published corresponding-source release asset
(`iolbox-macos-arm64-corresponding-source.tar.gz`) rather than a bare pointer
at Debian's servers. See `packaging/macos/guest-assets/REDISTRIBUTED-PACKAGES.md`
for the shipped inventory and
[Install-Providers-and-Legal](Install-Providers-and-Legal.md) for the
higher-level legal summary.

## `auto` profile selection — why it prefers native, and why existing installs don't move

Once both profile families exist in one archive, `iolbox start` (no
`--profile` flag) has to pick one. The rule, as an ADR-style decision:

- **On a qualifying Apple Silicon Mac with no existing iolbox Lima machine**,
  bare `auto` prefers `native-arm64`. This is the promoted default for fresh
  installs — it's the mechanism the whole native-arm64 track exists to reach.
- **If a Lima machine for an existing profile already exists** (e.g.
  `iolbox-debian13` from an earlier Rosetta install) **and no native machine
  exists yet**, `auto` keeps the user on their existing profile instead of
  silently resolving to native. This was shipped as a deliberate fix to a real
  regression: the naive version of "auto prefers native" derived the Lima
  machine name purely from the resolved profile, with no awareness that a
  differently-named machine already existed. An upgrading user running plain
  `./iolbox start`/`upgrade` would have been silently pointed at a
  nonexistent `iolbox-native-arm64` VM — `upgrade` hard-failing outright, or
  `start` quietly building a *second* VM and orphaning the first, along with
  whatever guest-local state (license/host-identity attestation, image cache)
  wasn't on a synced host path.
- **No new CLI flag was added for this.** The reasoning: the opt-in mechanism
  already exists and is richer than a flag would be — `--profile
  native-arm64` (or `IOLBOX_PROFILE=native-arm64`) already runs a
  **fail-closed** preflight (an explicit request that can't be satisfied
  errors instead of degrading), already **persists** the choice so every
  later bare `auto` run honors it, and is already documented and tested. A
  parallel `--migrate-to-native` flag would mean the same thing through a
  second, redundant control surface, with its own precedence rules to
  maintain against the persisted choice. Rejected as unnecessary machinery for
  a distinction the existing flag already draws correctly.
- A subtlety worth remembering if this logic is touched again: a Lima machine
  **name** is not proof of its profile — a user can point `--machine` at any
  name paired with any `--profile`. The fix keys off the host's structural
  attestation file (what a machine was actually provisioned as), not off name
  pattern-matching, specifically to avoid staging native guest scripts into a
  VM that's actually still running the Rosetta profile.

## Practical summary

| Question | Answer |
|---|---|
| Which Lima guest OS/kernel is used | `debian13` default (pinned `6.12.101+deb13-cloud-arm64`); `jammy` compatibility (pinned 5.15 line) |
| What runs the amd64 payload on those | Apple's own Rosetta-for-Linux, gated by a mandatory loader canary |
| What's different about `native-arm64` | Real arm64 supervisor/VPCS/tool-pack binaries; only IOL itself is translated, by bundled qemu-user |
| Why bundle qemu-user instead of apt-fetching it | Offline-reliable, reproducible provisioning for a learner tool; full GPL compliance taken on deliberately |
| What picks native vs. Rosetta on a fresh Mac | `auto`, promoted to prefer native-arm64 on qualifying hardware |
| What happens to an existing Rosetta install | `auto` keeps it on its existing profile; migration is opt-in via `--profile native-arm64` |
