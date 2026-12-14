# cvc5-wasm

[cvc5](https://cvc5.github.io/) 1.5.0 compiled to WebAssembly as a **library**:
one persistent module, one synchronous `solve(script)` call, no per-query
process startup.

```js
const M = await createCvc5();                 // once per session
M.solve("(set-logic ALL)\n(check-sat)\n");    // "sat\n", synchronous, many times
```

The wasm instance, the C++ runtime and the heap stay alive for the whole
session; every `solve` call starts from a clean solver.

Releases carry the built artefacts: fetch `cvc5-wasm-<tag>.zip` (or `.tar.gz`)
from the [releases page](https://github.com/AndreasLoow/cvc5-wasm/releases) and
serve `cvc5.js` and `cvc5.wasm` side by side.

## Why this exists

The web verifier in [cse-exe](https://github.com/AndreasLoow/cse-exe) runs in
the browser and checks a program by sending cvc5 a stream of small SMT-LIB
queries -- 87 of them for its `swap` example alone, none of which takes long to
solve.  For that workload the cost is not solving; it is getting to the solver.

cvc5 attaches `cvc5-Wasm.zip` to every release, but that is the *command-line
binary* compiled with emscripten, and its only entry point is `main`.  Every
query means writing the script into the emscripten virtual filesystem, calling
`callMain`, and letting cvc5 start up, parse, solve and shut down again --
about **56 ms** per query in Chromium on the machine these numbers come from,
whether the query is trivial or real, and **6.9 s** for one pass of those 87
queries.  Driving `main` also needs three workarounds: the glue is not
`MODULARIZE`d and rejects `wasmBinary`/`instantiateWasm`; `callMain` leaks the
wasm stack and dies after roughly 137 calls; and `--early-exit` skips
destructors and leaks megabytes of heap per call.

This repository builds the same cvc5 -- same version, same tag, sources
unpatched but for [two build fixes](#the-patches-to-cvc5) -- as a *library*
behind a small C++ wrapper with a real entry point.  The module is instantiated
once per session and each query is a plain synchronous function call, so
startup is paid once, all three workarounds go away, and a query costs
**1.5 ms** instead of 56 ms, with the 87-query pass at **0.66 s** instead of
6.9 s.  What it does not change is the interface: queries go in as SMT-LIB
text and answers come out as the text cvc5's binary would have printed, so a
consumer that already builds scripts and reads verdicts does not have to change
how it talks to the solver.

## What is in a release

| file | what it is |
|---|---|
| `cvc5.js` | emscripten glue: a `MODULARIZE`d factory in classic-script form, named `createCvc5` |
| `cvc5.wasm` | the solver, a separate file so it can be served as `application/wasm` and streamed |
| `VERSION.json` | cvc5 version and commit, emsdk version, patches applied, build date, the link line |
| `LICENSE`, `THIRD-PARTY-LICENSES` | cvc5 is BSD-3-Clause; every licence file the statically linked dependencies ship, in full |
| `README.md` | the API, as below |

## Loading

`cvc5.js` is a classic script (not an ES module), so all three of these work:

```js
importScripts("cvc5.js");                                       // classic worker
const M = await createCvc5({ locateFile: (f) => base + f });

const createCvc5 = require("./cvc5.js");                        // node
const M = await createCvc5();

// <script src="cvc5.js"></script>                              // page
createCvc5().then((M) => ...);
```

No cross-origin isolation is required: the build uses no threads and no
`SharedArrayBuffer`, so it runs on a page served with plain static headers, with
no `Cross-Origin-Opener-Policy` or `Cross-Origin-Embedder-Policy`.  Cold
instantiation from a local server costs about 200 ms in Chromium and about
1.6 s in Firefox, once per session.

## API

```js
M.solve(script: string): string   // run one whole SMT-LIB 2.6 script
M.reset(): void                   // throw away solver state
M.version(): string               // "1.5.0"
M.heapSize(): number              // current wasm heap size in bytes
```

Underneath, the module exports three C functions -- `cvc5_solve`, `cvc5_reset`,
`cvc5_version` -- plus `malloc` and `free`; the JavaScript methods above copy
the strings in and out for you.

### Output contract

* The returned string is **only** what the script's commands print: `sat`,
  `unsat`, `unknown`, `success` (when `:print-success` is on), the results of
  `(get-model)`, `(get-value ...)`, `(get-info ...)`, and so on -- exactly what
  the cvc5 binary would print on stdout.  For a script whose only printing
  command is `(check-sat)`, the trimmed result is exactly `sat`, exactly
  `unsat`, or begins with `unknown`.
* Every C++ exception -- `CVC5ApiException`, parser errors, option errors,
  `std::bad_alloc`, anything -- is caught inside `cvc5_solve` and rendered as
  `(error "message")` in the returned string, with the same quoting cvc5 itself
  uses.  No cvc5 exception escapes into JavaScript as a thrown value -- see
  *When `solve` throws* for the two runtime-level ones that can -- and a
  rejected script leaves the module able to answer the next one.  A successful
  run never contains the substring `error`.
* Parser errors carry their location, the way the binary prints them:
  `(error "Parse Error: query:1.13: Symbol 'foo' not declared as a variable")`.
  (`query` is the input name the wrapper gives the parser.)
* Warnings and `--verbose` chatter go to emscripten's `printErr` (stderr under
  node), never into the returned string.
* Results print SMT-LIB style: `unknown`, not the `unknown (INCOMPLETE)` cvc5
  prints for a stream whose output language it has not been told.  Declaring
  that language is the one option the wrapper sets on the solver
  (`output-language=smt2`); the binary sets it too, from its input language, and
  a script can still override it.  Everything else belongs in the script.

### When `solve` throws

Never for anything the solver has an opinion about -- a rejected script,
an unknown option, a resource-out are all `(error ...)` or `unknown` strings.
There are exactly two exceptions, both from the runtime rather than from cvc5:

* `RuntimeError` -- the wasm instance trapped, which a genuine cvc5 crash is.
  The instance is dead for good; build a new one with `createCvc5()`.  See
  *Crashes*.
* `RangeError: Maximum call stack size exceeded` -- input nested thousands of
  levels deep exhausted the engine's call stack.  The module survives this and
  answers the next query normally.  See *Very deeply nested input*.

Treating any throw as "make a fresh instance" is always safe; distinguishing
them only saves the cost of doing so unnecessarily.

### State between calls

**The shipped design is design 1: a fresh `TermManager`, `Solver` and
`SymbolManager` per call**, destroyed when the call returns, so isolation is
structural rather than something the wrapper has to maintain.  Put every option
a query needs into the script itself.

Both designs were measured.  `src/cvc5_wasm.cpp` also
implements design 2 -- one `TermManager` kept for the session, with a fresh
`Solver` and `SymbolManager` per call, which is exactly what cvc5's own
`ResetCommand` does for SMT-LIB `(reset)` (`Cmd::resetSolver` destroys the
solver and reconstructs it on the same term manager with its original options)
-- behind `-DCVC5_WASM_PERSISTENT_SOLVER`, and `DESIGN=2 ./build.sh` links it.
Measured with the same `npm test` harness under node (on the `-fexceptions`
build; the comparison, not the absolute numbers, is the point):

| design | trivial query | swap corpus | heap after 20 corpus passes |
|---|---|---|---|
| 1 -- fresh solver per call (**shipped**) | 2.37 ms | 0.86 s | 1.00x |
| 2 -- session `TermManager`, `(reset)` per call | 2.47 ms | 1.02 s | **3.00x** |

Design 2 keeps nothing worth keeping warm: what it holds on to is a term
manager whose caches the reset invalidates anyway, so it is slightly slower
*and* it accumulates nodes across queries -- 25 MB grows to 77 MB over 1740
calls, which fails the leak test.  Design 1 ships.

Note that plain SMT-LIB `(reset)` is not enough on its own for design 2:
cvc5's `SymManager::reset()` resets the symbol table but leaves its logic flag
set, so the next script's `(set-logic ...)` fails with `Only one set-logic is
allowed`.  Hence the fresh `SymbolManager`.

`M.reset()` throws away whatever solver state the module holds (under design 1
there is none between calls, so it only drops the cached result string).  It is
not needed for isolation, and it cannot recover from a crash.

### Crashes

A genuine cvc5 crash -- an internal error that would be a signal natively, such
as an unguarded `seq.nth` under nested quantifiers -- is a wasm trap.  It kills
the instance for good: `solve` then throws a `RuntimeError` and every later call
does too.  That is deliberate, and the JavaScript side does not swallow it into
an `(error ...)` string, because the instance is dead and the host has to know
to build a new one.  Call `createCvc5()` again for a fresh instance.

Timers cannot fire while a synchronous wasm call owns the only thread, so
`(set-option :tlimit N)` and `--tlimit` never trigger.  Use
`(set-option :rlimit N)`, cvc5's deterministic resource limit, instead.  The
build has no Asyncify and no pthreads.

### Very deeply nested input

cvc5 walks nested terms recursively, so nesting depth costs stack.  The build
therefore sets `-sSTACK_SIZE=8388608`, matching the 8 MB cvc5 gets natively,
rather than emscripten's 64 kB default: with the default, a term nested about
5000 deep overflows the wasm stack, which is a trap -- it corrupts memory and
kills the instance.  With 8 MB, the engine's own call-stack limit is reached
first, and that is a clean, recoverable `RangeError: Maximum call stack size
exceeded`: the module survives it and answers the next query normally.  Under
node the crossover is somewhere above 5000 nesting levels; the 87 real queries
in `bench/swap/` are nested 32 deep.

The reserved stack is why the heap starts at 25 MB rather than 17 MB.  It does
not otherwise cost anything: the leak test shows the heap flat across 1740
calls.

## Measurements

The timings below were taken with the 1.4.2 build and have not been taken
again for 1.5.0; the sizes are those of the 1.5.0 build.  All timings are
from one machine: a 4-core x86-64 Linux container, node
22.22.2, headless Chromium 156 and Firefox 157 driven by playwright, the page
served over `http://localhost` with plain static headers.  Native cvc5 1.4.2
(the official Linux static binary) does the corpus in 0.91 s and a trivial
query in 7 ms per process on this machine, against the 0.7 s and ~8 ms measured
on the macOS machine the corpus was captured on, so the two are comparable.

Trivial query is `(set-logic ALL)\n(check-sat)\n`, the mean of 100 calls after
20 warm-up calls.  Swap corpus is one pass of the 87 queries in `bench/swap/`.

| where | trivial query | swap corpus | target |
|---|---|---|---|
| native cvc5 1.4.2, one process per query | 7 ms | 0.91 s | -- |
| **this build, node 22** | **1.4 ms** | **0.47 s** | trivial < 3 ms |
| **this build, Chromium 156** | **1.5 ms** | **0.66 s** | trivial < 10 ms, corpus < 2 s |
| this build, Firefox 157 | 1.5 ms | 0.6 s | -- |
| `cvc5-Wasm.zip` 1.4.2 via `callMain`, Chromium 156 | 55.7 ms | 6.9 s | -- |

Every target is met, with the corpus in Chromium within about 30% of the 0.5 s
z3 (npm `z3-solver`) takes for it in the consumer.  A query costs a fifth of
what a native process does, because the module is already up: the remaining
per-call cost is building and tearing down one solver.  Firefox is no longer
the outlier it was: Firefox 153 ran this code about 4x slower than Chromium,
and 157 matches it.  Repeated runs of the same build vary by roughly 20%, so
read these to two significant figures at most.

The `cvc5-Wasm.zip` row is cvc5's own artefact measured the way the consumer
drives it today, in the same browser on the same machine
(`node test/compare/compare.mjs`); it is the thing this repository replaces.

### Sizes

| file | raw | gzip -9 |
|---|---|---|
| `cvc5.wasm` (`-fwasm-exceptions`, shipped) | 22,102,739 | 4,604,185 |
| `cvc5.wasm` (`-fexceptions`, 1.4.2) | 30,589,240 | 5,600,649 |
| `cvc5.js` | 71,126 | ~19 kB |
| (`cvc5-Wasm.zip` 1.4.2's `cvc5.wasm`, for comparison) | 29,168,897 | 5,308,100 |

Each release's notes carry the exact byte counts of what it ships.  The shipped
wasm is 7 MB *smaller* than cvc5's own CLI build of the same version, which is
a reversal: against 1.3.4's `cvc5-Wasm.zip` it was 3 MB larger.  cvc5's wasm
CLI grew from 18.9 MB to 29.2 MB in 1.4; this build did not, because it links
only `libcvc5.a` and `libcvc5parser.a` and drops everything that exists for the
command line.  The `-fexceptions` build is 8.7 MB larger again, and that is
entirely the exception model: JavaScript-based exceptions add landing pads and
`invoke_*` thunks throughout.

### Exceptions: `-fexceptions` versus `-fwasm-exceptions`

The shipped build uses `-fwasm-exceptions`, the wasm exception-handling
proposal.  `EXCEPTIONS=js ./build.sh` builds the same thing with
`-fexceptions`, emscripten's JavaScript-based exceptions, which is measurably
worse on every axis:

| build | `cvc5.wasm` | node trivial | node corpus | Chromium trivial | Chromium corpus | Firefox trivial | Firefox corpus |
|---|---|---|---|---|---|---|---|
| `-fwasm-exceptions` (shipped) | 21.8 MB | 1.4 ms | 0.47 s | 1.5 ms | 0.66 s | 1.5 ms | 0.6 s |
| `-fexceptions` | 30.6 MB | 2.8 ms | 1.1 s | 3.3 ms | 1.4 s | 3.5 ms | 1.4 s |

Both pass all six node tests and both browser test pages, and deeply nested
input behaves the same either way (see above) -- though with 1.4.2 the
`-fexceptions` build sits right on the 3 ms node target, at 2.6 to 3.3 ms
across runs, where the shipped one has a factor of two in hand.  Wasm exception handling needs
support in the runtime -- Chrome 95+, Firefox 131+, Safari 15.2+, node 16+ --
and every browser and node version this repository targets qualifies.  Those
are the versions for the *legacy* encoding, which is what emsdk 6.0.8 still
emits by default (`WASM_LEGACY_EXCEPTIONS` is on); the standardised `exnref`
encoding needs much newer runtimes, so an emsdk bump that flips that default
is a browser-support change and wants re-checking here.  The
`-fexceptions` build stays one environment variable away, with no change to the
API, for a runtime that lacks it.

### The patches to cvc5

cvc5's sources are otherwise untouched, but `patches/` holds two of them.

#### 0001: seed GMP's random state lazily

This one is why the targets are met.  Without it
(measured on the `-fexceptions` build) the trivial query costs 38 ms under node
and 43 ms in Chromium, and the corpus 4.1 s and 4.4 s -- about 4x over target,
with nothing to show for it.

Profiling with `node --cpu-prof` said 79% of a trivial query was GMP bignum
arithmetic under `gmp_randseed_ui`.  GMP seeds its Mersenne-Twister state by
"mangling by powering": a modular exponentiation with a 19937-bit modulus.
With GMP's assembly routines that is a millisecond or two; in WebAssembly,
where GMP is built from generic C, it is about 15 ms.  cvc5 pays it twice per
query when driven as a library -- once for the `Random` that `Solver::Solver`
constructs, once when `SolverEngine::finishInit` re-seeds the process-wide
`Random` singleton -- and nothing in a normal solve ever reads that state:
it is reachable only through `Random::getGMPRandstate()`, whose only callers
are `Integer::mkRandom` and `BitVector::mkRandom`.

The patch initializes and seeds the state on first access instead of in the
constructor and in `setSeed`.  Callers see exactly what they saw before -- a
state seeded with the current seed, re-seeded after every `setSeed` -- and the
per-query cost disappears.  `std::mt19937_64`, which cvc5 actually uses for
random decisions, is still seeded eagerly on every `setSeed`, so a query's
random decisions do not depend on what earlier queries drew.  It is worth
sending upstream.

As of 1.5.0 upstream has still not touched `src/util/random.cpp`, so the patch
applies to it unchanged.

#### 0002: build the dependencies with the parent's exception model

Under Emscripten, cvc5 1.4 compiles LibPoly and CaDiCaL with a hard-coded
`-fexceptions`, because emcc's default `-fignore-exceptions` would discard the
landing pads their frames need when a cvc5 exception unwinds through them.
That is right in itself, but it ignores what the rest of the build uses: with
`-fwasm-exceptions` the build ends up with two incompatible exception models,
and the link fails with a few hundred undefined `__resumeException` and
`invoke_*` symbols out of `libpicpolyxx.a` and `libcadical.a`.  cvc5's own
objects are fine -- clang takes the wasm model when given both flags -- so it
is only these two sub-builds.  The patch makes them take the model the parent
build uses; a default build, which passes neither flag, still gets
`-fexceptions`.  `FindCoCoA.cmake` has the same hard-coding, left alone because
this build does not pass `--cocoa`.

Both are worth sending upstream.  `build.sh` applies them and commits them in
the cvc5 checkout, because cvc5 appends `-modified` to the version it reports
for a dirty worktree, and the contract above says `M.version()` is `"1.5.0"`.
`VERSION.json` names them.

## Tests

`npm test` runs six tests against `dist/` under node:

1. **trivial** -- `(set-logic ALL)(check-sat)` is `sat`, and `version()` is `1.5.0`.
2. **swap corpus** -- each of the 87 real queries in `bench/swap/` gives the
   verdict native cvc5 gives (`bench/swap/expected.tsv`, captured from 1.3.4
   and unchanged by 1.4.2 and 1.5.0).
3. **isolation** -- a declaration, an option and a `set-logic` from one call
   cannot be seen by the next.
4. **errors do not kill** -- 300 rounds of a rejected script followed by a good
   one.
5. **leak** -- 20 passes of the corpus (1740 calls): identical answers, and the
   heap stays within 2x of its size after the first pass (it does not move:
   25,690,112 bytes both times).
6. **timing** -- per-call milliseconds for the trivial query and the total for
   one pass of the corpus.

`npm run test:browser` runs tests 1-4 and 6 in headless Chromium and Firefox
via playwright (`npm i -D playwright && npx playwright install chromium
firefox`), inside a **classic** worker that loads `cvc5.js` with
`importScripts`, served without COOP/COEP.  `npm run serve` serves the same
page at <http://localhost:8080/> for a manual run.

Both run against `dist/`; point them elsewhere with an argument
(`node test/run.cjs path/to/dist`) or `DIST_URL` (`DIST_URL=/.build/dist-wasmeh
npm run test:browser`).

`node test/compare/compare.mjs` measures cvc5's own `cvc5-Wasm.zip` through
`callMain` in the same browser, for the comparison row above; it needs that zip
unpacked into `.build/cli/` first (the file says how).

## Rebuilding

```sh
./build.sh          # ~1 h on 4 cores; writes dist/
npm test
npm run test:browser
```

`build.sh` is self-contained: it clones emsdk (pinned to **6.0.8**, the version
cvc5 1.5.0's `INSTALL.rst` and CI require -- its CMake rejects anything older)
into `.build/emsdk`, clones cvc5 at tag **cvc5-1.5.0** into `.build/cvc5`,
applies `patches/`, configures it the way cvc5's own wasm CI does

```sh
./configure.sh unrestricted --static --static-binary --auto-download --wasm=JS \
    -DCMAKE_CXX_FLAGS=-fwasm-exceptions
```

builds only `libcvc5.a` and `libcvc5parser.a` (the command-line binary is not
needed), links `src/cvc5_wasm.cpp` against them with `em++`, and writes `dist/`.
Three things are worth knowing about that configure line:

* `-DCMAKE_CXX_FLAGS=-fwasm-exceptions` -- cvc5 reports errors by throwing,
  and emscripten drops `catch` handlers unless exceptions are compiled in.
  cvc5's own build only adds `-fexceptions` for C.  See *Exceptions* above for
  why the wasm flavour.
* no `--ninja` -- LibPoly's CMake declares two rules for `libpoly.a` when the
  target has no shared libraries, which Ninja rejects and Make tolerates.
* `unrestricted` -- 1.4's name for what 1.3 called `production`.  It is what
  cvc5's own wasm CI and its official binaries use; `stable` and `safe` disable
  features, and `bench/swap/expected.tsv` was captured from an unrestricted
  build.

The link line is in `link_wrapper` in `build.sh`; `VERSION.json` records it
verbatim.  `-sSTACK_SIZE=8388608` is explained under *Very deeply nested
input*.

Knobs: `DESIGN=1|2`, `EXCEPTIONS=wasm|js`, `JOBS=n`, `BUILD_ROOT=...`,
`DIST_DIR=...`.

`tools/prefetch-deps.sh` fills cvc5's dependency download directory before the
build.  It is a no-op on an unrestricted network; where github.com's tarball
endpoints are blocked but git is not, it rebuilds each tarball from a git
mirror (GitHub's `/archive/` tarballs are exactly
`git archive --format=tar --prefix=<name>/ <ref> | gzip -n`) and checks it
against the SHA256 cvc5 pins, so a wrong guess fails the build instead of
quietly compiling different sources.  `.build/dlcache` keeps the tarballs
across rebuilds.

Releases come from CI, not a laptop: pushing a tag `v*` runs
[`.github/workflows/release.yml`](.github/workflows/release.yml), which builds
on `ubuntu-latest`, runs the node and browser tests, and attaches
`cvc5-wasm-<tag>.tar.gz` and `cvc5-wasm-<tag>.zip` (the `dist/` files at top
level) to the release.  Tags are `v<cvc5 version>-<build number>`:
`v1.5.0-1`, `v1.5.0-2`, ...

### Bumping the cvc5 version

1. Edit the pinned versions at the top of `build.sh`: `CVC5_TAG`,
   `CVC5_COMMIT` (`git ls-remote --tags https://github.com/cvc5/cvc5`) and, if
   the new cvc5's `INSTALL.rst` asks for a newer emscripten, `EMSDK_VERSION`.
2. Update the hard-coded `"cvc5"` version string in `write_metadata` in
   `build.sh`, the version in `package.json`, and the `version() is <version>`
   check in `test/run.cjs`.
3. Re-check `patches/`: if cvc5 has fixed the GMP seeding or the dependency
   exception flags upstream, drop that patch (`git -C .build/cvc5 log --oneline
   src/util/random.cpp cmake/FindPoly.cmake cmake/FindCaDiCaL.cmake` and the
   measurements above will tell you).  If a patch no longer applies, rebase it
   by hand and record why it is still needed.
4. `rm -rf .build/cvc5 dist && ./build.sh && npm test && npm run test:browser`.
   The wrapper only uses cvc5's public C++ API (`<cvc5/cvc5.h>`,
   `<cvc5/cvc5_parser.h>`), so it usually needs no changes.
5. Regenerate `bench/swap/expected.tsv` with the new native cvc5 if its
   verdicts move, and say so in the release notes.
6. Tag `v<new version>-1`.

What the 1.3.4 to 1.4.2 bump actually needed, as a sample of the kind of thing
to expect: the emsdk floor moved from 3.1.70 to 6.0.8; `production` became
`unrestricted`; LibPoly and CaDiCaL had to be taught the build's exception
model (patch 0002); MPFR appeared as a new auto-downloaded dependency.  What
it did not need: any change to the wrapper, to the link flags, or to
`expected.tsv` -- native 1.4.2 gives the same verdict as 1.3.4 on all 87
queries.

The 1.4.2 to 1.5.0 bump needed only the new tag and commit in `build.sh`: the
emsdk floor is still 6.0.8, both patches apply unchanged, the wrapper and the
link flags are untouched, and native 1.5.0 gives the same verdicts on all 87
queries.
