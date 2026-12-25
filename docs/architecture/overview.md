# Bote Architecture (Cyrius)

> MCP core service — JSON-RPC 2.0 protocol, tool registry, prompts +
> resources registries, dispatch, six transports, bearer auth + JWT
> HS256 + RFC 7636 PKCE, libro audit tools, fs + web tools, typed
> content blocks (with annotations), host registry with SSRF guard,
> pluggable sandbox runner (kavach-shaped adapter — in `src/`, not yet in a
> bundle).
>
> **Name**: Bote (German) — messenger.
>
> **Lineage**: Originally a Rust crate. Ported to Cyrius via `cyrius port`
> on 2026-04-13 (v1.0.0). The Rust archive was retired in v1.0.1; the last
> Rust snapshot is at git tag `0.92.0`. This doc describes the live Cyrius
> implementation; the current version is in [`VERSION`](../../VERSION) and
> the toolchain pin in [`cyrius.cyml`](../../cyrius.cyml).

---

## Design Principles

1. **One protocol implementation** — every consumer dispatches through bote instead of reimplementing JSON-RPC 2.0.
2. **Registry-driven** — tools registered with schemas, dispatch validates automatically.
3. **Transport-agnostic** — same `Dispatcher` powers six transports.
4. **Streaming-ready data layer** — progress + cancellation primitives and a polled per-session push are in place. Since 3.7.2 a `subscriptions/listen` stream carries list changes live on `http`, `bridge` and `streamable`: the thread that answers it writes the acknowledgement and parks a duplicate of the socket in a ListenHub (`src/listen.cyr`), whose one thread waits on every parked socket and on a wake pipe, and writes each stream the changes it asked for, without ever waiting on a client. Since 3.7.3 stdio, unix and WebSocket carry listens too: there the connection is the stream, and a ListenLine holds its subscriptions; the transport hands the codec the line's BoteStream with each message, the codec gives it the listen the dispatcher accepted and any `notifications/cancelled`, and the connection's loop waits on its socket and the line's wake pipe at once, writing a change between its replies. Since 3.7.4 a listen's `resourceSubscriptions` are kept per stream slot, and `dispatcher_resource_updated(d, uri)` reaches them through the event sink chain (`event_sink_with_updated`, a hook with a URI and no payload): each hub and line queues the URI under a lock, and the thread that writes its streams tells each subscription covering it, a URI that requires a scope only to a stream that holds it exactly (3.7.5). Since 3.7.5 a request in flight can be cancelled, cooperatively: the transport sets a check in the request state (`bote_req_set_cancel`), the codec names the request, and a handler asks `bote_cancelled()` as it works. On the modern HTTP path the check is a poll for a client gone (`bote_conn_gone`); on stdio and a Unix socket it reads what has arrived and looks through the lines past the message for a `notifications/cancelled` naming it (`codec_lines_cancel_a`). Once a handler has found its request cancelled the codec answers it with nothing. Since 3.7.6 progress is the same the other way: a handler reports with `bote_progress()`, and the transport's writer (`bote_req_set_progress`) sends it on the request's own stream, the POST's response turned into an SSE stream at the first report on HTTP (`bote_http_progress_begin` / `_end`), a line or a frame on stdio, unix and WebSocket. Each transport's check and writer answer nothing to a thread other than the one serving the request: the request state records its owner (`sys_gettid`) once a message, and `bote_cancelled` and `bote_progress` compare it before they touch the arena (3.7.7). Since 3.7.7 a WebSocket's check peeks at the socket, reads only whole frames and keeps them for the loop (`_ws_cancelled`, `_ws_next_frame`), and on the legacy streamable path a session's requests are entered while they run (`session_inflight_*`, src/session.cyr), so a `notifications/cancelled` POST on another worker reaches the request it names. Since 3.7.0 the streamable transport serves on sandhi's worker pool (`bote_conn_serve_pooled`, `BOTE_WORKERS`): each thread has its own request state (`bote_req_state`, through a thread-local slot `bote_conn_arm` claims), and what workers share is guarded — the session store and its buffers by a mutex, a session's outbound bundle and a JwtSecret's refresh by compare-and-swap, its cache by a mutex once threads run, the dispatcher's sinks by `bote_conn_serial_sinks`, a forked fetch by holding the allocators' locks across the fork.
5. **Audit + events as fn-pointer + ctx adapters** — libro and majra wired today; any other backend drops in via the same shape.
6. **Auth as opt-in middleware** — bearer-token validator is a fn-pointer slot on each HTTP-family transport config; unset = no overhead, no behavior change.
7. **No global state in the dispatcher** — caller owns the registry and dispatcher heap pointers; transports are per-instance.
8. **Defense in depth at every input boundary** — Content-Length clamping, SSRF guard, Origin allowlist, MCP-Protocol-Version validation, session ID validation, malformed-input fuzz coverage.

---

## System

