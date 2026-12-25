# stdio refuses a request over 128 KiB, and a consumer cannot raise the limit

> ## 📦 CLOSED — archived 2026-12-24 at bote 3.9.0
>
> Fixed at 3.9.0 (the Resolution at the end). Re-run on the 3.9.0 tree with the limit set to 4 MiB: a line of
> 4,194,304 bytes is answered, one of 4,194,305 is refused with `-32700`, and the 131,073-byte line that 3.8.15
> refused is answered. What is below is the report as filed.

**Status:** ✅ **CLOSED at 3.9.0**, archived. Filed against bote 3.8.15 (`dist/bote.cyr`, `src/transport_stdio.cyr`),
measured 2026-11-14 on x86_64.
**Filed:** 2026-11-14, by **selah** (Rust → Cyrius port, M6: its MCP server, `selah/src/mcp.cyr`; selah's ledger row
L23, ADR 0002 #25).
**Affects:** `transport_stdio_run` and `_stdio_serve`; `transport_unix_*` has the same fixed limit (`UNIX_BUF_SIZE`).
**Severity:** Medium for selah. Its `selah_annotate` tool takes up to 10,000 annotations, the limit Rust selah 0.30
enforced. Over stdio, a request carrying more than about 1,950 bare rectangles, or about 980 annotations with a
colour and text, is refused with a parse error before selah sees it. The same request was accepted by the Rust
server on bote 0.92, whose stdio reader (`BufRead::lines`, `rust-old`'s `transport/stdio.rs`) had no line limit.

## Measurement

A server with one tool, `echo`, which ignores its arguments. Two `tools/call` requests are sent on one stdin, each a
single line, padded inside `arguments` (reproduction below):

| Request | Bytes, newline included | Answer |
|---|---|---|
| 1 | 131,072 | `{"jsonrpc":"2.0","id":1,"result":{"content":[{"type":"text","text":"ran"}]}}` |
| 2 | 131,073 | `{"jsonrpc":"2.0","id":null,"error":{"code":-32700,"message":"parse error: line too long"}}` |

In selah's own end-to-end test (`selah/tests/mcp/mcp.tcyr`), a `selah_annotate` call with 1,300 bare rectangles
(87,261 bytes) is answered, and the same call with 2,000 (134,161 bytes) is refused. A bare rectangle is 67 bytes
in the array, so 10,000 come to about 670 KB; an annotation with a colour and text is about 133, and 10,000 come to
1.33 MB.

## Why a consumer cannot raise it

The limit is the global `STDIO_BUF_SIZE` (`src/transport_stdio.cyr:6`), and there is no function that sets it.
Assigning the global directly does not work from a library bundle. selah ships its server as
`dist/selah-mcp.cyr`, and its consumer includes bote. A bundle may call a bote function it has not yet seen, since
functions resolve late. A variable it has not yet seen is undefined, and `cyrius distlib` refuses the bundle. selah
tried `STDIO_BUF_SIZE = …` in `selah_run_server`, and distlib failed with `STDIO_BUF_SIZE` undefined.

## Proposed fix

- A setter in the style of `transport_stdio_with_listen`: `transport_stdio_with_max_line(n)`, called before
  `transport_stdio_run`, with 131,072 as the default. Add the same for unix, `transport_unix_with_max_line(n)`.
- Grow the buffer rather than allocating the maximum up front. Start at 128 KiB and double it, up to the configured
  maximum, when a line has not ended and the buffer is full. A server whose requests stay small then keeps today's
  footprint, and one that sets 4 MiB pays for it only when a large request arrives.
- The refusal itself stays as it is (`-32700`, then skip to the next newline). Only the limit becomes configurable.

selah would set 4 MiB: room for 10,000 annotations with colours and text, at a limit a client cannot use to make
the server allocate without bound.

## Reproduction

Built from selah's checkout, whose `lib/` vendors bote 3.8.15 (`cyrius build line.cyr line && ./line`):

```cyrius
include "lib/patra.cyr"
include "lib/libro.cyr"
include "lib/majra.cyr"
include "lib/bote.cyr"

fn echo_h(args, claims) { return "{\"content\":[{\"type\":\"text\",\"text\":\"ran\"}]}"; }

# One tools/call line of exactly 95 + pad bytes, newline included.
fn line(id, pad): i64 {
    var sb = str_builder_new();
    str_builder_add_cstr(sb, "{\"jsonrpc\":\"2.0\",\"id\":");
    str_builder_add_int(sb, id);
    str_builder_add_cstr(sb, ",\"method\":\"tools/call\",\"params\":{\"name\":\"echo\",\"arguments\":{\"pad\":\"");
    var i = 0;
    while (i < pad) { str_builder_putc(sb, 120); i = i + 1; }
    str_builder_add_cstr(sb, "\"}}}\n");
    return str_builder_build(sb);
}

fn main(): i64 {
    alloc_init();
    var reg = tool_registry_new();
    registry_register(reg, tool_def_new("echo", "echo", tool_schema_from_json("{\"type\":\"object\"}")));
    var d = dispatcher_new(reg);
    dispatcher_handle(d, "echo", &echo_h);
    var ip: u8[16];
    var op: u8[16];
    sys_pipe(&ip);
    sys_pipe(&op);
    var pid = sys_fork();
    if (pid == 0) {
        sys_close(load32(&ip + 4));
        sys_close(load32(&op));
        _stdio_serve(d, load32(&ip), load32(&op + 4));
        sys_exit(0);
    }
    sys_close(load32(&ip));
    sys_close(load32(&op + 4));
    var a = line(1, 130977);   # 131,072 bytes
    var b = line(2, 130978);   # 131,073 bytes
    var w = sys_write(load32(&ip + 4), str_data(a), str_len(a));
    var w2 = sys_write(load32(&ip + 4), str_data(b), str_len(b));
    sys_close(load32(&ip + 4));
    var buf = alloc(65536);
    var got = 0;
    while (got < 65535) {
        var r = sys_read(load32(&op), buf + got, 65535 - got);
        if (r <= 0) { break; }
        got = got + r;
    }
    store8(buf + got, 0);
    str_println(str_from(buf));
    return 0;
}
var r = main();
sys_exit(r);
```

## Resolution (3.9.0)

As proposed, on both transports that read lines.

- `transport_stdio_with_max_line(n)` and `transport_unix_with_max_line(n)`, called before the transport's run, set the
  longest line it takes, its newline included, and return the limit in force. An `n` below 1 changes nothing, so
  `transport_stdio_with_max_line(0)` reads the limit. The default is still 131,072 bytes. Both are functions, so a
  library bundle can call them.
- The buffer starts at 131,072 bytes, or at the limit when that is lower, and doubles up to the limit when a line has
  filled it without ending. A server whose lines stay short keeps the first buffer whatever its limit; one that was
  sent a long line keeps the buffer that held it, for the next. The buffer outgrown is given back.
- The refusal is unchanged: `-32700`, then nothing more until the next newline. When there is no memory for a larger
  buffer the line is refused the same way.
- An HTTP request's body has a limit of its own, sandhi's, which this does not change.

`tests/bote_line_limit.tcyr` holds the limits, the growth, lines sent in pieces, and a buffer that could not grow.
