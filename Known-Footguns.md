*Distilled from: `docs/iol-ram-and-silent-wedge.md` (in-repo), `docs/macos-m0-result.md` (git history: `git show HEAD~1:docs/macos-m0-result.md`), `docs/macos-m7-phase8-handoff.md` (git history), `docs/build.md`, `docs/protocol.md`. Real bugs cited by commit hash where a fix exists.*

# Known Footguns

Gotchas that were paid for once already, on real hardware or in real CI
failures. Skim, don't read linearly.

---

**256 MB RAM silently wedges IOL, and the supervisor cannot see it.**
Root cause: IOL's own built-in default (`-m` unset) is 256 MB — fine for
15.x images, fatal for modern 17.x. The IOL *process* survives the OOM
(`%SYS-2-MALLOCFAIL`), so `lab.start` returns `ok:true` and the node reports
`running` forever with nothing in supervisor logs or the control protocol.
What to do instead: nothing manual needed now — `node.IOLRAMFor` (in
`supervisor/internal/node/argv.go`) floors every IOL node at 1024 MB and
`lab.load` emits a warning per node it corrected. But the general case (any
other init-time IOS failure — bad startup-config, licensing stall, wrong
arch) still presents as `running`-but-dead; if a node is unresponsive, open
its console — that's the only channel that will tell you.

---

**Rosetta silently core-dumps on newer Linux guest kernels.**
Symptom: every x86_64 binary — even the glibc loader — dies at exec with
`rosetta error: unhandled auxillary vector type 28` inside a Lima VM.
Root cause: Linux kernel ≥ 6.3 emits an `AT_RSEQ_ALIGN` (type 28) auxv entry
that older macOS Rosetta builds (confirmed on macOS 13.5) don't understand.
Ubuntu 22.04 (kernel 5.15) works; Ubuntu 24.04 (kernel 6.8) does not. What to
do instead: pin the Rosetta-path guest to a kernel < 6.3, or gate on a live
canary — `ld.so --version` invoked directly inside the guest reproduces the
failure without needing an IOL image at all, so it can gate provisioning
before any Cisco binary runs.

---

**arm64 Ubuntu multiarch does not serve amd64 packages from `ports.ubuntu.com`.**
Symptom: `dpkg --add-architecture amd64` then `apt update` yields 404s on
every index inside an arm64 guest. Root cause: amd64 packages live on
`archive.ubuntu.com`/`security.ubuntu.com`, not the ports mirror arm64 guests
default to. What to do instead: any arm64 guest provisioner must pin existing
sources to `[arch=arm64]` and add explicit amd64-only source entries pointed
at the regular archive mirrors.

---

**`hello`'s `i386` capability flag can lie on Apple Silicon.**
Symptom: a client sees `i386` in the `hello` response's `features` array and
assumes 32-bit IOL images will run. Root cause: Rosetta is 64-bit-only, so
i86bi images can't execute under it even though the base runtime otherwise
looks capable. What to do instead: the shipped protocol now qualifies this —
Apple Silicon macOS omits `i386` from `features` once its Rosetta canary
qualifies the runtime, rather than advertising a capability it can't honor
(see `docs/protocol.md`'s `hello` verb). Don't assume `features` is
platform-invariant when reading an older client/doc.

---

**`pack-native.sh`'s `--bundle-guest-qemu` guard tested the wrong bit.**
Symptom: a clean `git archive`-based build (approximating what CI's
`actions/checkout` produces) failed to bundle qemu-user even though the
script existed and looked correct. Root cause: the guard checked the
*executable bit* on `fetch-qemu-user.sh`, but every script under
`packaging/macos` is committed mode `0644` and is always invoked via `bash`,
never executed directly — so the guard rejected a tree the build would
otherwise have handled fine. Would have failed every CI release build
silently. Fixed in `92c5635`. What to do instead: don't gate a bundling step
on a script's exec bit when the whole repo's convention is `bash script.sh`.

---

**Unqualified `dpkg-query` breaks every guest re-provision after the first.**
Symptom: a fresh Lima VM provisions fine; re-provisioning the *same* VM (or
any second run) fails with a misleading "image/lock drift" error. Root
cause: the multiarch-version check ran `dpkg-query -W -f='${Version}'
"$package"` unqualified by architecture. On a Multi-Arch:same package with
two architectures installed, this matches both and concatenates their
version strings with no separator (e.g. `14.2.0-1914.2.0-19`), which only
manifests once a second arch's copy exists — invisible on first run. Fixed in
`a7b5a02` by qualifying every `dpkg-query` call with `:$(dpkg
--print-architecture)` (or `:amd64` explicitly) and requiring `install ok
installed` status before comparing. What to do instead: always
architecture-qualify `dpkg-query` package names on any multiarch guest.

---

**`qemu-user-static` is an empty package in Debian 13/trixie.**
Symptom: a design or doc citing `qemu-user-static` as the binfmt-translation
package to install/bundle silently gets nothing. Root cause: in
trixie, `qemu-user-static` is a transitional package with no emulator inside
it — every prior phase's citation of that name was pointing at nothing. What
to do instead: bundle the real `qemu-user` + `qemu-user-binfmt` packages (plus
their dependency closure), as the shipped `dba09d5` qemu-redistribution design
does.

---

**A bare `go build` on the supervisor ships a placeholder GUI.**
Symptom: the built supervisor serves a page saying "GUI not bundled in this
build" instead of the real frontend. Root cause: the GUI is embedded via Go's
`embed` package from `supervisor/internal/web/dist/`, which only gets
populated by `npm run build:embed` — a plain `go build ./cmd/supervisor`
skips that step and compiles against whatever placeholder is committed there.
What to do instead: always build via `build-release.sh`, which runs the embed
step first and asserts the result isn't the placeholder before compiling.

---

**Bare `auto` profile selection could silently orphan an existing VM.**
Symptom: a user upgrading the launcher and running bare `auto` on qualifying
Apple Silicon hardware got pointed at a brand-new, nonexistent
`iolbox-native-arm64` VM instead of their real, already-provisioned
`iolbox-debian13` VM and its labs. Root cause: the Lima VM name was derived
purely from `"iolbox-" + profile.Name`, with zero awareness of a
pre-existing, already-attested installation. Fixed in `5943fc4` by preferring
an existing attested installation over a fresh native-arm64 resolution. What
to do instead: any future profile-selection logic must check for an existing
VM before deriving a fresh name from the preferred profile.
