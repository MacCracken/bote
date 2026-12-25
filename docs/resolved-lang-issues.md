# Resolved cyrius-language issues

Historical index of upstream cyrius issues bote discovered and reported,
all now resolved. Each entry is a short summary; the full live-
investigation write-ups lived at `docs/bugs/<issue>.md` during active
triage and were cleared once the upstream fix landed + bote adopted
the new pin.

The port-era language-feedback log (all resolved by cyrius 4.4.3) is
[docs/cyrius-feedback.md](cyrius-feedback.md). New toolchain issues are
filed in the cyrius repo; bote's filings are archived there under
`docs/development/issues/archived/` (ten as of 3.9.0), and its sandhi
filings in the sandhi repo's `archive/` (three).

---

## 2026-04 — `cyrius-4.5.1-identifier-buffer-cap.md`

**Symptom:** Real-world projects (bote's 16-stdlib + 9-libro + 6-majra
+ 15-src-module compile unit) hit a hard 64 KB identifier-intern
table cap. When the buffer overflowed mid-parse inside an `include`
directive, the symbol-table for the `include` keyword itself got
corrupted, and the parser emitted a misleading `lib/assert.cyr:3:
expected '=', got string` instead of the real capacity error. 45
minutes of bisecting wasted on the decoy diagnostic before we
pinned the real cause.

**Reported:** bote 1.5.0 era (2026-04-14), with a 2000-fn standalone
reproducer that cleanly triggered the buffer-full diagnostic on the
release binary.

**Resolved:**
- **cyrius 4.6.2** — identifier buffer raised to 131072 bytes (~60 KB
  headroom past the old 64 KB cap); clean diagnostic on overflow.
- **cyrius 4.7.1** — `BUILD_METHOD_NAME` scratch-corruption fix (the
  real root cause of the misleading `assert.cyr:3` error). Scratch
  now starts at `GNPOS(S)` past live identifiers with `NPOS_GUARD(S,
  256)`, lookup-only. Directly addresses the specific overflow path
  bote hit.
- **cyrius 4.7.1** — function-table cap raised 2048 → 4096.

**Bote adoption:** pin bump 4.5.1 → 4.7.1 in bote 1.8.1.

---

## 2026-04 — `cyrius-4.8.3-regressions.md`

**Symptom:** Three simultaneous 4.8.3 regressions blocked bote's
build:
1. **Path-traversal rejection** on `[deps.X] path = "../X"` in
   `cyrius.toml` — broke the standard AGNOS sibling-repo layout
   (bote + libro + majra all as siblings under one parent dir).
2. **Stricter undefined-var detection** — 4.7.1/4.8.1 made undefined
   fns runtime warnings; 4.8.3 hard-errored undefined vars. Caught
   bote's `SEV_INFO` references in `src/audit_libro.cyr` when the
   test compile unit had been trimmed (2.4.0 cap squeeze).
3. **Include-once table capped at 64 files** — bote's main.cyr
   compile unit sits at ~52 top-level + ~8 transitive → right at
   the ceiling. Any consumer adding a dep tripped it.

**Reported:** bote 2.4.0 era (2026-04-14), during the 4.8.3 capacity-
meter adoption attempt. Bote stayed pinned to 4.8.1 with a note.

**Resolved in cyrius 4.8.4:**
- Path traversal allowed by default for config-declared `[deps.X]
  path = ...` entries; `CYRIUS_ALLOW_PARENT_INCLUDES=1` env override
  additionally available.
- Include-once cap raised 64 → 256.
- `PP_IFDEF_PASS` fixpoint loop lets nested includes past the first
  level expand cleanly.
- New `ERR_EXPECT` capacity diagnostic self-reports cap utilization
  at the fail point — future near-cap errors surface the real cause
  instead of the misleading cascade.

**Bote adoption:** pin bump 4.8.1 → 4.8.4 in bote 2.5.0 (landed with
claims propagation through transports).

---

## 2026-04 — `cyrius-4.8.4-ci-binary-skew.md`

**Symptom:** The 4.8.4 release binary installed on CI (from
`github.com/MacCracken/cyrius/releases/download/4.8.4/...`) compiled
bote's full libro + majra + sigil test unit differently than my
local `cc3 4.8.4-alpha2` build. Local passed 394 assertions; CI died
at `fn=908/4096` (well under cap) with the pre-4.7.1-era misleading
`lib/assert.cyr:3: expected '=', got string` error. Suggested an
alpha3+ change (PP_IFDEF_PASS fixpoint, `&local` safety scan, or
width-aware scan) that made it into the release build but regressed
behavior vs the alpha2 that worked.

