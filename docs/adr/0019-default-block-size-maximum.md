# ADR 0019: The default `blksize` cap is the RFC 2348 maximum

- **Status:** accepted
- **Date:** 2026-11-25
- **Follows:** [ADR 0005](0005-uploads-disabled.md) (read-only behaviour; unchanged)
- **Related:** the option-negotiation contract in
  [architecture.md](../architecture.md) and
  [security.md](../security.md)

## Context

Since 0.2.0 the shipped configuration defaulted to `block_size = 512`, the
conservative RFC 1350 baseline. The value is a **server-side cap**: a client may
request any legal `blksize` (8..=65464, RFC 2348) and the server answers with
`min(requested, cap)`; a client that requests nothing stays on 512.

On 2026-11-25 the operator tested the server against a real machine's **UEFI
firmware TFTP client** and downloaded/booted the kernel image repeatedly. The
transfer was reliable ("basically stable") but **noticeably slow**. UEFI/PXE
firmware normally requests a larger block size, so the 512-byte cap clamped
every request back to 512. TFTP (RFC 1350) is stop-and-wait with no windowing:
one DATA/ACK round trip per block means a 512-byte cap multiplies the round
trips of a multi-megabyte kernel by roughly 3x compared with a 1468-byte block,
and by much more compared with larger negotiated values.

The default was the only thing standing in the way; the option negotiation itself
already supports the full RFC 2348 range (`MIN_CONFIG_BLOCK_SIZE` /
`MAX_CONFIG_BLOCK_SIZE`).

## Decision

1. `DEFAULT_BLOCK_SIZE` becomes `MAX_CONFIG_BLOCK_SIZE` (65,464), so the daemon,
   the GUI and `config.example.toml` all ship the protocol maximum as the cap.
   This changes only the default cap; the wire format, option names and
   validation range are unchanged.
2. The panel's "Max block size" free-text field becomes a drop-down whose first
   entry is **Default (65464)** and whose presets follow in descending order
   (`32768`, `16384`, `8192`, `4096`, `2048`, `1468`, `1024`, `512`).
3. A `block_size` from an existing `config.toml` that is not one of the presets
   is kept as an extra entry in numeric position, so saving the form never
   silently rewrites the operator's value.
4. The GUI still writes a plain number to `ServerConfig::block_size`; there is
   no "default" sentinel in the TOML format.

## Consequences

- Clients that ask for a larger block size now get it; clients that ask for
  nothing keep the RFC 1350 baseline of 512. The server never pushes a block
  size the client did not request.
- Large UDP datagrams fragment on a 1500-byte MTU. One lost fragment loses the
  whole DATA datagram, and stop-and-wait then retransmits it. An operator on a
  lossy or fragmentation-hostile link can select `1468` (or a lower preset) in
  the panel or write it to the TOML; nothing forces the maximum per client.
- Memory: the session read buffer grows with the negotiated block size, bounded
  by `max_sessions` (16 by default, so about 1 MiB in the worst case). This is
  the same bound `security.md` already documents (max 65464).
- No change to read-only behaviour, the path sandbox, bind defaults, upload
  handling or the log/event limits.
- Interop evidence: the UEFI run above is operator-reported and pre-dates this
  change. The post-change re-test, the transfer time and the exact
  client/firmware/build/size/SHA-256 are still to be recorded in
  [testing.md](../testing.md); they must not be claimed as verified yet.
- The panel's drop-down interaction (open, select, save, restart) has unit
  coverage for the value mapping only; a real click on the rendered list still
  needs a desktop acceptance run.

## Alternatives considered

- **Keep 512.** Rejected: it is the measured cause of the slow kernel download.
- **Default 1468** (fits one Ethernet frame). Rejected: it would still clamp
  clients that legitimately request larger blocks. 1468 remains a preset for
  operators who want to avoid fragmentation.
- **Make the server impose its own block size.** Not possible under RFC 2348:
  the server can only accept or lower the value the client requests. Changing
  the cap is therefore the only server-side lever.
- **Add RFC 7440 `windowsize`.** A larger follow-up (multiple DATA per ACK) with
  its own protocol review; out of scope for this patch.

## Follow-ups

- Measure the UEFI download before/after and record the evidence in
  `testing.md`.
- Consider `windowsize` only as a separate, reviewed feature if round-trip
  latency remains the bottleneck after large blocks.
