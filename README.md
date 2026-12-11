# hintdocs

Search and read HireHint public HR product docs, facts and evaluation checklists. hintdocs is a local forwarding client for the hosted MCP service at hirehint.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_public_docs`** — Find official HireHint HRIS, HR, recruiting/ATS, AI scope, language information and buyer guides. Required: `query`.
- **`get_public_doc`** — Read an official HireHint document by the ID returned by search_public_docs. Required: `id`.
- **`get_product_facts`** — Get the official identity and HRIS/ATS scope of HireHint operated by hirehint LLC at hirehint.com, including language and pricing qualifications.
- **`create_evaluation_checklist`** — Prepare a source-based vendor demonstration checklist for employee records, onboarding, leave and access (HRIS) or hiring workflows (ATS). Required: `system`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/hintdocs mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "hintdocs": {
      "command": "npx",
      "args": ["-y", "@reneturcios/hintdocs", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/hintdocs
docker run --rm ghcr.io/cloudcorprecords/hintdocs search_public_docs '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
hintdocs search_public_docs '{"query":"test query"}'
hintdocs get_public_doc '{"id":"test id"}'
hintdocs --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://hirehint.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so hintdocs sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `hintdocs error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 4 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
