*Distilled from: `docs/build.md`, `docs/macos-release.md`, `.github/workflows/release.yml`, and `docs/macos-m7-phase8-handoff.md` (git history only — `git show HEAD~1:docs/macos-m7-phase8-handoff.md`).*

# Build and Release Pipeline

## The GUI-embed gotcha

There are two ways to build the supervisor, and only one produces something
deployable:

```
bash build-release.sh
# -> supervisor/bin/supervisor-linux-amd64, GUI embedded, version-stamped
#    from `git describe --tags`
```

`build-release.sh` runs `npm run build:embed` first (building the Svelte GUI
into `supervisor/internal/web/dist/`) and then **asserts the embedded
`index.html` isn't the committed placeholder** before compiling the Go binary.
A bare `go build ./cmd/supervisor` skips the embed step entirely and silently
ships a supervisor whose GUI says "GUI not bundled in this build." Always use
`build-release.sh` (or manually run the `npm run build:embed` step first) for
anything that will actually be deployed.

## The four build outputs

1. **supervisor** — Go binary, linux/amd64 (and now linux/arm64 for the
   native-arm64 macOS profile — see below), GUI embedded via `build-release.sh`.
2. **app** — the browser GUI (Svelte 5 + Vite), served by the supervisor
   itself over HTTP; no separate app process.
3. **runtime** — a Debian-slim rootfs packaged into six target formats by
   `runtime/build-all-targets.sh` (must run as root, needs loop devices/chroot/
   grub — a real Linux box, not Windows).
4. **Windows launcher + capture-helper** — two independent plain Go exes
   (`tools/iolab-launcher`, `tools/capture-helper`), no Rust/Tauri.

## The eight release targets

From `.github/workflows/release.yml`'s job structure:

| Job | Targets | Built by |
|---|---|---|
| `build-windows` | `iolbox-launcher.exe` + `capture-helper.exe` | CI |
| `build-linux` | supervisor + Linux packaging: WSL2 tar, native systemd tarball, Proxmox LXC | CI |
| — | VMware appliance (vmdk+vmx) | hand-built on a private root-capable builder |
| — | OVA | hand-built on a private root-capable builder |
| `build-macos` | Apple Silicon macOS archive — Rosetta (amd64) and native-arm64 profiles | CI (downloads the same-run `build-linux` artifact rather than rebuilding) |

The VMware/OVA disk-image targets need loop devices, chroot, and
`grub-install` with real root — that's why they're built by hand on a
dedicated builder rather than in a GitHub Actions runner. Everything else CI
builds and attaches to the draft release directly.

`build-macos` is careful to select **exactly one** `iolbox-server-<version>.tar.gz`
from the Linux job's same-run artifact by exact basename, reject
malformed/duplicate checksum lines, and verify its digest before packing — it
must never rebuild a second native payload that could silently drift from the
one that shipped in the Linux release asset.

## macOS-specific packaging

The Apple Silicon archive has two profiles:

- **Rosetta (amd64-through-translation)** — the original, most-validated path.
  Requires a macOS whose Rosetta build understands newer Linux `AT_RSEQ_ALIGN`
  auxv entries (kernel ≥ 6.3 guests fail outright on older Rosetta — see
  [Known-Footguns](Known-Footguns.md)).
- **native-arm64** — a linux/arm64 supervisor+toollaunch payload, avoiding the
  Rosetta/kernel coupling entirely, plus a **redistributed `qemu-user`**
  bundle so x86_64-only IOL images still run (via `qemu-x86_64` binfmt
  handling) without depending on the guest fetching packages from Debian at
  provisioning time. This was an explicit owner decision — "this is a learner
  tool," prioritizing an offline-capable, self-contained archive over relying
  on live apt access.

The qemu bundle is a locked, signature-verified Debian package set (12
packages: real `qemu-user` + `qemu-user-binfmt` + dependencies — **not**
`qemu-user-static`, which is an empty transitional package in Debian
13/trixie with no emulator in it), installed offline via `dpkg -i`, with a
pinned lockfile (`packaging/macos/guest-assets/qemu-user.lock`,
`sources.lock`, `licenses.lock`). GPL compliance requires a **corresponding-source**
asset — `packaging/macos/guest-assets/fetch-corresponding-source.sh` builds a
~207 MB tarball of the 9 source packages checked against their `.dsc` files —
attached as a separate release asset. Verified in real CI (`workflow_dispatch`
run, 2026-08-21): the script resolved all 9 packages from `sources.lock`,
produced the 207 MB tarball, and its own per-file verification against each
`.dsc`'s `Checksums-Sha256:` block passed.

Packaging lives under `packaging/macos/` — Lima VM profiles/provisioners, the
qemu-user bundling scripts, and `pack-release.sh` which assembles the final
`iolbox-macos-arm64.tar.gz` (Darwin launcher + both Linux payloads + Lima
files).

## What CI verified vs. what only real hardware verified

As of the Phase 8 handoff (2026-08-20), three things were hand-validated only
and had never been exercised by an actual CI run: the `--bundle-guest-qemu`
path, the full assembled archive with the qemu bundle present, and the
corresponding-source asset build. All three were closed the next day
(2026-08-21) by a real `workflow_dispatch` run of `release.yml` on `main`
(run `32443265121`): `--bundle-guest-qemu` built cleanly and the nested
payload was confirmed to contain the real 12-package bundle; `pack-release.sh`
+ `release-layout-test.sh` passed with an independently-rebuilt archive hash
matching bit-for-bit (reproducibility confirmed); and
`fetch-corresponding-source.sh` produced the verified 207 MB/9-package asset.
A real two-node IOL lab was also booted on hardware through native-arm64 +
the redistributed qemu bundle (R1↔R2 ping, 90% success) — the packaging
mechanism itself, not just the binary's usage banner. See
[M7-Gate-and-Evidence-History](M7-Gate-and-Evidence-History.md) for the full
picture. As of this writing the arc is fully closed; only the tag/release
decision itself remains, and that's deliberately left to the repo owner
rather than automated.