```
┌────────────────────────────────────────────────────────────────────┐
│ Consumers (phylax, t-ron, sutra, jalwa, rasa, mneme, …) +          │
│ TS clients (via bridge) + browser clients (via streamable / WS)    │
│                                                                    │
│ Client: JSON-RPC 2.0 over stdio / HTTP / Unix / streamable / WS    │
└──────────────────────────────┬─────────────────────────────────────┘
                               │
┌──────────────────────────────▼─────────────────────────────────────┐
│ Bote (Cyrius)                                                      │
│                                                                    │
│ ┌────────────────────────────────────────────────────────────────┐ │
│ │ Transport Layer (six transports — same Dispatcher backs all)   │ │
│ │                                                                │ │
│ │   stdio    HTTP/1.1     unix       bridge    streamable    ws  │ │
│ │                                                                │ │
│ │ HTTP-family middleware (per-request, in order):                │ │
│ │   1. Origin allowlist                                          │ │
│ │   2. Bearer-token validator (auth.cyr) — opt-in                │ │
│ │   3. MCP-Protocol-Version                                      │ │
│ │   4. MCP-Session-Id (auto-bypass for initialize)               │ │
│ │   5. Content-Length clamp (cap to bytes received)              │ │
│ └────────────────────────┬───────────────────────────────────────┘ │
│                          │                                         │
│ ┌────────────────────────▼───────────────────────────────────────┐ │
│ │ codec — parse_request / serialize_response /                   │ │
│ │         process_message (single + batch + notification)        │ │
│ └────────────────────────┬───────────────────────────────────────┘ │
│                          │                                         │
│ ┌──────────────┐ ┌───────▼────────┐ ┌────────────────────────────┐ │
│ │ registry     │ │ dispatch       │ │ stream                     │ │
│ │ (ToolDef +   │─│ (initialize,   │─│ (ProgressUpdate,           │ │
│ │  schemas +   │ │ tools, prompts,│ │  CancellationToken,        │ │
│ │  versions)   │ │ resources, …)  │ │  progress notifications)   │ │
│ └──────┬───────┘ └───────┬────────┘ └────────────────────────────┘ │
│        │                 │                                         │
│ ┌──────▼─────────────────▼────────────────────────────────────────┐│
│ │ schema (CompiledSchema: type / enum / bounds / nested)          ││
│ └─────────────────────────────────────────────────────────────────┘│
│                                                                    │
│ ┌────────────────────────────────────────────────────────────────┐ │
│ │ Sinks (fn-pointer + ctx — adapters drop into the same shape)   │ │
│ │   audit  ──> audit_libro  ──> libro chain                      │ │
│ │   events ──> events_majra ──> majra pubsub                     │ │
│ └────────────────────────────────────────────────────────────────┘ │
│                                                                    │
│ ┌────────────────────────────────────────────────────────────────┐ │
│ │ Built-in tool surface (registered by main.cyr at startup)      │ │
│ │   bote_echo                                                    │ │
│ │   libro_query  libro_verify  libro_export                      │ │
│ │   libro_proof  libro_retention                                 │ │
│ │   fs_write  fs_read  fs_mkdir                                  │ │
│ │   web_fetch  web_search                                        │ │
│ └────────────────────────────────────────────────────────────────┘ │
│                                                                    │
│ ┌────────────────────────────────────────────────────────────────┐ │
│ │ Outbound-call utilities                                        │ │
│ │   content (typed MCP blocks: text/image/audio/resource/blob)   │ │
│ │   host    (HostRegistry + ssrf_check before any URL fetch)     │ │
│ └────────────────────────────────────────────────────────────────┘ │
│                                                                    │
│ ┌────────────────────────────────────────────────────────────────┐ │
│ │ jsonx  — nested-aware JSON value extractor                     │ │
│ │ session — SessionStore, validate_origin, validate_protocol     │ │
│ │ error  — BoteErrTag, rpc_code mapping, format                  │ │
│ │ auth   — bearer-token middleware (RFC 6750)                    │ │
│ └────────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────┘
```

---

## Module Layout

