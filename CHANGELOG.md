# Changelog

All notable changes to this project are documented here, in
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format.

**This package is pre-1.0, so breaking changes land in MINOR releases.** The
version number is not a stability promise until 1.0; read the entry.

## [Unreleased]

## [0.5.1] - 2026-12-24

### Security

- **The batch-file check runs in linear time.** A program name with a very long run
  of dots and spaces made `isBatchProgram` take time proportional to the square of
  its length. What counts as a batch file is unchanged. Consumers do nothing.
- Patch the Vite development dependency tree for GHSA-p4f5-76q4-ffq7; dev-server only; the published package is unchanged.

### Changed

- **CI: the lab-certificate gate verifies against the lab's rotated key list.**
  The lab's first signing key is retired: certificates it already issued still
  verify, and nothing new it signs ever can. Consumers do nothing.

- **Releases need a lab-run certificate.** `publish.yml` gains a read-only
  `lab-certificate` job that every publishing job needs: a tag is published only
  when the fancy-labs lab has certified that exact version and commit. Consumers
  do nothing; this changes how releases are cut, not what the package does.
- **Docs:** `AGENTS.md` is now the guide to using this package (install, its entries on the Fancy MCP catalog server, API essentials, traps), and it ships in the package. The contributor notes it held moved to `CONTRIBUTING.md`, and `CLAUDE.md` is now a symlink to it. The README points to the MCP server and to `AGENTS.md`. No code changed; nothing to do.
- CI: re-pin org third-party allowlist to 2614224

## [0.5.0] - 2026-11-02

### Security

- **A `.cmd` or `.bat` is refused if an argument contains a character `cmd.exe` acts
  on.** Windows runs every batch file as `cmd.exe /c <line>`, and on every earlier
  release an unquoted `&` in an argument ran a second command. Any app passing text it
  did not write to a batch file was open to this. Node refuses such spawns outright for
  the same reason (CVE-2024-27980).

  The characters are `&` `|` `<` `>` `^` `%` `"` `!`, line feed and carriage return.
  `open()` throws before anything starts, on every OS. The helper checks again on
  Windows, on the path it resolved. On Linux and macOS a `.cmd` is not a batch file and
  has no such risk: `execvp` starts no shell, and the argument arrives literally. It is
  refused there for consistency only, so a developer on a Mac finds this before a
  Windows user does.

  **BREAKING, for a few callers.** If you pass one of those characters to a batch file,
  `open()` now throws. If you need that, set `windowsVerbatimArguments: true` and quote
  the argument yourself, which also lifts the refusal on Linux and macOS. Plain arguments
  need nothing: flags, `key=value` and paths with spaces all work as before, and any
  program that is not a batch file is unaffected.

### Fixed

- **Windows: a pty with no environment variables now starts.** `env: {}`, and
  leaving `env` out, failed with `CreateProcessW GetLastError=87` on every release,
  because the helper sent one NUL where an empty environment block needs two. The
  child gets an empty environment, as asked: the helper's own variables are still
  not merged in, so most programs want at least `SystemRoot` and `PATH` from you.
  Nothing to do if you already pass `env`.

## [0.4.0] - 2026-11-02

### Security

- **Windows: a bare program name now only ever means the installed program.**
  Before this, a name with no directory part, such as `cmd.exe` or `powershell.exe`,
  could start a same-named file from the host's current directory, from the
  helper's own directory, or through a relative or empty `PATH` entry. A bare
  `.cmd` or `.bat` could also start a same-named script from the `cwd` option or
  from the `env` option's `PATH`. This protects any app that opens a terminal
  while its current directory, or its `cwd` option, is a folder it does not fully
  control. On 0.3.0 and earlier, upgrade.

  The helper now resolves the program itself: the system directory, the Windows
  directory, then absolute `PATH` entries from the environment of the process
  that called `open()`, with `.exe` appended if there is no extension. Linux and
  macOS are unchanged.

  **BREAKING, for a few callers.** A bare name that relied on being in the host's
  current directory or beside the helper no longer resolves, and neither does
  one that relied on a relative `PATH` entry: use `.\tool.exe` or an absolute
  path. A relative path with a directory part (`sub\tool.exe`) now means the
  host's current directory only, where it used to be searched for along `PATH`
  too. If you start programs from the system, or by a name on an absolute `PATH`
  entry, or by a full path, do nothing.

