# @pipeworx/release-monitoring

The latest upstream version of a software project, with its version history and the date each version was observed, across language registries, distributions and upstream-hosted projects. Data from the Fedora Project's Anitya release-monitoring service.

Part of [Pipeworx](https://pipeworx.io) — an MCP gateway connecting AI agents to 2075+ live data sources. This is an independent, unofficial integration — not affiliated with, endorsed by, or published by the upstream provider.

## Tools

- `release_monitoring_project(name, ecosystem?, limit?)` — find a project by exact name (optionally narrowed to an ecosystem such as pypi, npm, rubygems, crates.io) and return its latest version, recent versions with observation dates, homepage, ecosystem and the backend it is tracked on. When several projects share a name the upstream-hosted one is `project` and the rest are in `other_matches`. Unknown name returns `found: false`.
- `release_monitoring_package(name, distribution?, limit?)` — map a distribution package name (Fedora by default; also Debian, Arch Linux, Alpine, Gentoo, Homebrew and others) to its upstream project, with the distribution's packaged version beside the upstream latest. Unmapped name returns `found: false`.

For GitHub release notes use the `github` pack's `get_releases`; this pack covers version tracking across ecosystems.

## Auth

Keyless.

## Data sources

- Fedora Project, Anitya release-monitoring service (project, version and distribution-package-mapping records).

Reuse terms: the service publishes no separate data licence or API terms page that we could find (checked 2026-12-01). Its site describes itself as monitoring upstream releases and broadcasting them on the Fedora messaging bus, and the Anitya software is open source (GPL-2.0-or-later). Calls here are live, one lookup per request, with an identifying User-Agent; nothing is copied or stored.

## Notes

- `created_on` on each version is when the service observed that release, not the upstream's own release date.
- Name search is exact. The same name often exists in several ecosystems; pass `ecosystem` to choose one, or read `other_matches`.
- Version counts of old, long-lived projects run to hundreds; `limit` (max 100) bounds the history returned.

## Quick Start

Add to your MCP client (Claude Desktop, Cursor, Windsurf, etc.):

```json
{
  "mcpServers": {
    "release-monitoring": {
      "url": "https://gateway.pipeworx.io/release-monitoring/mcp"
    }
  }
}
```

### What this endpoint actually serves

`tools/list` at `https://gateway.pipeworx.io/release-monitoring/mcp` returns the tools in the table
above **plus five Pipeworx tools**: `ask_pipeworx`, `discover_tools`, `ask_pipeworx_grounded`, `company_register_search` and `company_facts`.
`ask_pipeworx` answers a question this pack does not cover by routing across the
whole catalog, without adding a second MCP server.

Add an option to the same URL:

- `https://gateway.pipeworx.io/release-monitoring/mcp?meta=1` lists this pack's tools plus **up to 48 shared Pipeworx tools** (48 when this README was
generated; a connection without an account lists fewer, and its own `tools/list` is the
exact answer on any given day).
- `https://gateway.pipeworx.io/release-monitoring/mcp?meta=0` lists this pack's tools alone.

Or connect to the full Pipeworx gateway to get every pack's tools listed
directly, instead of just this one's:

```json
{
  "mcpServers": {
    "pipeworx": {
      "url": "https://gateway.pipeworx.io/mcp"
    }
  }
}
```

Both URLs reach the same gateway and the same 2075+ data sources. The
only difference is which pack's tools are listed **directly**; `ask_pipeworx`
reaches all of them from either one (it is not listed on a `?meta=0` connection).

## No MCP client? Call it over HTTP

```bash
curl -X POST https://gateway.pipeworx.io/v1/tools/release_monitoring_project \
  -H 'Content-Type: application/json' \
  -d '{"name":"curl","limit":10}'
```

No account needed for the first calls. Inspect any tool: `GET https://gateway.pipeworx.io/v1/tools/release_monitoring_project`. Find one: `POST https://gateway.pipeworx.io/v1/tools/search_packs` with `{"query":"..."}`.

## Run it from npm

`@pipeworx/mcp-release-monitoring` is a local stdio bridge to the Pipeworx gateway: your MCP client
starts it with `npx`, and it forwards every call to the same
`https://gateway.pipeworx.io/release-monitoring/mcp` endpoint shown above. It needs network access;
there is no offline mode.

```json
{
  "mcpServers": {
    "release-monitoring": {
      "command": "npx",
      "args": ["-y", "@pipeworx/mcp-release-monitoring"]
    }
  }
}
```

Without a key it calls anonymously, capped at 50 calls a day. A free account
raises that to 200 a day: get a key at https://pipeworx.io/signup and add
`"env": { "PIPEWORX_API_KEY": "<your key>" }` to the server entry.
The key is sent as a Bearer token, the same way a hosted connection sends it,
so calls are metered and billed exactly as they are there.

It lists **only** this pack's tools by default. Set `PIPEWORX_META_TOOLS=1` to
also list `ask_pipeworx` and the other gateway-wide tools.

Behind an HTTPS proxy: Node's built-in `fetch` does not read `HTTPS_PROXY` by
default. Newer Node releases honour it when `NODE_USE_ENV_PROXY=1` is set; check
your Node version's documentation.

## Using with ask_pipeworx

Instead of calling tools directly, you can ask questions in plain English —
this works on the pack endpoint above as well as on the full gateway:

```
ask_pipeworx({ question: "your question about Release Monitoring data" })
```

The gateway picks the right tool and fills the arguments automatically.

## More

- [Docs and guides](https://pipeworx.io/docs)
- [pipeworx.io](https://pipeworx.io)

## License

MIT