```
src/
├── main.cyr                — the one CLI entry (3.4.2): argv selects
│                             stdio / http / unix / bridge (echo + libro
│                             + fs + web tools) or streamable / ws (echo
│                             references only, as their pre-3.4.2 binaries)
├── main_common.cyr         — entry helpers (dispatcher setup, mode
│                             selection + bote-streamable / bote-ws argv[0]
│                             aliases,
│                             BOTE_BEARER_TOKENS env-wires auth allowlist,
│                             BOTE_LOG init + starting / stopped / failed lines)
├── log.cyr                 — operational logging through sakshi (3.4.0):
│                             stack-buffer lines, logfmt-escaped values;
│                             first in both profiles
├── error.cyr               — BoteErrTag (12 variants), rpc_code, format
├── protocol.cyr            — JsonRpcRequest / Response / Error data types
├── jsonx.cyr               — nested-aware JSON extractor + jsonx_valid (RFC 8259 syntax check) + bote_json_escape
├── regex.cyr               — (3.8.11) ECMA-262 patterns under the u flag, a Thompson machine linear in the string
├── format.cyr              — (3.8.13) `format`, as the official client's ajv-formats defines each
├── registry.cyr            — ToolDef (+profile tags), ToolSchema (or its own JSON, 3.8.3), ToolAnnotations, ToolRegistry
├── prompts.cyr             — PromptDef / PromptArgument / PromptRegistry (prompts/list + get)
├── resources.cyr           — ResourceDef / ResourceRegistry (resources/list + read;
│                             templates/list answers an empty list in dispatch)
├── dispatch.cyr            — Dispatcher + dispatcher_dispatch
├── codec.cyr               — parse_request / serialize_response / process_message
├── schema.cyr              — CompiledSchema typed validation
├── stream.cyr              — progress + cancellation primitives
├── session.cyr             — SessionStore, protocol/origin validators
├── discovery.cyr           — Cross-node tool discovery
├── audit.cyr               — AuditSink (fn-ptr + ctx)
├── audit_libro.cyr         — LibroAudit adapter
├── events.cyr              — EventSink (fn-ptr + ctx) + topic constants
├── events_majra.cyr        — MajraEvents adapter
├── auth.cyr                — Bearer-token middleware (RFC 6750)
├── jwt.cyr                 — JWT access tokens, HS256, RS256, ES256: signature, exp, nbf, aud, iss; JWK Sets; what a token grants; tokens already verified (RFC 7519 / 7515 / 7518, RFC 8707, RFC 9068)
├── pkce.cyr                — RFC 7636 PKCE helpers (S256)
├── sandbox.cyr             — pluggable sandbox runner adapter (kavach-shaped);
│                             tested, but in NEITHER bundle nor binary — roadmap
├── content.cyr             — Typed MCP content blocks (+ annotations)
├── host.cyr                — HostRegistry + SSRF guard (IPv4 + IPv6)
├── libro_tools.cyr         — Five built-in MCP tools over a libro chain
├── fs_tools.cyr            — fs_write / fs_read / fs_mkdir MCP tools (BOTE_FS_ROOT-confined)
├── web_tools.cyr           — web_fetch / web_search MCP tools (sandhi HTTP client, in a child since 3.6.5)
├── fetch.cyr               — an outbound request made in a child process, with a deadline, its reply read onto the arena (3.6.5)
├── jwks.cyr                — a JWK Set fetched from a jwks_uri, through fetch.cyr, refreshed by jwt.cyr (3.6.6)
├── state_seal.cyr          — the HMAC-SHA256 sealer for a multi round-trip request's requestState (3.8.2)
├── http_era.cyr            — which era a POST is; 2026-07-28's headers, `Mcp-Param` included, and status codes (3.5.1)
├── oauth_metadata.cyr      — RFC 9728 Protected Resource Metadata, the challenge a 401 carries (3.6.0), and the 403 for a missing scope (3.6.3)
├── listen.cyr              — `subscriptions/listen`: streams on the HTTP transports, held by one hub thread off the serving ones (3.7.2), and a ListenLine where the connection is the stream, stdio's, a Unix socket's, a WebSocket's (3.7.3)
├── conn.cyr                — per-connection deadlines (3.4.3): send timeout on
│                             every connection, opt-in Unix idle timeout
├── transport_stdio.cyr     — line-oriented stdin/stdout loop
├── transport_http.cyr      — HTTP/1.1 server + middleware
├── transport_unix.cyr      — AF_UNIX line-oriented loop
├── bridge.cyr              — TS-client bridge with CORS
├── transport_streamable.cyr — Streamable HTTP / SSE (MCP 2025-11-25)
└── transport_ws.cyr        — WebSocket (RFC 6455)

lib/                        — cyrius stdlib + AGNOS dep bundles,
                             rehydrated by `cyrius deps` (gitignored)
                             (stdlib: string, fmt, alloc, vec, str, slice,
                              syscalls, io, args, assert, hashmap, bayan,
                              fnptr, chrono, tagged, net, async, dynlib,
                              fdlopen, freelist, thread, atomic, sync,
                              thread_local, sakshi, ct, keccak, random,
                              sigil, tls, sandhi; ws_server manually
                              included by transport_ws.cyr only)
[deps.libro]   git = "MacCracken/libro"   tag = "2.15.0"  (its deps.patra 1.17.3 and
                                                   deps.sigil 3.14.9 equal the fold's)
[deps.majra]   git = "MacCracken/majra"   tag = "2.13.1"

  Those are the ONLY two [deps.<name>] blocks. sigil 3.14.9, sakshi 2.7.1,
  patra 1.17.3 and bayan 1.11.7 arrive via the cyrius stdlib fold, not a git pin — the
  former [deps.sigil] / [deps.sakshi] registry-lag pins were removed at
  3.3.1 (sigil's had gone stale and was holding bote behind two
  authentication bypasses).

tests/
├── bote.tcyr                  — 991 core assertions
├── conformance.tcyr           — 218 (JSON-RPC 2.0 + MCP 2025-11-25 + 2026-07-28, by spec clause, via codec_process_message)
├── bote_auth.tcyr             — 91 (bearer + allowlist + JWT + PKCE validators; 401 log lines; the 403; the head check)
├── bote_cancel.tcyr           — 141 (cancelling a request in flight: the check, the codec, stdio, unix, a WebSocket, HTTP, a fetch's child)
├── bote_content.tcyr          — 25 (content blocks + annotations)
├── bote_fetch.tcyr            — 62 (a request made in a child: the record, the cap, the deadline, a real GET, no heap)
├── bote_fs_tools.tcyr         — 78 (fs_tools; refused-path log lines; control bytes read back as valid JSON)
├── bote_http_era.tcyr         — 2000 (MCP 2026-07-28 on HTTP, on the real handlers over a socketpair; scopes and the 403)
├── bote_host.tcyr             — 207 (host registry + SSRF + resolved-address classifiers + the IPv6 parser vs cyrius's)
├── bote_jwks.tcyr             — 53 (a jwks_uri: what it may be, real fetches from a child, and in this process as on agnos)
├── bote_jwt.tcyr              — 518 (JWT: HS256, RS256, ES256, JWK Sets, every claim, scopes, the cache, keys from a source, no heap)
├── bote_libro_tools.tcyr      — 103 (libro_tools; incl. the tampered-chain
│                                 error decode + populated-chain proof paths)
├── bote_listen.tcyr           — 225 (subscriptions/listen: the filter, and real streams on the three HTTP handlers)
├── bote_listen_line.tcyr      — 193 (subscriptions/listen where the connection is the stream: stdio, unix, WebSocket)
├── bote_log.tcyr              — 50 (src/log.cyr: levels, line bytes, escaping, truncation)
├── bote_display.tcyr          — 107 (3.8.1: titles, icons, serverInfo's details and instructions)
├── bote_output.tcyr           — 267 (3.8.0: a tool's outputSchema, registration to the heap)
├── bote_input.tcyr            — 148 (3.8.2: multi round-trip requests, -32021, the sealed state and its binding, the heap)
├── bote_tool_schema.tcyr      — 103 (3.8.3: an inputSchema as its own JSON, what registration refuses, the list, the heap)
├── bote_schema_walk.tcyr      — 125 (3.8.5: one walk of a value, the counting keywords, additionalProperties, paths, the heap)
├── bote_request_keys.tcyr     — 94 (3.8.6: a request naming a key twice, or one that is no text, refused on every path)
├── bote_schema_eq.tcyr        — 92 (3.8.7: const, enum of any value, uniqueItems and type arrays, by JSON Schema's equality)
├── bote_schema_parts.tcyr     — 79 (3.8.8: prefixItems, contains, propertyNames, dependentRequired and dependentSchemas)
├── bote_schema_comp.tcyr      — 135 (3.8.9: allOf, anyOf, oneOf, not, if / then / else, the budget, keywords by dialect)
├── bote_schema_ref.tcyr       — 266 (3.8.10: $ref within its document, registration's refusals, the depth; 3.8.12: $id and URIs as the client reads them, not and if typing)
├── bote_regex.tcyr            — 229 (3.8.11: the pattern engine, matching as JavaScript does, linear time; 3.8.12: compile bounded, names, classes by halving; 3.8.14: what JavaScript refuses, read through what bote declines)
├── bote_schema_pattern.tcyr   — 157 (3.8.11: pattern and multipleOf through the schema; 3.8.12: patternProperties, the heap-handed roots)
├── bote_format.tcyr           — 372 (3.8.13: every format, as the client's own validator judges it)
├── bote_schema_dyn.tcyr       — 127 (3.8.14: $dynamicRef and $recursiveRef, the form 2025-11-25 lists)
├── bote_schema_client.tcyr    — 133 (3.8.14: what the client cannot compile; Object.prototype's names and odd counts as it reads them)
├── bote_schema_uneval.tcyr    — 150 (3.8.15: unevaluatedProperties and unevaluatedItems; what the client's Ajv counts otherwise or throws on, refused; the 3.8.14 review)
├── bote_pkce.tcyr             — 17 (RFC 7636 PKCE-S256)
├── bote_progress.tcyr         — 110 (progress on a request's own stream, on every transport)
├── bote_sandbox.tcyr          — 13 (sandbox runner adapter)
├── bote_streamable.tcyr       — 64 (streamable HTTP / SSE)
├── bote_threads.tcyr          — 82 (bote on worker threads: each case from several threads at once)
├── bote_line_limit.tcyr       — 59 (3.9.0: the longest line stdio and unix take, and the buffer that grows to it)
├── bote_alloc_scope.tcyr      — 21 (3.9.0: what one message makes and a later one reads, made inside an embedder's allocation scope)
├── bote_transport_unix.tcyr   — 84 (unix socket transport + accept policy + deadlines + closed-peer write)
├── bote_web_tools.tcyr        — 114 (web_tools; URL + resolved-address SSRF guard; the records their children write, and what a request keeps where there is no child)
├── bote_ws.tcyr               — 114 (WebSocket; send-deadline drop; `-31403` per frame; what an upgrade and a connection keep)
├── bote_core_only_smoke.tcyr  — drift guard (includes only dist/bote-core.cyr)
├── cpu_clock.cyr              — the thread's processor time, for a bound on how long a computation takes
└── bote.bcyr                  — 54 hot-path benchmarks

fuzz/
├── codec_parse.fcyr
├── codec_process.fcyr
├── jsonx_extract.fcyr
├── jwt.fcyr                  — any byte of a good token, changed, is refused; the decoder against a second one; no heap
├── jsonx_valid.fcyr          — RFC 8259 syntax check: corpus, prefixes, byte substitutions
├── http_era.fcyr             — Base64 against a second decoder, every substituted request gets one of three answers, no heap
├── resource_template.fcyr    — what a template matches re-expands to the same URI, byte for byte
├── oauth_metadata.fcyr       — what an operator configures cannot leave its header parameter, the document stays JSON, and no request reaches a scoped tool without its scope
├── ssrf_ipv6.fcyr            — host.cyr's IPv6 parser against cyrius's, plus ssrf_check on mutated URLs
├── schema_validate.fcyr
├── output_shape.fcyr         — (3.8.0) an outputSchema's 2025-11-25 form and a result's shaping are JSON, in each revision's shape, with no heap
├── input_schema.fcyr         — (3.8.3) an inputSchema given as JSON is refused or kept as bayan reads it, and listed as written, with no heap
├── schema_walk.fcyr          — (3.8.5) random schemas over the keywords bote judges and random values, each verdict a reference's on bayan's parse, with no heap
├── http_head.fcyr            — (3.6.5) a NUL in a request's head found where a byte loop finds it, never past its end
├── req_arena.fcyr            — (3.7.0) random cycles of the request arena: no block over another, and bounded memory
├── listen_filter.fcyr        — (3.7.2) a subscriptions/listen filter judged as its parts say, with no heap
├── cancel_lines.fcyr         — (3.7.5) a cancellation found among the lines read past a request, with no heap
├── regex.fcyr                — (3.8.11) the pattern engine against a reference that shares none of it
└── request_keys.fcyr         — (3.8.6) tools/calls whose keys repeat or are no text, by a grammar that knows which, through both checks and the codec

docs/
├── architecture/overview.md   — this file
├── benchmarks-rust-v-cyrius.md
├── cyrius-feedback.md         — port-era language issues (historical; all resolved)
├── resolved-lang-issues.md    — bote's upstream cyrius filings + the fix each landed
├── spec-compliance.md         — MCP conformance matrix, 2025-11-25 and 2026-07-28 (incl. the open gaps)
├── development/roadmap.md     — forward-facing only: the next patch, the tool surface, bote's own rules, open decisions, 4.0 criteria
├── development/issues/        — consumer-filed bote issues; the closed ones, with their resolutions, are under archive/
└── audit/                     — dated audit reports
```

