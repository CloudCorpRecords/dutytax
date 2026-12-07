# Changelog

## 0.1.0 (2026-12-06)

- First release: a forwarding client for the hosted com.jocktaxes/claude MCP server (v1.0.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `calculate_nhl_tax`, `equivalent_nhl_salary`, `player_movement_nhl`, `calculate_nfl_tax`, `equivalent_nfl_salary`, `player_movement_nfl`, `calculate_mlb_tax`, `equivalent_mlb_salary`, `player_movement_mlb`, `calculate_nba_tax`, `equivalent_nba_salary`, `player_movement_nba`, `list_team_players`, `list_tax_calculator_inputs` — the full captured surface, 14 of 14 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `dutytax error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
