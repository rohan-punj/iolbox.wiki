# Install Targets, Providers, and Legal Notices

*Distilled from: `docs/INSTALL.md`, `docs/providers.md`, `THIRD_PARTY.md`, `packaging/macos/guest-assets/REDISTRIBUTED-PACKAGES.md`. This page is a navigation aid — for exact commands, troubleshooting steps, and sizing knobs, read `docs/INSTALL.md` itself.*

iolbox ships eight deployable targets from one release tag. All of them run
the identical Go supervisor with an embedded browser GUI at
`http://<host>:4001` — **no login of any kind**, so every target's security
note is the same: keep it on loopback or a trusted network. `docs/providers.md`
defines the abstract provider contract (`detect` / `provision` / `start` /
`stop` / `sync_image`) that the Windows-side backends implement, plus a
distinct Lima-specific provider for Apple Silicon macOS that intentionally
does not follow that same Rust trait shape — the Mac path is a standalone Go
launcher driving a user-installed Lima VM, not a resurrection of the
Windows/Tauri provider abstraction.

## Quick reference: which target for which situation

| Your situation | Artifact | Notes |
|---|---|---|
| Windows, simplest path, no admin rights | `iolbox-launcher-*-windows.zip` | Bundled QEMU/TCG, software-emulated, slow first boot, zero prerequisites |
| Windows already running VMware Workstation/Player, or ESXi/VirtualBox | `iolbox-appliance-*.ova` | Import warns about a missing manifest — expected, not corrupt |
| Windows with WSL2/Hyper-V already enabled | `iolbox-rootfs.tar` | Never enable Hyper-V on a box you also use for VMware — mutually exclusive |
| Proxmox homelab | `iolbox-ct-*.tar.zst` | Needs explicit TUN/TAP cgroup opt-in for the NAT node in an unprivileged CT |
| Existing Linux server / cloud VM / hypervisor guest | `iolbox-server-*.tar.gz` | Native systemd install; keep hostname stable, the IOL license is keyed to hostid+hostname |
| Apple Silicon Mac with Lima installed | `iolbox-macos-arm64.tar.gz` | Unsigned; see [macOS-Lima-Platform-Notes](macOS-Lima-Platform-Notes.md) for the Rosetta/native-arm64 split |
| Build-from-source, avoid touching WSL2/Hyper-V/VMware entirely | Docker image (`docker/README.md`) | Not one of the seven CI-built release artifacts |

A raw VMware `.vmdk`+`.vmx` pair (built alongside the OVA, for people who want
to skip the OVF import step) is also attached to releases as a ninth,
lower-priority option.

Sizing defaults to 4 vCPUs / 4096 MB across every target that has a knob for
it (`runtime/resources.env`); WSL2 and the native-systemd target are the two
exceptions with their own sizing mechanism (`.wslconfig`, and "whatever the
host has," respectively).

## The legal notice: no Cisco software, ever

Every install path repeats the same boundary, and it is worth stating plainly
once: **iolbox ships no Cisco software.** No IOL/IOU `.bin`/`.iol` image, no
`iourc` license key, ever leaves this project's control or is committed to
the repo — `CONTRIBUTING.md`'s first ground rule is "never commit or attach
Cisco software," backed by `.gitignore`. You supply your own image files and
hold your own license for them; the GUI's image upload is how they get into
any target except the Windows launcher (which watches a local `images\`
folder).

## The GPL obligation: what's actually redistributed, and how

Two genuinely different pieces of QEMU are redistributed by iolbox, for two
different platforms, and it's worth not conflating them:

- **Windows launcher target**: ships a trimmed `qemu-system-x86_64.exe` plus
  DLLs and x86 firmware, extracted (not modified/rebuilt) from a pinned,
  checksum-verified upstream QEMU-for-Windows installer.
- **macOS `native-arm64` profile**: ships twelve Debian binary `.deb`
  packages — the real `qemu-user` translator plus the amd64 runtime libraries
  the translated x86_64 IOL binary links against — bit-for-bit unmodified as
  published by Debian, inside the arm64 payload's
  `guest-assets/qemu-user/` subtree. This is a comparatively recent addition;
  the profile originally had the guest `apt-get install` its translator at
  provisioning time and shipped nothing. See
  [macOS-Lima-Platform-Notes](macOS-Lima-Platform-Notes.md) for why that
  changed.

Both are GPL-family licenses, and both discharge the obligation the same
way: pin an exact version and checksum, document how the redistributable was
produced, ship the license texts in the shipped layout (not just reference
them), and publish the corresponding source. For the macOS bundle
specifically, the corresponding source is a real release asset
(`iolbox-macos-arm64-corresponding-source.tar.gz`, ~207 MB across nine source
packages checked against their `.dsc` files) rather than a bare pointer at
someone else's servers — deliberately the stronger of the two GPL-compliant
options. `packaging/macos/guest-assets/REDISTRIBUTED-PACKAGES.md` is the
canonical shipped inventory: which packages, which licenses, where the
license texts and the source offer live inside the archive.

What is explicitly **not** redistributed on macOS: Lima itself
(user-installed prerequisite, never touched by iolbox), the Debian guest
image (fetched by Lima at first run), or, again, any Cisco software.

## Where to actually go next

- Full step-by-step instructions, troubleshooting, and exact commands for
  every target: `docs/INSTALL.md`.
- The abstract provider contract and per-backend detection/ranking rules
  (VMware first on VMware machines, WSL2 only if Hyper-V is already enabled,
  QEMU as the zero-prerequisite fallback): `docs/providers.md`.
- Full third-party notice text, including the Windows QEMU extraction recipe
  and the macOS qemu-user bundle's pinning/provenance detail: `THIRD_PARTY.md`.
- Apple Silicon profile mechanics (Rosetta vs. native-arm64, why `auto`
  chooses what it chooses): [macOS-Lima-Platform-Notes](macOS-Lima-Platform-Notes.md).