The per-module test-file split (thirty-nine per-module `tests/bote_*.tcyr`
files, the by-spec-clause `tests/conformance.tcyr`, plus the core-only
drift smoke) is a
deliberate organization choice — it mirrors `src/` layout and makes
per-module compile times tight. (It originated as a workaround for the
cyrius 4.5.1 parser identifier-buffer cap; that cap has since been
raised in 4.6.2 and 4.7.x, but the layout reads cleanly enough that we
kept it.)

---

## Data Representation Conventions

Cyrius is i64-only (no floats, no generics, no traits, no closures).
Bote follows these conventions throughout:

| Pattern | Example |
|---|---|
| Structs are heap-alloc'd byte ranges with fixed offsets | `var d = alloc(48); store64(d + 8, name);` |
| Accessors are `module_field(ptr) → load64(ptr + offset)` | `tool_def_name(d) → load64(d)` |
| Optional fields use `0` as the sentinel | `tool_def_version(d) == 0` means no version |
| Tagged enums = i64 tag at offset 0 | `bote_err_tag(e) == BOTE_ERR_INVALID_PARAMS` |
| Lists are `vec_*` from `lib/vec.cyr`; maps are `map_*` from `lib/hashmap.cyr` | |
| Strings are NUL-terminated cstrs unless a libro/majra boundary calls for `Str` (fat string from `lib/str.cyr`) | wrap with `str_from(cstr)` at the boundary |
| Function pointers via `&fn_name`, called with `fncall1(fp, arg)` / `fncall2(fp, a, b)` | adapters: `audit`, `events`, `auth` |