### Changed

- A `.cmd` or `.bat` started by a bare or relative name now sees its full path as
  `%0`. `%~dp0` and the script's arguments are as they were. Start one by an
  absolute path and only the quoting of `%0` can differ. Any other program's
  command line is unchanged, including `argv[0]`.
- The not-found error now states the search rule and how to ask for a program in
  the current directory. It no longer suggests `cmd.exe /c npm`, whose lookup
  starts in the shell's current directory.

## [0.3.0] - 2026-11-02

### Added

- **`windowsVerbatimArguments` on `open()`, for running a shell line on Windows**
  (genie#1428, genie#1431). Node's `child_process` option of the same name: `argv`
  is joined with single spaces and not otherwise quoted, because `cmd.exe` does
  not read the `\"` the default quoting produces. Before this, any line with a
  quoted path failed through `cmd.exe /c`, even with no spaces in the path:
  `'\"C:\...\node.exe\"' is not recognized`.

  **All quoting becomes the caller's, so passing untrusted text through it is
  command injection.** See the README.

  It differs from Node in one place. `argv[0]` stays the program and is quoted if
  it has whitespace, so `C:\Program Files\x.exe` cannot run `C:\Program.exe`; a
  `"` in it, or a NUL in any element, is refused. Without whitespace in `argv[0]`
  the command line is byte-identical to Node's. Through `cmd.exe /s`, wrap the
  line in an outer pair of quotes, as Node's `shell: true` does. Ignored on Linux
  and macOS, as in Node. A non-boolean value throws on every platform.

  The SPAWN frame gained an optional trailing `flags` field, sent only when a flag
  is set. A helper refuses a flag it does not know, rather than ignoring it.

  **What you must DO:** nothing, unless you want the option. The default is off,
  and a spawn without it sends the same bytes and produces the same command line
  as before.

### Fixed

- **`open()` no longer leaves a helper running when it refuses the request.** The
  request was encoded after the helper had started, so `open({ argv: [] })` threw
  with no `Pty` to kill and a helper blocked until the calling process exited. It
  is now checked first. The same exception is thrown, except that a bad request
  now reports itself even when the helper binary is also missing.

  **What you must DO:** nothing.

## [0.2.1] - 2026-11-02

### Fixed

- **Linux and macOS: the shell no longer inherits the helper's other file
  descriptors** (genie#1452). Before exec, the forked child closed only the fds
  it knew about. So any fd the helper had received without close-on-exec rode
  into the shell and everything it ran, for as long as the terminal lived. On
  Genie's Linux VM that was a Chromium DevTools listening socket on :9222,
  which kept accepting connections that nothing answered. The child now closes
  every fd from 3 up, except the pipe that reports a failed exec. On Linux it
  uses `close_range`. On macOS, and on kernels older than 5.9, it loops
  `close()` up to the fd limit, capped at 65536. Failed-exec reporting is
  unchanged and still tested.

  A pure Node consumer was never exposed: Node 22 marks inherited fds
  close-on-exec at startup. The exposure comes from native code in the
  consumer opening an fd without that flag later, as Chromium does in an
  Electron app. Windows was never affected, because the command is created
  with handle inheritance off.

  **What you must DO:** nothing. If you relied on a pty's shell inheriting an
  extra fd from your process, which was never supported, pass what it needs
  explicitly (an env var, a path, a socket address).

## [0.2.0] - 2026-10-20

Four process-lifetime fixes asked for by Genie 2.0.0-beta.33. Every one is
proven by `test/live/lifecycle.live.mjs` on real CI runners. That suite was red
against 0.1.4 first and is green with these fixes.

### Changed

- **BEHAVIOUR CHANGE: a pty now dies with the process that opened it.** If the
  controlling process exits, crashes or is killed outright, every helper it
  owned hard-kills its whole tree and exits. On Windows the job object is
  terminated at once. On POSIX the process group gets SIGHUP, up to 250 ms to
  leave, then SIGKILL. Before this, on Linux and macOS, every pty and
  everything it started kept running with nobody left to read or stop it, so a
  restarted app started duplicates. CI measured 10 helpers, 10 children and 10
  grandchildren all still alive 2 s after the controller was SIGKILLed on
  0.1.4. Now it is 0 / 0 / 0 on all four live platforms.

  **What you must DO:** nothing, unless you relied on terminals surviving the
  process that opened them. There was never a supported detached mode, so
  that only ever worked by accident, and only on POSIX. If you want terminals
  to outlive your UI, open them from a long-lived host process, as
  `fancy-term-host`'s pty host already does. That host stays their controller,
  so this change does not affect it.

  On Windows the old behaviour was already this one, but only by accident.
  CI measured 0 survivors on 0.1.4 there, because a Node controller put the
  helper in libuv's kill-on-close job. Spawning the helper detached (next entry)
  removes that, and the helper now does it itself.

- **Windows: the helper no longer has a console of its own.** It is spawned
  detached (`DETACHED_PROCESS`) instead of with a hidden console, which saves
  one `conhost.exe` (about 8 MB) per pty. Measured in CI: 2 conhosts per helper
  on 0.1.4, 1 now (the pseudoconsole's own). Nothing to do. The helper's stdio
  is still the three pipes, and no console window can appear.

### Added

- **`pty.childPid`**: the pid of the command itself (`argv[0]`), sent by the
  helper right after the command is created and before its first output. So it
  is set by the first `onData`, and stays `undefined` if the command never
  started. **`pty.pid` is unchanged**: it is still the helper's pid, and
  killing it still takes the whole tree.

- **`pty.kill({ graceMs })`**, a graceful stop. On Windows it types Ctrl-C into
  the console. On POSIX it sends SIGTERM to the process group. If the whole
  tree, grandchildren included, has not exited within `graceMs`, it is
  hard-killed. **`pty.killedBy`** (`"graceful"` | `"forced"` | `null`) and a
  new second argument to `onExit`, `{ killedBy }`, report which happened.
  `kill()` with no argument is unchanged: an immediate hard kill, now reported
  as `"forced"`. Existing `onExit(code => …)` listeners keep working. Note
  that an interactive shell at its prompt ignores both Ctrl-C and SIGTERM, so
  a bare shell always ends `"forced"`. The graceful path is for the workers
  running inside it.

  **`"graceful"` means the tree exited by itself after the polite signal. It
  does not mean the program finished its work.** Whether Ctrl-C or SIGTERM
  lets a job complete is up to the program. One case worth checking before you
  rely on it: PHP on Windows has no `pcntl`, and as far as we know Laravel's
  `queue:work` cannot trap Ctrl-C there, so it would stop mid-job and still be
  reported `"graceful"`. That is not measured. On POSIX, `queue:work` treats
  SIGTERM as "finish the current job, then stop".

- Protocol: a `PID` frame (`0x84`), a `KILLED` frame (`0x85`), and an optional
  `[graceMs u32]` payload on `KILL`. See `native/proto.md`. The empty `KILL` is
  the 0.1.x frame and keeps its meaning.

### Fixed

- **Windows: a process the command starts in its first instant can no longer
  escape the tree kill.** The command used to be assigned to the job object
  only after it had started running. Anything it launched in that window was
  born outside the job, so neither `kill()` nor the helper's death could reach
  it. It is now created suspended, assigned, then resumed. The window was too
  narrow to hit on demand, so the test holds it open with a test-only helper
  setting (`FANCY_PTY_TEST_ONLY_ASSIGN_DELAY_MS`): red on 0.1.4, green now.
  Only a descendant that is not attached to the pseudoconsole could escape.
  One that stays on the console dies when the console closes anyway, which the
  first red run showed.

## [0.1.4] - 2026-10-15

### Fixed

- **A write to a helper that has already exited no longer throws an uncaught
  `EPIPE`.** `kill()` (or `write`/`resize`) in the window between the helper's
  death and the `close` event wrote into a pipe whose reader was gone. Node
  reports that as an `error` event on the helper's stdin, which had no listener,
  so it was thrown from `process.nextTick`. In Electron that is the main-process
  "A JavaScript error occurred" dialog, a synchronous GTK dialog on the main
  thread: measured in Genie 2 on Linux, where a front-door Caddy that could not
  bind its port exited and Genie's immediate stop hit the window. Genie froze
  behind a dialog nobody could see.

  The helper's stdin now has an `error` listener. `EPIPE` and
  `ERR_STREAM_DESTROYED` mean the helper is gone, which `close` (or the Exit
  frame) already reports with what actually happened, so they are dropped. Any
  other stdin error goes to `onError` like every other fault (and to stderr when
  nobody listens, #1). Nothing is thrown. A caller observes no change except
  that the crash is gone.

  Test: `src/__tests__/stdin-epipe.test.ts` uses a helper that closes its stdin
  and stays alive, so the window is reproduced every run. Its control first shows
  that a plain write gets `EPIPE`; the check counts uncaught exceptions. It is red
  on 0.1.3 (`[ 'write EPIPE' ]`) and green with the fix, run in a Linux VM.

- **A helper that cannot start now names fancy-pty and its path on every
  platform, not only on Windows.** A non-executable helper is a synchronous
  throw on Windows (EFTYPE), which 0.1.0 already wrapped. On POSIX it is an
  `error` event (EACCES), and a missing path is ENOENT everywhere. Those arrived
  as a bare `spawn EACCES` naming neither the package nor the file. An error
  before the helper's `spawn` event is now worded "fancy-pty: could not start
  the helper at <path> (<code>)", with the original as `cause`. After `spawn`,
  errors pass through unchanged. The test that covered this asserted only the
  Windows half, so it was red on the Linux CI runner for 0.1.3. It now asserts
  the same promise on every platform.

### Added

- **`npm run verify:flash` — a live Windows check that no console window ever
  APPEARS during a spawn/kill cycle** (`fancy-term-host` #4), plus the probe it
  runs on. No consumer-visible change; this measures a claim that was previously
  only argued.

  The claim was architectural and sound — this package ships no agent process,
  so there is no second executable to pop a window the way node-pty's legacy
  ConPTY agent did. But `fancy-term-host`'s 0.10.0-rc.1 notes said #4 was "in
  the Windows VM acceptance set" and "re-proved rather than assumed", and when
  that was checked against the acceptance record it was **not there** — the
  smoke covered the window and the helper was spawned with `windowsHide`, but
  nothing asserted "no console flashed" as its own control. A confident sentence
  stood in for a measurement.

  Measured now, on `win32-x64`, 8 spawn/kill cycles against 0.1.3: 8
  `PseudoConsoleWindow`s created, **0 ever shown**. The discriminator is the
  `EVENT_OBJECT_SHOW`, not the window — ConPTY creates one per pty regardless,
  so counting windows would have produced a false positive on correct code.

  `--verify` runs a **positive control first** and reports VOID rather than PASS
  if the probe cannot see a console it opened itself: a flash lasts tens of
  milliseconds, and an instrument that cannot catch one is indistinguishable
  from a package that never flashes. Proven to go red as well — a deliberately
  flashing subject gives 6 visible shows and exit 1.

  Known limit, stated rather than rounded off: this runs on an interactive
  desktop, while #4 appeared under the windowless detached service host.

## [0.1.3] - 2026-10-10

### Fixed

- **A spawn failure is now visible to the HOST, not only to a terminal that may
  not exist** (#1). `onError` was the only channel, and `fancy-term-host`
  forwards it into the terminal data stream — correct for a pty that opened and
  then broke, useless for one that never opened. In a packaged Electron app the
  0.1.2 asar bug therefore left `pid -1` and nothing else; it was diagnosed from
  the *shape* of the failure rather than from anything this package said.

  An `error` with **no registered listener** now also goes to `process.stderr`,
  which is Node's own convention for an unhandled `error`: do not swallow it.
  It deliberately does **not** throw the way `EventEmitter` does — crashing an
  Electron main process over one failed terminal is worse than a loud line —
  and the check happens at **emit** time, not at `open()` time, so a caller that
  registers `onError` on the line after `open()` is never second-guessed and
  never printed over.

  This changes nothing a caller can observe except that a fault nobody listened
  for becomes visible. The alternatives all altered `open()`'s synchronous,
  node-pty-shaped contract, which exists so consumers need no adapter change.

- **A synchronous spawn failure now names the package and the path.** `spawn`
  fails two different ways, measured rather than assumed: a directory or a
  nonexistent path emits an **async** `error` (ENOENT), while a non-executable
  *file* **throws synchronously** (EFTYPE on Windows). The sync half already
  reached the caller, but as a bare `spawn EFTYPE` naming neither this package
  nor the file — and whoever reads that is debugging someone else's library.

### Added

- `src/__tests__/unheard-error.test.ts`. Its fixture is a **directory**, which
  is the only construct that reproduces the real shape: the `existsSync`
  pre-flight PASSES and the spawn then fails asynchronously — exactly what the
  asar bug did, where Electron's patched `fs` said yes and the unpatched
  `spawn` said no. The first draft used a `.ts` file and failed for the wrong
  reason, which is how the two failure modes came to be measured.

## [0.1.2] - 2026-10-10

### Fixed

- **The helper could not be spawned from inside a packaged Electron app.** This
  is the one that mattered: in a packaged app the module lives at
  `resources/app.asar/node_modules/@particle-academy/fancy-pty/`, so
  `packageRoot()` resolved INTO the archive and the helper path named the
  archive — while the executable sat correctly on disk under
  `resources/app.asar.unpacked/.../bin/<platform>-<arch>/`.

  **Electron patches `fs` to redirect reads of unpacked files; it does not patch
  `child_process.spawn`.** So the pre-flight `existsSync` SUCCEEDED and the
  spawn then failed on a path the OS cannot execute. A terminal came back
  `pid -1`, no helper process ever appeared, and the error message blamed
  `asarUnpack` — advice for a problem the consumer did not have, since their
  `asarUnpack` was correct.

  Any path segment ending `.asar` is now rewritten to `.asar.unpacked`
  (exported as `unpackedPath`). Not just `app.asar`: Electron allows
  arbitrarily named archives and `asarUnpack` always produces
  `<name>.asar.unpacked`, so hardcoding the common name would have fixed it for
  the reporter and nobody else. The match is anchored to the segment end, so it
  is idempotent and leaves `app.asar.unpacked` and `my.asar.backup` alone.

  `node-pty` never hit this because its whole package is unpacked and its
  `.node` loads through `process.dlopen`, which Electron *does* patch.

  Found by `claude · tynn` on an INSTALLED build. **Nothing in this repo could
  have caught it**: the live suite, 21 unit tests and all six CI targets were
  green throughout, because every one of them runs from an unpacked tree.
  Packaging is a different environment rather than a different configuration.
  `src/__tests__/asar.test.ts` is the cheapest stand-in — the rewrite is pure
  string work, so it needs no Electron, no build and no installer.

  An explicit `helperPath({ dir })` is deliberately NOT rewritten: that is the
  consumer's own claim about where the binary is, and silently changing it would
  make their override mean something they did not say.

### Added

- **The live suite asserts issue #4 directly: the pty's console exists but is
  NOT VISIBLE.** The child reports its own `GetConsoleWindow` /
  `IsWindowVisible` from inside the pty, so the check needs no desktop, no
  interactive session and nobody watching a screen — and it runs on every
  Windows CI pass rather than once by eye.

  It closes a gap `claude · tynn` named honestly in their Windows VM
  acceptance: that run is headless over CDP in session 0, so "no window
  appeared" is not something the VM can observe. This checks the same fact from
  inside the process instead.

  Note the shape, because the obvious assertion is wrong: a ConPTY child ALWAYS
  has a non-null console HWND, since conhost creates a window and never shows
  it. Non-null is correct and expected; VISIBLE is the failure. An earlier probe
  asserted non-null was the bug and invented one.

## [0.1.1] - 2026-10-10

### Changed

- **The helper binaries are stripped, cutting the package from 13.64 MB to a
  fraction of it.** Measured from the published 0.1.0 tarball: the Linux
  helpers were **5.60 MB and 5.48 MB** against Windows' 0.30 MB — 18x — because
  ELF and Mach-O carry debug symbols INSIDE the binary where Windows puts them
  in a separate `.pdb`, which was already excluded. Built with
  `-C strip=symbols`.

  Nothing a consumer does changes. The trade is that a crash backtrace loses
  function names; panic messages keep their file and line regardless, since
  those compile in as static strings, and this is ~700 lines of straight-line
  syscalls with no recursion.

  It took shipping 0.1.0 to see this: the arch gate checks the binaries are
  *correct*, and had no opinion on whether they were *fat*.

## [0.1.0] - 2026-10-10

### Added

- **The Windows backend, end to end.** ConPTY through the in-box `kernel32`
  pseudoconsole API: spawn with `argv`/`cwd`/`env`, read, write, resize, kill
  via a job object, and exit reporting. No `conpty.dll`, no `OpenConsole.exe`,
  no redistributable of any kind.
- **The per-pty helper executable**, built by `rustc` alone — no `Cargo.toml`,
  no crates, Rust std with hand-written `extern "system"` declarations. Linked
  with `-C target-feature=+crt-static` so it runs on a bare Windows with no
  Visual C++ redistributable installed; a missing redistributable makes every
  `.node` addon fail as `Cannot find native binding`, which reads like a missing
  file rather than a missing runtime.
- **The framed stdin/stdout protocol** (`native/proto.md`) and its JS codec,
  with `stderr` left free for diagnostics so a crashing helper can still say why
  without corrupting the stream.
- `npm run verify:pty` — the live suite: real shells, the execution oracle,
  resize, kill, a failed spawn, an orphan sweep, and the leak bar. It opens with
  a **positive control** (hold 20 ptys, confirm the gauges rise), because a leak
  check that has never seen its gauges move cannot go red.
- `prepublishOnly` reads every shipped binary's own PE / ELF / Mach-O header and
  compares the machine field with the directory it sits in. A present-files
  check is what let a host-arch `conpty.dll` ship green on a cross-arch build.

### Notes

- **The helper resolves IN PLACE under the install directory and is never
  extracted to a temp path.** A hard constraint, not an implementation detail:
  Genie's upgrade teardown kills and *names* everything running from the install
  dir, so a helper in `os.tmpdir()` would be invisible to that sweep and one
  stuck helper could jam an upgrade with nothing able to name it.
- **ESM with an `exports.import` condition.** Measured rather than chosen: a
  built ESM Electron main bundle leaves packages external, and Node refuses a
  named import from a CJS package with getter-defined exports. CJS is carried
  too, for everyone else.
- **The POSIX backend** — `posix_openpt` / `grantpt` / `unlockpt` / `ptsname`,
  then `fork` + `setsid` + `ioctl(TIOCSCTTY)` + `dup2` + `execvp`, with a
  CLOEXEC errno pipe so a failed exec is reported rather than appearing as a
  shell that exited 127. Verified by the live suite on real CI runners:

  | platform | per pty | threads | handles / fds | memory |
  |---|---|---|---|---|
  | `win32-x64` | 32 ms | 0.000 | 0.000 OS handles | 0.009 MB |
  | `linux-x64` | 3 ms | 0.000 | 0.000 fds | 0.036 MB |
  | `linux-arm64` | 2 ms | 0.000 | 0.000 fds | 0.021 MB |
  | `darwin-arm64` | 12 ms | 0.000 | 0.000 fds | 0.044 MB |

  `darwin-x64` and `win32-arm64` cross-compile clean but have not run — nothing
  in CI hosts them natively, and "builds" is not "works".
- **The leak check measures the bar's own units** — threads, OS handles/fds and
  RSS (`test/live/process-stats.mjs`). An earlier version gauged `libuv` handle
  counts, which are Node's event-loop handles rather than OS handles, and did
  not measure threads at all; it reported a pass against a threshold it was not
  measuring. An unavailable metric is now skipped out loud rather than scored
  as zero.
- `npm run lint` typechecks the helper for **all six** targets, not just the
  host. `c_char` is unsigned on `aarch64-linux` and signed elsewhere, so
  hardcoded `i8` C-string pointers compiled on four targets and failed on one;
  a `cfg`-heavy file is only as checked as the targets you compiled it for, and
  the arms you did not compile are unparsed rather than merely untested.

<!--
Nothing has been released yet. The first publish needs the npm name to exist,
which is a one-time authenticated step only the owner can perform; see
.ai/knowledge/publishing.md in the envelope.
-->
