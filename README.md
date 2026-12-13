# SportStatsAPI MCP server

Sports data for AI assistants and agents: fixtures, live scores, results, standings, lineups and verified match facts in five languages (English, German, Spanish, Italian, French), from top leagues down to lower leagues such as the German Regionalliga and Oberliga, plus horse racing. The sports change over time, so this page does not list them: `list_sports` returns the current sports and their competitions, and https://sportstatsapi.com/pricing/ says which sports each plan includes.

The server is hosted; there is nothing to install.

- **URL (Streamable HTTP):** `https://mcp.sportstatsapi.com/mcp`
- **Official MCP Registry:** `com.sportstatsapi/sports-data`
- **Website:** https://sportstatsapi.com/ai-agents/
- **Product capabilities (JSON: plans, limits, sports by access method, scheduled changes):** https://sportstatsapi.com/capabilities.json
- **Glama:** [![SportStatsAPI MCP connector](https://glama.ai/mcp/connectors/com.sportstatsapi/sports-data/badges/score.svg)](https://glama.ai/mcp/connectors/com.sportstatsapi/sports-data)

## Access

Sign in with your SportStatsAPI account (OAuth; clients such as Claude ask when you connect) or send an API key as `Authorization: Bearer <key>`. A free account works (non-commercial, with the credit line "Data: SportStatsAPI"; from 1 January 2027 it sees matches from 3 days back to 3 days ahead, without live scores). What each plan includes: https://sportstatsapi.com/pricing/. `list_sports` and `find_leagues` work without an account. A tool asked for something outside the account's plan answers with what is not included.

A prepaid (pay-as-you-go) key from card credits works too: each tool call is charged from its balance at the per-call price (https://sportstatsapi.com/docs/pay-per-call/). With OAuth, a connection uses the prepaid key only when you choose it on the sign-in page or it is the account's only key.

## Tools

37 tools, all read-only.

| Tool | What it gives |
|---|---|
| `list_sports` | The current sports and how many competitions each has |
| `find_leagues` | Competitions by name or country, with their ids |
| `find_teams` | Teams by name |
| `find_players` | Players by name in team sports, with their ids |
| `get_matches` | Fixtures and results by day or date range, optionally of one league; TV channels and highlights where known |
| `get_live_matches` | Matches in play now, with score and minute (Free until 31 December 2026; from 1 January 2027 Basic or a paid plan) |
| `get_match` | One match: score, status, events, venue, referee, TV channels, highlights |
| `get_match_details` | Statistics or box score, lineups, injuries, play-by-play |
| `get_summary` | Ready paragraphs on a match, team, league or player, from our data only |
| `get_match_briefing` | Form, streaks, home and away records, head-to-head, table and stakes, as facts and sentences |
| `get_team_briefing` | A team's form, streaks, table place, last and next match |
| `get_facts` | A match's or team's fact sentences, most important first |
| `get_league_facts` | What finished matches changed in a league |
| `get_h2h` | Head-to-head of two teams over every meeting in our data. Not on Free; without Insights the results without facts (Basic: the current season's meetings; One sport and All sports: every meeting); the facts need Insights. Prepaid keys: `results_only` for the cheaper results-only answer |
| `get_standings` | League table, its history and season statistics |
| `get_team` | Team profile, squad, next matches |
| `get_player` | Player profile and season statistics |
| `get_transfers` | Soccer transfers |
| `get_bracket` | Cup knock-outs and tennis draws |
| `get_races`, `get_race`, `get_race_briefing`, `find_horses`, `get_runner_form`, `get_racing_stats` | Horse racing: race cards, results, form and statistics |
| `get_mma_events`, `get_mma_event`, `get_mma_fighter`, `get_boxing_events`, `get_boxing_event`, `get_boxing_fighter`, `get_golf_tournaments`, `get_golf_leaderboard`, `get_golf_player`, `get_snooker_darts_tournaments`, `get_snooker_darts_tournament`, `get_snooker_darts_player` | MMA, boxing, golf, snooker and darts: events and tournaments, fight cards and leaderboards, fighters and players |

The full, current list of tools: https://mcp.sportstatsapi.com/.well-known/mcp.json

Facts only, no predictions.

## Connect

Clients that support remote MCP servers (Claude, ChatGPT, Cursor, VS Code and others) connect to the URL directly.

For clients that only run local (stdio) servers, this repository has a small image that connects to the hosted server:

```sh
docker build -t sportstatsapi-mcp .
docker run -i --rm sportstatsapi-mcp                                   # sign in when the client asks
docker run -i --rm -e SPORTSTATSAPI_KEY=your_key sportstatsapi-mcp     # with an API key
```

or without Docker:

```sh
npx -y mcp-remote@0.1.29 https://mcp.sportstatsapi.com/mcp --transport http-only
```

## Images

Team logos, competition logos and player photos are provided to identify teams, competitions and players. Rights stay with the leagues, clubs and players; you need their permission before using these images.

## Licence

The files in this repository are MIT licensed, copyright Modulout LLC (SportStatsAPI). The SportStatsAPI service and its data are not: they are used under https://sportstatsapi.com/legal/terms/.

## Contact

info@sportstatsapi.com · https://sportstatsapi.com/contact/