JSON-RPC `id`, `params`, `result`, and error `data` are stored as **raw
JSON-literal cstrs** (e.g. `"1"`, `"\"abc\""`, `"null"`, `"{...}"`)
since cyrius has no nested JSON value type. The `jsonx` module extracts
subtrees by slicing the source bytes (respecting nested braces,
brackets, and quoted strings). The extractors trust their input, so
`codec_process_message` first runs `jsonx_valid` over the whole message
(3.4.5): invalid JSON is `-32700` and never reaches them. Since 3.8.6 the
same walk compares each object's keys (`_jx_valid_keys_a`), and admission
refuses a message that names a key twice, or one that is no text, with
`-32600` before anything reads it: the extractors read the first of a
repeated key, and a handler's parser may read the last.

### Adapter pattern (for sinks + auth)

Cyrius has no traits. Bote uses **fn-pointer + ctx void\*** adapters
everywhere a backend swap is needed:

```cyr
# AuditSink (24 bytes): { fp, ctx, _reserved }
# Caller wires with: audit_sink_new(&libro_audit_log, libro_chain_handle)
# Dispatcher invokes via: fncall2(fp, ctx, event_ptr)

# Bearer validator: fn(token_cstr, ctx) -> claims | 0
# http_config_with_bearer_validator(cfg, &my_validator, &my_token_store)
```

