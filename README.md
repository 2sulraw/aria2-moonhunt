# aria2-moonhunt

**v1.0.0** — an independent project based on [aria2](https://aria2.github.io/) 1.37.0 for sustained high-concurrency downloads, used by the MoonHunt download manager. It keeps aria2's CLI and JSON-RPC interface and changes only what gets in the way of 64-connection transfers.

**Versioning:** the project is versioned independently (`v1.0.0`); the engine remains based on aria2 1.37.0 and reports that upstream core version via `--version` and JSON-RPC for compatibility.

## Features

- **Up to 64 connections per server.** `-x/--max-connection-per-server` now accepts `1..64` (upstream caps at 16). `--split` is already unlimited; use `-k 1M` for files where the default 20 MiB minimum split would limit concurrency.
- **Connection recovery.** When a *transient* failure (connection reset, timeout, temporary per-host cap) reaches `--max-tries`, the connection is not permanently discarded. It waits `--retry-wait` seconds (5 s if `--retry-wait` is 0) and tries again, so a download can refill its slots when the peer recovers.

### Because

I wanted to make a custom aria2 for the MoonHunt download manager.

## Behavior change: `--max-tries`

`--max-tries=N` still limits the number of *immediate* attempts, but transient failures no longer end the download:

- After N failed attempts the request enters a cool-down and retries every `--retry-wait` seconds, indefinitely, until the source recovers.
- `--retry-wait=0` uses a 5 s cool-down on this path instead of retrying without delay.
- Permanent errors (HTTP 404/401/403, auth failures, and other `DlAbortEx` failures) still abort immediately.
- Only HTTP/FTP/SFTP stream commands are affected; BitTorrent behavior is unchanged.

If you need a hard stop for a dead source, pause/remove the download or enforce a timeout at the client/RPC layer.

## Build

### Windows (static `.exe`, mingw-w64 via Docker)

```sh
docker build -f Dockerfile.mingw -t aria2-moonhunt-mingw .
docker create --name aria2-extract aria2-moonhunt-mingw
docker cp aria2-extract:/aria2/src/aria2-moonhunt.exe .
docker rm aria2-extract
```

The result is a statically linked Windows executable using the native Windows TLS (SChannel), so no extra DLLs are required.

### Linux / macOS

```sh
autoreconf -i
./configure
make -j"$(nproc)"
```

The binary is `src/aria2-moonhunt`. Optional dependencies follow upstream; see [`README.rst`](README.rst) and the [online manual](https://aria2.github.io/manual/en/html/).

### Tests

```sh
docker build -f Dockerfile.test -t aria2-moonhunt-test .
```

The image build runs the full cppunit suite (`make check`) and fails if any test fails. In a natively configured tree, `make check` works as usual.

## Usage

Same as aria2:

```sh
aria2-moonhunt -x 64 -s 64 -k 1M -d ~/Downloads https://example.com/big.iso
```

- `-x 64` — max connections per server
- `-s 64` — target number of segments
- `-k 1M` — minimum split size (the default `20M` reduces the effective connection count for smaller files)

RPC is unchanged, e.g. `--enable-rpc --rpc-listen-port=6800`; MoonHunt and other aria2 frontends can use it as usual. If a script hardcodes `aria2c`, point it at `aria2-moonhunt` or keep a symlink/copy under the old name.

## Validation

- Local test server capped a 64-connection transfer to 8 for 25 s (past `max-tries`), then lifted the cap: **53 connections at +2 s, 64 at +4 s**, transfer resumed at ~4 MiB/s on a 1 GiB file.
- Full unit test suite passes (`PASS`, 0 failures).
- MoonHunt integration runs at 16 and 64 connections completed with matching SHA-256.

## MoonHunt integration

MoonHunt resolves `aria2-moonhunt(.exe)` before the legacy `aria2c(.exe)` names and kills either name on shutdown. This repository is the source of the bundled binary; install `aria2-moonhunt.exe` where MoonHunt expects its aria2 binary.

## Roadmap

[`docs/connection-topup-guard.md`](docs/connection-topup-guard.md) describes a convergence guard that actively refills lost slots even when no retry path exists (e.g. a command that was never recreated). It is a design note, not implemented yet.

## License

GNU General Public License v2 or later, same as aria2 — see [`COPYING`](COPYING) and [`LICENSE.OpenSSL`](LICENSE.OpenSSL). Upstream copyright notices are retained. This is an independent project and is not affiliated with the aria2 project.

## Credits

aria2 by Tatsuhiro Tsujikawa and contributors — <https://github.com/aria2/aria2>.
