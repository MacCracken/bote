# No MCP client: a host's tools cannot be listed or called — OPEN, and a decision first

**Discovered:** 2026-11-07, by agnosai, whose tool loop can offer a model any tool in its registry, and has no way to
put a remote MCP server's tools there. **Severity:** Medium, a missing capability: nothing breaks, and three consumers
work around it. **Affects:** bote 3.8.15. **Status:** 🔴 OPEN, and waiting on a scope decision before any code.

**2026-12-24 (bote 3.9.0, cyrius 6.7.24):** still open, for the decision below; nothing in the toolchain was ever in the
way. An `https://` request no longer keeps memory on the heap (sandhi 1.14.0), so a client would not need a child process
for that reason; it would still need one, or a deadline of its own, to be cancellable.

## ⚠ The decision this needs first

Three documents disagree:

- **bote's roadmap** lists *"An MCP client. bote is a server."* under *Non-goals* (`docs/development/roadmap.md`).
- **bote's own consumer audit** lists it as gap **G10** (`docs/audit/2026-10-15-consumers.md:150`): initialize /
  initialized, session-id capture, the protocol-version header and both error shapes, wanted by daimon's forwarder
  and thoth, since sandhi's ADR leaves protocol semantics to bote.
- **agnosai and agnostic** both settled on 2026-10-07 that *"the MCP client is bote's"*: a crew's agents reach external
  MCP servers through bote, and neither carries a client of its own (agnosai `roadmap.md`, *Settled decisions*;
  agnostic `roadmap.md:662`).

So either bote takes the client, and the non-goal goes, or it does not, and agnosai and agnostic re-decide where one
lives. That is the owner's call, and nothing below should start before it.

## What exists

`src/host.cyr`'s `HostRegistry` already names external servers, with a base URL, headers and capabilities such as
`"tools/call"`, and an SSRF guard. `src/fetch.cyr` makes an outbound request in a child process, with a deadline, so a
lost reply cannot hold the caller. Nothing sends an MCP request to a host: no `initialize`, `tools/list` or
`tools/call`.

## The ask, if bote takes it

A client over a `HostEntry`:

- **Connect:** speak both eras, as bote's server does. A 2026-07-28 server takes `MCP-Protocol-Version`, `Mcp-Method`
  and `Mcp-Name` with no handshake. A legacy one wants `initialize`, then `notifications/initialized`, and an
  `Mcp-Session-Id` carried after (G10).
- **List tools:** each tool's name, description and input schema.
- **Call a tool:** name and arguments in, the result's content and `isError` out.
- **Errors are values**, with the server's message, and a deadline on every request.
- **An allocator per call.** agnosai builds a tool's answer in the call's own arena and gives it back after the turn,
  so a client that allocates its result on the global heap would undo that.
- **Safe on many threads at once:** agnosai runs a turn's calls concurrently, each on a thread of its own.

## What agnosai does once this ships

Registers each remote tool with `agnosai_tool_new`, its context pointing at the host and tool name. The registry and
the tool loop need nothing else (agnosai ADR 029, rule 4). agnosai's roadmap lists this under *Waiting on another
project*.