The same shape covers `audit_libro`, `events_majra`, and the
`auth_validator_*` family. New backends drop in without touching
dispatch.

---

## Protocol Eras

One process serves both (a dual-era server, 3.5.0), and nothing carries between requests, so each message
chooses for itself. `dispatcher_dispatch_a` makes one pass over the params and routes on what it finds:

- **No `_meta` naming a version, and every `initialize`:** the legacy path.
- **`_meta` naming a supported older revision:** the legacy path.
- **`_meta` naming `2026-07-28`:** the required fields are checked, `server/discover` and `ping` are answered
  in the router, and everything else goes through the same `_dsp_serve_a`, with its result reshaped by
  `_dsp_modern_response` (`resultType`, cache hints, `serverInfo` in `_meta`).
- **Any other version:** `-32022`.

Handlers, schema validation, audit and events are the same on both paths. That one pass also reads the fields
`tools/call` needs, so choosing the era costs that method no second walk of its params. What differs inside
`_dsp_serve_a` is told by its `modern` argument (3.8.0): the shape of an outputSchema in `tools/list`, and of a
result's `structuredContent`. 2025-11-25 allows an object in both places, so a tool whose schema has another root
is listed there with it as an object's `result` (built at registration, `_reg_output_legacy`), and
`structuredContent` that is no object goes as `{"result": …}` (`_dsp_tool_result_out_a`). Before that, the result
is judged by the tool's outputSchema, and one that fails is a tool error.

An inputSchema is listed as registration kept it (3.8.3): its own JSON as written (`tool_schema_from_json`), or a
ToolSchema's fields written out once, either on one line, so `tools/list` writes each tool's schema whole and builds
none. A ToolSchema's property written on several lines put a raw LF in the list through 3.8.2.

Titles and icons (3.8.1) are checked where a definition is registered, and each keeps the JSON fragment that passed
(`_bote_display_json`), which its list appends after the name. serverInfo is built once, when it is set, in two forms:
every field for `initialize` and `server/discover`, and the name, title and version for the `_meta` of every other
2026-07-28 result, so an icon is not repeated in each reply. `instructions` goes in `initialize`'s result and in
`server/discover`'s, the place each revision gives it.

Multi round-trip requests (3.8.2) run through the modern router only. Before a `tools/call`, `prompts/get` or
`resources/read` is served, `_dsp_input_admit_a` judges what the retry brings: `inputResponses` must be an object of
objects, and a `requestState` must open under the dispatcher's sealer for the method, its target and the token the
request presented, or the request is `-32602` and no handler runs. The request state then holds the client's
capabilities, whether input may be asked, and the opened state, which a handler reads through `bote_client_has`,
`bote_input_response_a` and `bote_request_state`. A handler that returns an InputRequiredResult (`resultType:
"input_required"`, found by the result-shape walk) has it judged by `_dsp_input_out_a`: the methods and modes the spec
allows, each capability the client declared (`-32021` naming what it lacks), at least one request or a state, no key
twice; its state is sealed in place of the handler's words. On the legacy path, and on any other method, there is
no way to ask, and the result is a tool error or `-32603`. The full bundle's sealer is `src/state_seal.cyr`; the core
has the hook and refuses any state without one.

---

## Error Codes

| Code | Meaning |
|---|---|
| -32700 | Parse error (not valid JSON — `jsonx_valid`, run on every message first) |
| -32600 | Invalid request (bad jsonrpc version, id or params type; empty batch; non-object element; valid JSON that is not a request; (3.8.6) a key named twice in any object, or one that is no text) |
| -32601 | Method not found (incl. a method behind an un-advertised capability) |
| -32602 | Invalid params (unknown tool or tool version, missing / empty / non-string tool name, non-object `arguments`, invalid pagination cursor, unknown prompt or missing required prompt argument, missing `uri`) |
| -32002 | Resource not found (`resources/read`, URI in `error.data`), legacy path only: it is `-32602` on the 2026-07-28 path |
| -32022 | Unsupported protocol version, on the 2026-07-28 path (`data.supported`, `data.requested`) |
| -32000 | Tool execution / sandbox error — in `bote_err_rpc_code` for an embedder's own use; bote's dispatcher reports a failed tool as a result with `isError: true` instead |
| -32003 | Transport closed / bind failed |
| -32603 | Internal error, including (3.8.2) an InputRequiredResult bote cannot send |
| -32800 | Request cancelled |
| -32021 | (3.8.2) Missing required client capability, on the 2026-07-28 path: an InputRequiredResult needs input the request's `clientCapabilities` does not declare (`data.requiredCapabilities`) |

