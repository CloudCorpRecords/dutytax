# dutytax

Professional athlete tax calculators for NHL, NFL, MLB and NBA salaries, with published pay tables. dutytax is a local forwarding client for the hosted MCP service at jocktaxes.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`calculate_nhl_tax`** — Calculate professional-athlete tax for one NHL season with the Jock Taxes engine. Required: `team`.
- **`equivalent_nhl_salary`** — Find the gross salary on a comparison NHL team that matches the after-tax income of a known salary on a baseline team. Required: `baseline_team`, `comparison_team`.
- **`player_movement_nhl`** — Compare after-tax income when a NHL player moves from one team to another at the same gross pay. Required: `from_team`, `to_team`.
- **`calculate_nfl_tax`** — Calculate professional-athlete tax for one NFL season with the Jock Taxes engine. Required: `team`.
- **`equivalent_nfl_salary`** — Find the gross salary on a comparison NFL team that matches the after-tax income of a known salary on a baseline team. Required: `baseline_team`, `comparison_team`.
- **`player_movement_nfl`** — Compare after-tax income when a NFL player moves from one team to another at the same gross pay. Required: `from_team`, `to_team`.
- **`calculate_mlb_tax`** — Calculate professional-athlete tax for one MLB season with the Jock Taxes engine. Required: `team`.
- **`equivalent_mlb_salary`** — Find the gross salary on a comparison MLB team that matches the after-tax income of a known salary on a baseline team. Required: `baseline_team`, `comparison_team`.
- **`player_movement_mlb`** — Compare after-tax income when a MLB player moves from one team to another at the same gross pay. Required: `from_team`, `to_team`.
- **`calculate_nba_tax`** — Calculate professional-athlete tax for one NBA season with the Jock Taxes engine. Required: `team`.
- **`equivalent_nba_salary`** — Find the gross salary on a comparison NBA team that matches the after-tax income of a known salary on a baseline team. Required: `baseline_team`, `comparison_team`.
- **`player_movement_nba`** — Compare after-tax income when a NBA player moves from one team to another at the same gross pay. Required: `from_team`, `to_team`.
- **`list_team_players`** — List player ids and pay for one team and season from the salary tables. Required: `league`, `team`, `season_id`.
- **`list_tax_calculator_inputs`** — List leagues, seasons, filing statuses, and team codes accepted by the NHL, NFL, MLB, and NBA tax calculators.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/dutytax mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "dutytax": {
      "command": "npx",
      "args": ["-y", "@reneturcios/dutytax", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/dutytax
docker run --rm ghcr.io/cloudcorprecords/dutytax calculate_nhl_tax '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
dutytax calculate_nhl_tax '{"team":"test team"}'
dutytax equivalent_nhl_salary '{"baseline_team":"test baseline team","comparison_team":"test comparison team"}'
dutytax --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://jocktaxes.com/mcp/claude`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so dutytax sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `dutytax error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 14 tools.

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
