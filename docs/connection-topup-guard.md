# Connection Top-Up Guard (design note)

Status: idea, not implemented. The MoonHunt integration test of the current recovery
fix is done (2026-12-07), so this guard is the next step.

## Problem

Long downloads lose connection slots (server-side caps, resets, timeouts, dropped
keep-alive sockets) and never return to the requested concurrency
(`split` / `max-connection-per-server`, up to 64). Speed is permanently cut to
whatever survives. Observed flow:

```
start 64 conns -> drops to 8 -> (today: stays 8 forever)
desired:        start 64 conns -> drops to 8 -> refill to 64 -> stable
```

### Already fixed

The main cause is gone: transient failures that reach `max-tries` used to poison the
URI (`FileEntry::addURIResult`) and kill the slot; replacements then failed with
"No URI available" and `ignoreSegmentFor()` disabled all segments.

`src/AbstractCommand.cc` (`DlRetryEx` max-tries branch) now keeps the request alive,
keeps the slot, and retries after `--retry-wait` seconds (5 s fallback). Validated:
server cap 64→8 then lift → back to 64 in ~4 s; mass socket drop unaffected.

### Validated inside MoonHunt (2026-12-07)

Official DM binary backed up to `D:\Aria2-Moonhunt\dist\aria2c-1.37.0-official.exe`
(restored in `binaries\aria2c.exe` as fallback); our build is installed as
`D:\MoonHunt-Rust\crates\core\binaries\aria2-moonhunt.exe`, which MoonHunt now
resolves and kills first. (The runs below used the pre-rename name through the 16800
capture instance.)

- 16-connection run (`split=max-connection-per-server=16`, `max-tries=5`,
  `retry-wait=3`): server capped to 8 for 25 s → 16→8 held, then lift → back to 16
  in ~3.2 s; speed 0.5→1.0 MiB/s; 128 MiB completed, SHA256 matched payload.
- 64-connection run (same options at 64): `split=64` accepted and 64 sockets live;
  capped to 8 for 25 s → lift → immediate re-expansion (26→37 live connections;
  just enough for the ~16 MiB left) and completion; speed 0.6→1.7 MiB/s; SHA256
  matched. It did not re-open all 64 only because the download was near the end
  (`min-split-size=1M`, connections are segment-bound) — the earlier 128 MiB
  from-scratch cap test recovered 8→64 in ~4 s.
- Test rows/files/servers cleaned up afterwards; MoonHunt relaunched normally on
  RPC 6800 with the new binary.

### Remaining gap

There is no convergence mechanism: any slot that disappears without a retry path
(e.g. died via `DlAbortEx`, `ignoreSegmentFor` poisoning, a replacement race, or a
command that never got created) is never refilled. Nothing actively restores the
target concurrency.

## Goal

While a download is active and unfinished, converge the number of live stream
commands to

```
target = min(numConcurrentCommand_, maxConnectionPerServer, unfinished pieces)
```

and keep it there. For a healthy 64-connection setup this means a stable 64.

## Design

### 1. Periodic top-up guard

Hook: a once-per-engine-loop pass in `RequestGroupMan` (natural candidate:
`RequestGroupMan::removeStoppedGroup`, `src/RequestGroupMan.cc:475`), or a dedicated
routine command.

For each `RequestGroup`:

- Skip when: download finished, paused/force-paused, halt requested, removed,
  p2p involved (BitTorrent), or unknown length (`getTotalLength() == 0`, keep 1).
- Compute `deficit = target - numStreamCommand_`.
  Be careful about commands that are about to abort but are still counted
  (hysteresis or use `numCommand_` where appropriate).
- If `deficit > 0`, unfinished pieces exist, and usable URIs exist → create up to
  `deficit` `CreateRequestCommand`s through the existing
  `RequestGroup::createNextCommand` path (`src/RequestGroup.cc:846`).
- Do not create when no URI can be used (all URIs permanently failed); avoid
  triggering "No URI available" → `ignoreSegmentFor()` again.

### 2. Companion hardening: no mass-ignore on transient "no URI"

In `CreateRequestCommand::executeInternal` (`src/CreateRequestCommand.cc:94`),
when `getRequest()` returns null only because all candidate hosts are at
`max-connection-per-server` (URIs exist but are momentarily busy, e.g. a brief
over-subscription), treat it as transient: sleep/re-pool/`prepareForRetry(retryWait)`
instead of `SegmentMan::ignoreSegmentFor()` + abort. Only ignore segments when every
spent URI carries a permanent error result.

### 3. Pacing

- Reconnect attempts use `--retry-wait` (5 s floor when unset).
- Add small per-slot jitter so 64 slots do not reconnect in synchronized bursts
  (looks like a DoS storm to the host).

### 4. Optional adaptive mode (later)

If the peer keeps resetting connections, lower the effective per-host concurrency to
a level the server accepts (e.g. 8), then probe upward periodically (additive
increase / multiplicative decrease). Prefer a stable, server-accepted number over
hammering the configured maximum.

### 5. Diagnostics

- Debug logs: target, deficit, refills, cooldowns.
- RPC already exposes `connections`; consider per-group target in logs only
  (avoid protocol changes unless needed).

## Risks / open questions

- **Over-subscription**: `tryReserved()` requests an explicit replacement while the
  dying command may still be counted in `numStreamCommand_`; the guard must clamp
  and tolerate a transient +1.
- **Phantom in-flight requests**: in `FileEntry::getRequest`, the "all pooled
  requests sleeping" path can create a new `Request`, compare URIs, then discard it
  in favor of the pooled one, leaving the new request in `inFlightRequests_`.
  Accumulation can hit the per-host cap. Consider fixing as part of the guard work.
- **Pause/queue interactions**: `forcePause`, `RequestGroupMan` queued groups,
  `--max-concurrent-downloads`.
- **BitTorrent**: same counters are used differently; exclude p2p groups.
- **Multi-file / Metalink**: `tryReserved()` already skips unknown-length single
  files; verify multi-file behavior.
- **Anti-abuse**: do not mask permanent errors (404, auth) — they must still abort.

## Test plan (later)

Extend `aria2-recovery-test/recovery_test.py`:

- Long run (128+ MiB), sample `aria2.tellStatus.connections` every 250 ms for the
  whole download; record min/max around each disturbance.
- Disturbances:
  1. mass socket drop every N seconds;
  2. temporary per-host cap (8) then lift;
  3. flaky server resetting a percentage of connections;
  4. long cap period (minutes) then lift.
- Acceptance:
  - after each lift, connections return to target within ~2×retry-wait + 1 s;
  - `completedLength` monotonic, final file hash matches payload;
  - no "No segment available" / "Download aborted" storms in the log;
  - no slot deficit left when the download ends.
- Soak 30–60 min: RSS, fd/handle count, command/request counts stable (no leaks).
- Linux native build + Windows mingw build; then MoonHunt integration at 16 and 64
  connections.

## References

- Transient retry fix: `src/AbstractCommand.cc` (`DlRetryEx` max-tries branch).
- Counters and command creation: `src/RequestGroup.cc:827` (`createNextCommandWithAdj`),
  `src/RequestGroup.cc:846` (`createNextCommand`), `src/RequestGroup.h:154`.
- Periodic hook candidate: `src/RequestGroupMan.cc:475` (`removeStoppedGroup`).
- No-URI handling: `src/CreateRequestCommand.cc:94-109`.
- Segment ignore/recognize: `src/SegmentMan.cc:469` / `:478`.
- Test harness: `C:\Users\werlos\AppData\Local\Temp\opencode\aria2-recovery-test\recovery_test.py`.