A `tools/call` whose arguments fail the tool's `inputSchema` is **not** an error code: it is a
result with `isError: true`, so the model can read what it got wrong (MCP 2025-11-25, SEP-1303).
So is a handler that returns nothing, and (3.8.0) a result its tool's outputSchema refuses.

Maintained in `src/error.cyr::bote_err_rpc_code`; `-32002` and the cursor refusal are set in
`src/dispatch.cyr`.

---

## Transports

### stdio
Line-oriented JSON-RPC over fd 0 / fd 1. Reads chunks from stdin,
splits on `\n`, dispatches each complete line, leaves partial lines in
its buffer. EOF flushes any final non-terminated line. A line may be 131,072
bytes long, its newline included, or what `transport_stdio_with_max_line`
sets (3.9.0); a longer one is answered with `-32700` and skipped. The buffer
starts at 131,072 bytes and grows only for a line that needs more.

### HTTP/1.1
Runs on the stdlib's **sandhi** HTTP server (`sandhi_server_run_opts`, since
2.6.0 — the pre-2.6 hand-rolled server is gone; none of the four HTTP-family
transports issues a socket syscall of its own). Bound to `127.0.0.1:port`;
sandhi owns the accept loop and applies its default per-connection receive
timeout (`SANDHI_SERVER_DEFAULT_IDLE_MS`, 30 s — the WebSocket transport replaces
it after the handshake, 3.3.7); bote's handler is the request callback. Routes:

| Method/Path | Action |
|---|---|
| `POST <endpoint>` (default `/mcp`) | dispatch JSON-RPC |
| Anything else | 404 / 405 |