**Reported:** bote 2.5.0 era (2026-04-14). Bote shipped 2.5.0 with a
lean `tests/bote.tcyr` workaround that dropped 8 shape-only
assertions to dodge the CI failure.

**Resolved:** cyrius lang-agent retagged 4.8.4 with the
alpha2-that-actually-works binary. Clean-install from the retagged
release, and the full libro+majra+sigil compile unit passes as
expected.

**Bote adoption:** bote 2.5.1 restored the 8 dropped assertions
(`bote.tcyr` 386 → 394; total 603 tests across 8 files, matching
pre-trim count).

---

## 2026-10 — `2026-10-15-bote-distlib-kept-fold-over-thin-profile-records-named-deps-need.md`

**Symptom:** `cyrius distlib` wrote `sigil` and `ct` into
`dist/bote-core.deps`, though no core module uses either. `cyrius deps`
kept the sigil fold over libro's thin profile and never credited it to
libro, so distlib's compile-verify recorded libro's needs against the
bundle. A consumer of the core bundle compiled all of sigil for nothing.

**Reported:** filed 2026-10-15, with the measured consumer cost from
bote 3.3.17.

**Fixed:** cyrius 6.7.13.

**Bote adoption:** bote 3.4.11, where the sidecar became `hashmap bayan`
and a one-call consumer that copies the bundle dropped 991,328 B on the
same toolchain.

---

## 2026-11 — `2026-11-02-bote-fork-needs-the-allocator-locks.md`

**Symptom:** a program forked from a threaded process could inherit an
allocator lock that no thread of its own would release, and stop at its
first allocation. bote took both allocators' locks itself, by their
underscore names.

**Fixed:** cyrius 6.7.19, `fork_safe()`.

**Bote adoption:** bote 3.9.0; `src/fetch.cyr`'s own copy is gone.

---

## 2026-11 — `2026-11-02-bote-growable-arena-keeps-a-chunk-per-larger-request.md`

**Symptom:** a growable arena linked a new chunk for each request a
little larger than the last, and kept them all: 105 MB for 300 messages.

**Fixed:** cyrius 6.7.19.

**Bote adoption:** none. bote's request arena is its own since 3.7.0 and
stays so, because it rewinds to a mark and the stdlib's rewinds only to
its start.

---

## 2026-11 — `2026-11-02-bote-ws-server-handshake-keeps-client-headers-on-heap.md`

**Symptom:** `ws_server_handshake` read the client's headers onto the
heap, which never frees: whatever a refused upgrade sent stayed there.
bote checked and bounded the headers before it called the handshake.

**Fixed:** cyrius 6.7.19, `ws_server_handshake_a`.

**Bote adoption:** bote 3.9.0. The checks are gone, and an upgrade keeps
nothing (1,600 B before).

---

## 2026-11 — `2026-11-04-bote-regex-search-quadratic-global-state-heap-per-start.md`

**Symptom:** a search was quadratic in the string, allocated at each
start, kept its state in globals and matched bytes.

**Fixed:** cyrius 6.7.22.

**Bote adoption:** none. bote's `pattern` engine reads JavaScript's
syntax and charges a search to a budget, which the stdlib's does not.

---

## 2026-11 — sandhi's `2026-11-02-bote-tls-connect-keeps-each-connection-on-the-heap.md`

**Symptom:** every `https://` request kept its TLS connection on the
heap, 178,680 B a request.

**Fixed:** sandhi 1.14.0, folded since cyrius 6.7.19.

**Bote adoption:** bote 3.9.0. sandhi keeps 0 B a request. On agnos,
where the server makes a request itself, bote's own functions kept
memory beside it, their headers and a `web_search`'s parsed reply, and
that is on the request arena since 3.9.0 too. A token naming an unknown
key has the set asked for again there, as elsewhere. On the other targets
bote still makes its requests in a child, which its deadline and a
cancellation can end.

---

## Pattern

Every one of these followed the same workflow:

1. bote hits a real-world upstream limitation during a feature ship
2. The symptom + reproducer is written up as an issue — in the cyrius repo for a toolchain defect (where all ten of bote's live today, under `docs/development/issues/archived/`), or under bote's `docs/development/issues/` for a bote-side one
3. The cyrius agent picks it up on their own schedule
4. Upstream fix ships in a cyrius release
5. bote bumps its pin + adopts
6. a bote release closes the loop

From report to resolution to adoption took a day or two through the 4.x
toolchains. The November 2026 ones were fixed within the 6.7.19 to 6.7.24
releases and adopted together at bote 3.9.0.
