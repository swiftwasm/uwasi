[![npm version](https://badge.fury.io/js/uwasi.svg)](https://badge.fury.io/js/uwasi)
[![.github/workflows/test.yml](https://github.com/swiftwasm/uwasi/actions/workflows/test.yml/badge.svg)](https://github.com/swiftwasm/uwasi/actions/workflows/test.yml)

# μWASI

This library provides a WASI implementation for Node.js and browsers in a tree-shaking friendly way.
The system calls provided by this library are configurable.

With minimal configuration, it provides WASI system calls which just return `WASI_ENOSYS`.

## Features

- No dependencies
- Tree-shaking friendly
  - 3 KB when minimal configuration
  - 6 KB when all features enabled
- Almost compatible interface with [Node.js WASI implementation](https://nodejs.org/api/wasi.html)
- Well tested, thanks to [wasi-test-suite by Casper Beyer](https://github.com/caspervonb/wasi-test-suite)

## Installation

```bash
npm install uwasi
```

## Example

### With all system calls enabled

```js
import { WASI, useAll } from "uwasi";
import fs from "node:fs/promises";

async function main() {
    const wasi = new WASI({
        args: process.argv.slice(2),
        features: [useAll()],
    });
    const bytes = await fs.readFile(process.argv[2]);
    const { instance } = await WebAssembly.instantiate(bytes, {
        wasi_snapshot_preview1: wasi.wasiImport,
    });
    const exitCode = wasi.start(instance);
    console.log("exit code:", exitCode);

/* With Reactor model
    wasi.initialize(instance);
*/
}

main()
```

### With no system calls enabled

```js
import { WASI, useAll } from "uwasi";

const wasi = new WASI({
    features: [],
});
```

### With `environ`, `args`, `clock`, `proc`, and `random` enabled

```js
import { WASI, useArgs, useClock } from "uwasi";

const wasi = new WASI({
    args: ["./a.out", "hello", "world"],
    features: [useEnviron(), useArgs(), useClock(), useProc(), useRandom()],
});
```

### With `fd` (file descriptor) enabled only for stdio

By default, `stdin` behaves like `/dev/null`, `stdout` and `stderr` print to the console.

```js
import { WASI, useStdio } from "uwasi";

const wasi = new WASI({
    features: [useStdio()],
});
```

You can use custom backends for stdio by passing handlers to `useStdio`.

```js
import { WASI, useStdio } from "uwasi";

const inputs = ["Y", "N", "Y", "Y"];
const wasi = new WASI({
    features: [useStdio({
        stdin: () => inputs.shift() || "",
        stdout: (str) => document.body.innerHTML += str,
        stderr: (str) => document.body.innerHTML += str,
    })],
});
```

By default, the `stdout` and `stderr` handlers are passed strings. You can pass `outputBuffers: true` to get `Uint8Array` buffers instead. Along with that, you can also pass `Uint8Array` buffers to `stdin`.

An empty string or array from `stdin` means end of file. Return `null` when there is no input yet but more may come: the guest's `fd_read` then fails with `AGAIN`.

```js
import { WASI, useStdio } from "uwasi";
const wasi = new WASI({
    features: [useStdio({
        outputBuffers: true,
        stdin: () => new Uint8Array([1, 2, 3, 4, 5]),
        stdout: (buf) => console.log(buf),
        stderr: (buf) => console.error(buf),
    })],
});
```

To give the guest more character devices than stdio, pass `extraFds`, keyed by fd number. Each entry has either a `read` handler (like `stdin`) or a `write` handler (like `stdout`). The guest can't discover these fds, so it has to be told which numbers to use.

```js
import { WASI, useStdio } from "uwasi";
const wasi = new WASI({
    features: [useStdio({
        extraFds: {
            3: { write: (lines) => report.push(lines) },
            4: { read: () => "config\n" },
        },
    })],
});
```

`useMemoryFS` and `useFS` accept the same option through `withStdio`. There, the preopened directories take fd 3 upward, because wasi-libc stops looking for preopens at the first fd that isn't one. Extra fds must be numbered above them, e.g. from 4 with the default single `/` preopen; a clash throws a `RangeError`.

### With a custom filesystem backend

`useFS` serves the filesystem syscalls from the storage backend of the filesystem that you supply. uwasi keeps path resolution, rights, file descriptors and guest memory. The backend stores file bytes and applies namespace changes. A `MemoryFileSystem` has the built-in `MemoryFSBackend`, so `useMemoryFS` is `useFS` with a `MemoryFileSystem`.

```js
import { WASI, useFS } from "uwasi";
import { MemoryFileSystem, MemoryFSBackend } from "uwasi/filesystem";

class MyFileSystem extends MemoryFileSystem {
    // Any object that implements FSBackend.
    backend = new MemoryFSBackend(this);
}
const wasi = new WASI({
    features: [useFS({ withFileSystem: new MyFileSystem({ "/": "/" }) })],
});
```

A backend implements the synchronous `FSBackend` interface from `uwasi/filesystem`, and reports a storage failure by throwing `FSError`. See [Filesystem backends](docs/filesystem-backends.md) for the contract.

### Durable files over OPFS with `ExclusiveOPFSFileSystem`

`ExclusiveOPFSFileSystem` is the same filesystem as `MemoryFileSystem`, stored in the [Origin Private File System](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system), so files survive page reloads and worker restarts. File names are saved when each change returns; file content is saved by `fd_sync`, `fd_datasync` or `backend.close()`. It uses OPFS sync access handles, which browsers provide only in workers, so run the guest in a worker. Opening it is asynchronous, so create it first and pass it to `useFS`:

```js
import { WASI, useFS } from "uwasi";
import { ExclusiveOPFSFileSystem } from "uwasi/opfs";

const fileSystem = await ExclusiveOPFSFileSystem.create(
    await navigator.storage.getDirectory(),
);
const backend = fileSystem.backend;
const wasi = new WASI({
    features: [useFS({ withFileSystem: fileSystem })],
});
// ... run the guest ...
await backend.close();
```

The directory passed to `ExclusiveOPFSFileSystem.create` becomes a store that uwasi owns: one content file per guest file, plus a checksummed record of the guest's names. It is not a copy of the guest's tree, and other files in the directory are left alone. Namespace changes are durable when the syscall returns, and `fd_sync` and `fd_datasync` flush the file.

To give the guest files at startup, add them through `backend.fileSystem` and then `await backend.persistAll()`. File creation is synchronous because the backend keeps a pool of empty spare files (`spareFiles`, default 16). A guest call that creates more files than that still succeeds, but those files become durable only after the event loop turns; until then `fd_sync` on them returns `NOSPC`. `await backend.settle()` between guest calls makes them durable and refills the pool. See [Sizing the OPFS spare pool](docs/filesystem-backends.md#sizing-the-opfs-spare-pool).

Hard links return `NOTSUP`, and so do links, renames and removals of device nodes such as `/dev/null`, which the runtime recreates at every start. `ExclusiveOPFSFileSystem.create` refuses a store that it cannot read, such as one a later version wrote, and leaves it unchanged.

OPFS is available only from `uwasi/opfs`. Importing `uwasi` does not load it.

### With `poll_oneoff` and `sched_yield` enabled

`usePoll` supplies the blocking primitives that libc sleep functions
(`nanosleep`, `usleep`, timed waits) are built on. Clock subscriptions block
the calling thread until the earliest deadline using `Atomics.wait` where the
host allows it, falling back to a busy-wait (e.g. on the browser main thread).
Since all file descriptors in this runtime are synchronous, `fd_read`/`fd_write`
subscriptions report ready immediately.

```js
import { WASI, useStdio, usePoll } from "uwasi";

const wasi = new WASI({
    features: [useStdio(), usePoll()],
});
```

The blocking strategy is replaceable, e.g. to integrate with a host scheduler:

```js
const wasi = new WASI({
    features: [usePoll({ sleep: (ms) => mySynchronousSleep(ms) })],
});
```

`usePoll` is included in `useAll()`.

### Genuine stdin readiness with `SharedInputChannel`

For readiness-driven guests (e.g. `poll(2)`-based event loops or libdispatch
fd sources), `SharedInputChannel` connects a producing thread — a worker
pumping a pipe, or a UI thread collecting keystrokes — to the guest thread
over a `SharedArrayBuffer` ring. `poll_oneoff` then genuinely parks the guest
(`Atomics.wait`) until input arrives, end of file, or a clock deadline, and
reads drain the buffer without blocking; a read with nothing buffered fails with
`AGAIN` until the producer closes. Producer close is delivered as an
fd hangup event (`POLLHUP` through libc `poll`).

```js
// Guest thread
import { WASI, useStdio, usePoll, SharedInputChannel } from "uwasi";
const channel = new SharedInputChannel();
// hand channel.sharedBuffer to the producing thread...
const wasi = new WASI({
    features: [
        useStdio({ stdin: channel.stdin() }),
        usePoll({ fdReadiness: channel.fdReadiness() }),
    ],
});

// Producing thread (worker or main thread)
const producer = new SharedInputChannel(sharedBufferFromGuestThread);
producer.push(new TextEncoder().encode("hello"));
producer.close(); // end of file
```

`Atomics.wait` is unavailable on a browser main thread, so run the guest in a
worker there; waits degrade to a busy-wait otherwise. In browsers,
`SharedArrayBuffer` additionally requires the page to be cross-origin
isolated (`Cross-Origin-Opener-Policy: same-origin` and
`Cross-Origin-Embedder-Policy: require-corp` response headers). Node.js and
worker threads need no special setup.

## Implementation Status

43 of the 46 WASI preview1 functions are implemented (the three
socket-transfer calls are deliberately absent — preview1 sockets are
vestigial and were replaced wholesale in preview2). The filesystem surface
is provided by `useMemoryFS`, or by `useFS` with another backend such as
`ExclusiveOPFSFileSystem`. Both are validated against the full
[wasi-testsuite](https://github.com/WebAssembly/wasi-testsuite) with zero
skipped cases; OPFS runs over a mock store, not a real browser, and fails
only the hard-link case, with `NOTSUP`. `useStdio` provides the stdio subset
only.

| Syscall | Status | Notes |
|-------|----------|---------|
| `args_get` / `args_sizes_get` | ✅ | |
| `clock_res_get` / `clock_time_get` | ✅ | CPU-time clocks are approximated by the monotonic clock |
| `environ_get` / `environ_sizes_get` | ✅ | |
| `fd_advise` | ✅ | Validates the advice; otherwise a no-op |
| `fd_allocate` | ✅ | Rights-checked; grows the file to `offset + len`, never shrinks |
| `fd_close` | ✅ | Preopens are closable |
| `fd_datasync` / `fd_sync` | ✅ | Passed to the backend: no-op success for memory; a real flush for OPFS |
| `fd_fdstat_get` | ✅ | Reports real per-fd flags and rights |
| `fd_fdstat_set_flags` | ✅ | `APPEND` honored by `fd_write` |
| `fd_fdstat_set_rights` | ✅ | Rights may only shrink (`NOTCAPABLE` otherwise) |
| `fd_filestat_get` | ✅ | Stable per-node inodes, real sizes and timestamps |
| `fd_filestat_set_size` | ✅ | Rights-checked; zero-fills growth |
| `fd_filestat_set_times` | ✅ | Validates `fstflags` combinations |
| `fd_pread` / `fd_pwrite` | ✅ | Positional; never move the cursor; `pwrite` ignores `APPEND` |
| `fd_prestat_get` / `fd_prestat_dir_name` | ✅ | |
| `fd_read` / `fd_write` | ✅ | Rights-checked; `APPEND` writes at end of file |
| `fd_readdir` | ✅ | Cookie-paged with `.`/`..` entries and real inodes |
| `fd_renumber` | ✅ | Destination must be open; source is closed |
| `fd_seek` / `fd_tell` | ✅ | `ISDIR` on directories, `SPIPE` on character devices, `INVAL` on negative seek |
| `path_create_directory` | ✅ | Single level; parent must exist |
| `path_filestat_get` | ✅ | `SYMLINK_FOLLOW` honored |
| `path_filestat_set_times` | ✅ | Symlink-aware (lstat-level timestamps) |
| `path_link` | ✅ | Hard links with shared inode and `nlink` accounting; `NOTSUP` on OPFS |
| `path_open` | ✅ | Full `oflags`/`fdflags`/rights semantics; sandboxed path resolution |
| `path_readlink` | ✅ | Silent truncation to the buffer, no NUL |
| `path_remove_directory` | ✅ | `NOTEMPTY` on non-empty directories |
| `path_rename` | ✅ | POSIX replace semantics incl. empty-directory targets |
| `path_symlink` | ✅ | Relative targets only; dangling links allowed |
| `path_unlink_file` | ✅ | Removes symlinks without following |
| `poll_oneoff` | ✅ | Clock subscriptions block the thread (`Atomics.wait`, busy-wait fallback); fd subscriptions report ready immediately by default, or genuine readiness via `SharedInputChannel`/`fdReadiness` |
| `proc_exit` | ✅ | |
| `proc_raise` | ✅ | Exits with `128 + signal` |
| `random_get` | ✅ | |
| `sched_yield` | ✅ | No-op success on a single-threaded host |
| `sock_shutdown` | ✅ | Error reporting only (`BADF` / `NOTSOCK`) |
| `sock_accept` / `sock_recv` / `sock_send` | ❌ | Deliberately absent; superseded by preview2 `wasi:sockets` |

Path resolution is sandboxed per directory fd: `.`/`..`/`//` normalize,
`..` cannot escape the fd, absolute paths and absolute symlink targets are
rejected (`PERM`), intermediate symlinks always expand, and the final
symlink expands only with `LOOKUPFLAGS_SYMLINK_FOLLOW` (loop budget 32,
then `LOOP`).

## Spec conformance notes

uwasi targets WASI preview1. Four behaviors deliberately go beyond or beside
the letter of the preview1 spec; all are defaults chosen for compatibility on
single-threaded JavaScript hosts, and all guest-visible surface remains the
plain `wasi_snapshot_preview1` namespace:

- **CPU-time clocks (`clockid` 2/3) are answered with the monotonic clock.**
  Preview2 dropped these clocks as impractical to implement, and
  [wasi-clocks](https://github.com/WebAssembly/wasi-clocks) documents
  wasi-libc's strategy of emulating them with the monotonic clock — uwasi
  applies the same sanctioned emulation at the host. (wasmtime instead
  rejects these clock IDs.)
- **Without a readiness provider, `poll_oneoff` fd subscriptions report
  ready immediately** with nominal `nbytes` (1 for reads, 65536 for writes)
  rather than actual availability. Wire `usePoll({ fdReadiness })` (e.g. via
  `SharedInputChannel`) for genuine readiness. Preview2 removed byte counts
  from poll results entirely; preview3 removed readiness polling.
- **`poll_oneoff` returns `ENOTSUP` for waits that can never complete**
  (not-ready fds with no way to wait and no clock deadline) instead of
  blocking forever on the only thread. Preview1 does not define this failure
  mode; preview3's completion-based async dissolves the problem.
- **`proc_raise` terminates with exit code `128 + signal` for every
  signal.** There is no signal machinery to deliver to; modern wasi-libc no
  longer calls `proc_raise`, and preview2/preview3 removed signals.

Host-side APIs beyond the preview1 surface (`usePoll`'s `sleep`/
`fdReadiness` options, `SharedInputChannel`) are embedder configuration,
invisible to guests. They intentionally mirror preview2 shapes — a
`WASIFdReadiness` is a `pollable`, a `SharedInputChannel` is an
`input-stream` producer — so a future preview2 host layer can reuse them.

## Releasing

Run **Actions > Release > Run workflow** from `main` with a new stable version,
such as `1.5.0` (no `v` prefix). CI updates and tests both manifests, commits the
version bump, pushes the commit and tag, then publishes to npm.
Existing tags are rejected. If publishing fails after the tag is pushed,
publish from that tag separately rather than rerunning release creation.