Middleware (when configured on `HttpConfig`):
- **Origin** allow-list (403 on rejection; wildcard `*` allows all; with an empty list only the server's own loopback address passes, 3.5.2)
- **Bearer-token validator** — `auth_bearer_check_c` runs after Origin, before protocol; opt-in via `http_config_with_bearer_validator(cfg, fp, ctx)`. Missing / wrong token → 401 with `WWW-Authenticate: Bearer realm="mcp"`.
- **Required scopes** (`tool_def_with_required_scopes`, `dispatcher_set_scope_check`): claims are opaque to bote, so what reads a scope out of them is supplied, `jwt_scope_check` for a JWT. The dispatcher enforces them, after the tool's name and ahead of its version and arguments, so a batch element and a WebSocket frame are covered. On `http`, `streamable` and `bridge`, `bote_http_scope_gate` runs after the era check and turns a lone `tools/call` into a `403`; a batch gets `-31403` per element. With no claims, as on stdio, nothing is compared. A token stays on the request arena until a handler is handed it (`bote_req_claims_kept`).
- **Protected Resource Metadata** (`http_config_with_resource_metadata`, also on `streamable` and `bridge`): the document, served after Origin and ahead of the bearer check, because a client reads it before it has a token. A 401 then names it and the scopes in `WWW-Authenticate`
- **MCP-Protocol-Version** (400 and `-32022` if unknown; 400 and `-32020` if absent and `require_protocol == 1`, `initialize` exempt), read by `src/http_era.cyr` once the body is in hand
- **MCP-Session-Id** (404 on unknown SID; auto-bypass for `initialize`)
- **Content-Length clamp** (`clen = min(clen, n - bo)` so a lying header can't make memcpy read past the request buffer; v1.5.1 hardening)

If a `SessionStore` is configured and the request is `initialize`, the
response includes a fresh `MCP-Session-Id` header (32 hex chars from
`random_bytes()`, i.e. 16 bytes of kernel entropy via `SYS_GETRANDOM`).
If the kernel CSPRNG is unavailable bote refuses to mint a session ID
rather than fall back to anything guessable.

### Unix domain socket
Same line-oriented protocol as stdio, but over `AF_UNIX`. Socket file
is unlinked + recreated on bind. The line limit and the buffer are as
stdio's, with `transport_unix_with_max_line` (3.9.0); clients are served one
at a time and share the one buffer.
Local-only — no auth or origin checks.

### Bridge (TS clients)
HTTP transport with CORS preflight (`OPTIONS /`) and `GET /health`. Tool
results auto-wrapped in MCP envelope (`{"content":[{"type":"text",...}]}`)
unless the handler already returns a `content` array. Same middleware
stack as plain HTTP plus CORS headers on every response.

### Streamable HTTP (MCP 2025-11-25 and 2026-07-28)
Single endpoint (`/mcp`) serves both `POST` (JSON-RPC dispatch, identical
shape to plain HTTP) and `GET` (opens an SSE stream). GET stream:
priming event + retry hint; replays events past `Last-Event-ID` if the
client supplies one; bounded `ResumptionBuffer` (default 1000 events).
Same middleware. With no `MCP-Protocol-Version` a request is legacy, as the
spec allows for a client of 2025-03-26, unless `require_protocol` is set.

`bote http` is the same transport without the GET stream, which is also what the
2026-07-28 revision asks for, so both go through `src/http_era.cyr` once the body
is in hand. A POST that names that revision, in the header or in `_meta`, gets its
headers checked against the body, `Mcp-Param-{Name}` included for a tool that declares
`x-mcp-header`, and is answered in `application/json`, with no session, and with the
status the spec sets for each error. An error it gives no status stays in-band on a
`200`. `GET` and `DELETE` naming it are `405`. Everything else takes the legacy path.
`bote bridge` runs the same check, with its CORS headers on every reply, and keeps its
own contract for legacy callers.

### WebSocket (RFC 6455)
Full handshake (`Sec-WebSocket-Accept = base64(sha1(key + magic))`),
masked-client / unmasked-server frame I/O via stdlib `lib/ws_server.cyr`
(landed in cyrius 4.5.1). Each TEXT frame is one JSON-RPC message;
control frames (ping/pong/close) handled transparently. Auth applies
on the upgrade HTTP request only — the connection's identity is fixed
at that point.

---

## Outbound utilities

### content
Typed MCP content blocks for richer-than-text tool results:

| Constructor | Block type |
|---|---|
| `content_text(text)` | `{"type":"text","text":"..."}` |
| `content_image(b64, mime)` / `content_audio(b64, mime)` | binary inline |
| `content_resource(uri, mime, text)` | embedded text resource |
| `content_resource_blob(uri, mime, b64)` | embedded binary resource |
| `content_resource_link(uri, name, mime)` | reference (client fetches by URI) |
| `content_array(blocks)` / `content_array_error(blocks)` | envelope; second sets `isError:true` |
| `content_single(block)` / `content_text_response(text)` | shorthand for single-block case |
| `content_with_annotations(block, audience, priority)` | attach MCP annotations to any block |

`src/bridge.cyr::wrap_tool_result` already passes through a ready-made
content envelope untouched, so handlers opt in without any transport
change.

### host
- `HostRegistry` — name → entry map with `host_entry_with_capabilities` allowlist (fail-open when unset)
- `ssrf_check(url)` — call before any outbound URL fetch. Returns `SSRF_OK` or one of `SSRF_PARSE` / `SSRF_SCHEME` / `SSRF_LOOPBACK` / `SSRF_LINK_LOCAL` / `SSRF_PRIVATE` / `SSRF_METADATA` / `SSRF_UNSPEC` / `SSRF_MULTICAST`. Covers IPv4 + IPv6 literals (bracket form), case-insensitive, strips userinfo, conservative hostname blocklist (`localhost`, `metadata.google.internal`, `metadata`).

---

## Logging

Every operational line goes through `src/log.cyr` to sakshi (3.4.0). A
line is built in a buffer on the caller's stack — `bote_log_line` /
`bote_log_str` / `bote_log_int` / `bote_log_emit` — and a filtered level
marks it dead at the first call, so a suppressed line costs one compare
and allocates nothing. Values are logfmt; anything client-supplied is
escaped, so a method name holding a raw LF cannot forge a second line.

```
binary main ──► bote_main_log_init ──► bote_log_init: BOTE_LOG, BOTE_LOG_FILE ──► sakshi level / output
                                     └─ at trace: sandhi_trace_enable(1)
modules ──► bote_log_* ──► sakshi_<level> ──► stderr (or BOTE_LOG_FILE, or an embedder's sink)
libro ─────────────────────► sakshi_<level> ──┘      (never stdout: the stdio wire)
```

Library code never calls `bote_log_init` or any `sakshi_set_*`: an
embedder that vendors a bundle keeps its own sakshi configuration. What
is logged at which level is tabled in the 3.4.0 CHANGELOG entry; the
standing rules are in CLAUDE.md under Key Principles.

## Verification

| Artifact | Count | Where |
|---|---|---|
| Core unit tests | 991 | `tests/bote.tcyr` |
| Protocol conformance | 218 | `tests/conformance.tcyr` — by spec clause, through `codec_process_message` (3.4.5) |
| Module tests | 7008 | the other thirty-nine `tests/bote_*.tcyr` files; each is listed with its count in CLAUDE.md's testing table |
| **Total assertions** | **8217** | plus the `bote_core_only_smoke.tcyr` drift guard; all of them also pass under `qemu-aarch64` (`cyrius test --aarch64`), as they have since 3.3.11 |
| Benchmarks | 54 | `tests/bote.bcyr` |
| Third-party conformance | 39 of 39, 22 of 30 | `scripts/conformance.sh`: the official suite's required lists for 2026-07-28 and 2025-11-25, and the official client on all four of its transports, its OAuth flow included |
| Fuzz harnesses | 19 | `fuzz/*.fcyr` |

The plain dispatch and codec paths take under 10 µs on x86_64 (`AMD Ryzen 7 5800H`). Side-by-side
with the Rust v0.92.0 baseline in
[docs/benchmarks-rust-v-cyrius.md](../benchmarks-rust-v-cyrius.md).
