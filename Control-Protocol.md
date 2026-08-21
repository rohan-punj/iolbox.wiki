*Distilled from: `docs/protocol.md` (in-repo, still tracked — this page is a pointer, not a copy), `supervisor/internal/protocol/message.go`.*

# Control Protocol

The full versioned contract lives in-repo at
[`docs/protocol.md`](../blob/main/docs/protocol.md) — read that for the real
spec (every verb, every event, every field). This page is just the orientation
you need before diving in.

## What it is

A JSON request/response/event protocol between a client and the **supervisor**.
Two transports carry the exact same message shapes:

- **Browser (the shipped GUI)** — WebSocket, same origin as the page: `GET
  /control` for the control channel, `GET /console/{nodeId}` for a node's
  terminal (binary frames), `GET /capture/{linkId}` for a live pcapng stream
  (binary frames). This is the *only* transport the shipped GUI ever uses.
- **Non-browser TCP interface** — newline-delimited JSON (NDJSON) on a plain
  TCP socket (default port **4000**), one request/event per line, plus raw
  telnet console ports (9000+) and a raw pcapng capture stream (5500+). Useful
  for scripting or a non-web client.

Either way, this protocol is the seam that makes the runtime provider
pluggable — a client never knows or cares whether the supervisor is running
inside WSL2, a VMware VM, a remote box over SSH, or QEMU.

## Framing

```json
// Request
{"id":"<client-uuid>","op":"<verb>","args":{...}}
// Response (success)
{"id":"<client-uuid>","ok":true,"result":{...}}
// Response (error)
{"id":"<client-uuid>","ok":false,"error":{"code":"...","message":"..."}}
// Event (server push, no id correlation)
{"event":"node.state","data":{"node":3,"state":"running"}}
```

## The `op`-not-`type` gotcha

Verified against `supervisor/internal/protocol/message.go`:

```go
// Request is a client-to-server message: {"id","op","args"}.
type Request struct {
    ...
    Op   string          `json:"op"`
    ...
}
```

The verb field on every request is **`op`**, not `type`. This is the field
name to reach for if you're writing a new client, a test fixture, or scripting
against the raw NDJSON port — `{"op":"lab.start",...}`, never
`{"type":"lab.start",...}`.

## Verb and event surface, at a glance

Roughly three families of verbs: **lab lifecycle** (`lab.load`, `lab.start`/
`lab.stop`, `lab.saveDoc`/`lab.listDocs`/`lab.getDoc`/`lab.deleteDoc`,
`lab.wipe`), **node/link editing** (`node.add`/`node.remove`/`node.setImage`,
`link.add`/`link.remove`/`link.setFault`), and **capture/config** (`capture.start`/
`capture.stop`, `config.save`/`config.extract`). Server-push events cover node
state transitions, console readiness, link up/down, capture start/stop, fault
state, and periodic per-link throughput/protocol-breakdown stats
(`link.stats`). Full field-level detail — including the capability negotiation
in `hello`, the NETMAP interface-addressing scheme, and the `nat`/`mgmt`
external-world node kinds — is in `docs/protocol.md`; don't let this page or
any AI summary drift out of sync with it.
