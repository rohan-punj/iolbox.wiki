*Distilled from: `PLAN.md`, `docs/architecture.md`, top-level directory layout.*

# Architecture Overview

iolbox is a lightweight, single-user lab tool for Cisco **IOL** images and **VPCS**,
built to run without a database, without a root daemon on Windows, and without
kernel-level networking of any kind. Read this page first — it's the map for
everything else in the wiki.

## The shape of the system

```
GUI (Svelte 5 + Svelte Flow) ── served by the supervisor itself over HTTP
        │  WebSocket control channel + console streams + capture stream
RUNTIME PROVIDER (pluggable: vmware / wsl2 / remote / qemu)
        │  hosts a Debian-slim environment
    SUPERVISOR (Go, linux/amd64 or linux/arm64)
    spawns iol_wrapper + vpcs, UDP link relays, telnet consoles, iourc gen, NVRAM
```

Because IOL is a Linux ELF binary, it can never run directly on Windows. iolbox
solves this with a **runtime provider** abstraction: a thin Linux environment
(VMware VM, WSL2, a remote box over SSH, or QEMU as a last resort) hosts the
**supervisor**, a single Go binary that does all the real work — spawning
IOL/VPCS processes, wiring their links, serving telnet consoles, and now also
serving the browser GUI itself over localhost HTTP. There is no separate native
Windows app process; the supervisor embeds the built Svelte frontend (via Go's
`embed` package) and serves it directly. A legacy Tauri/Rust shell exists under
`app/src-tauri` but is not the shipped product.

## The bridge-less data plane

The one genuinely load-bearing architectural idea, detailed in
`docs/architecture.md`: **nodes are wired without bridges, tap devices, or
root.** IOL exposes each interface as a UDP socket pair (the `iol_wrapper` /
iouyap pattern); VPCS speaks UDP tunnels natively. "Connecting two interfaces"
is just forwarding UDP datagrams between two sockets — no kernel networking
involved.

- **p2p links** — exactly two endpoints, wired directly, no relay process in
  the steady state.
- **segment links** — more than two endpoints share a userspace **hub** (flood,
  no MAC learning — correct for a shared segment; VPCS/IOL L2 images provide
  real switching).
- **Capture is a tee, not a tap** — because frames already pass through
  userspace, capturing a link means inserting a pass-through relay that copies
  frames to a pcapng TCP stream as they go by. No promiscuous mode, no
  WinPcap/Npcap privileges, no bridge mirror port.
- **External-world nodes** (`nat`, `mgmt`) are the one place a kernel tap/macvtap
  device does appear — they're supervisor-internal endpoints that pump raw
  ethernet between a tap fd and a link's UDP relay.

This trade-off table from `docs/architecture.md` is the whole point of the
design:

| Heavy thing PNetLab/EVE need | Why iolbox doesn't |
|---|---|
| tun/tap + Linux bridges per link | links are UDP tunnels in userspace |
| root daemon / setuid helpers | no kernel networking to privilege |
| Npcap/pcap capture stack | capture is a userspace frame copy |
| QEMU/Dynamips/Docker runtimes | only IOL (ELF) + VPCS (tiny) |
| web server + DB + multi-user auth | single-user, one JSON file, localhost |

The accepted cost: IOL/VPCS only, single-user, and a small Linux runtime to
host the ELF binaries.

## Where the control protocol fits

The GUI and any non-browser client talk to the supervisor over a JSON control
protocol (`op`-verb request/response/event framing) — see
[Control-Protocol](Control-Protocol.md) and the versioned contract at
`docs/protocol.md`. This protocol is the seam that makes the runtime provider
pluggable: a client never knows whether the supervisor is running inside WSL2,
a VMware VM, a remote box, or QEMU.

## Repo layout — where things live

```
iolbox/
  PLAN.md  README.md  DESIGN.md  PRODUCT.md   — top-level docs, read PLAN.md first
  docs/        architecture.md · protocol.md · build.md · macos-release.md · ...
  contracts/   lab.schema.json  — canonical JSON Schema, codegen source of truth
  supervisor/  Go module: control API, UDP relays, iol/vpcs process mgmt,
               nvram/iourc codecs; embeds the built GUI (internal/web/dist)
  app/         Svelte 5 + Vite frontend (the shipped GUI, embedded into supervisor)
    src-tauri/ legacy Rust shell — not the shipped product
  runtime/     Debian-slim rootfs build scripts; packaging for WSL/VMware/OVA/
               LXC/native/QEMU targets; pack-*.sh per target
  packaging/   macOS-specific packaging (Lima profiles, guest-asset bundling)
  tools/       iolab-launcher (Windows deliverable), capture-helper, dev scripts
  labs/        example lab JSON + pack-import script
  docker/      containerized dev/test scaffolding
```

## Lab documents

A lab is one portable, diffable JSON document: nodes (position, image id, RAM,
adapter counts, embedded startup-config) and links (NETMAP-style endpoint
pairs). Nodes reference images by id, not path, so images stay hot-swappable
and labs stay shareable independent of any particular image library.

## What changed since the original plan

`PLAN.md` is the original build plan (P0 through P4) and is still accurate for
the non-negotiable constraints and the data-plane design, but one thing
changed along the way and is called out at the top of that file: the GUI
pivoted from a native Tauri/Rust shell to browser-first — the Go supervisor
embeds and serves the Svelte frontend over HTTP. Anywhere older docs say
"Tauri" or "native Windows GUI," that's describing the abandoned original
design, not what shipped.
