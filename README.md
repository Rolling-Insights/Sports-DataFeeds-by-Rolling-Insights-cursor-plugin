# Sports DataFeeds by Rolling Insights (Cursor plugin)

Live sports data for AI agents through the hosted DataFeeds MCP server, plus the DataFeeds agent skill.

Covers NFL, NBA, MLB, NHL, NCAA Football, NCAA Basketball, PGA, English Premier League, Serie A, La Liga, and darts.

## Setup

1. Get a DataFeeds RSC token. A 30-day free trial is at https://accounts.rolling-insights.com/register. Trial tokens can access the latest two seasons of player stats.
2. In Cursor, open Plugins, then Configure, and set `RSC_TOKEN` to your token. The token is never stored in this repo.

Without a token, the MCP endpoint returns 401. This is expected.

## What is included

- MCP server: `https://mcp.datafeeds.rolling-insights.com/mcp` (defined in `mcp.json`). 13 tools: `get_schedule`, `get_schedule_week`, `get_schedule_season`, `get_live`, `get_team_info`, `get_player_info`, `get_team_stats`, `get_player_stats`, `get_injuries`, `get_depth_charts`, `get_play_by_play`, `get_field`, `get_events`.
- Skill: `skills/datafeeds-sports-api`, copied from [Rolling-Insights/sports-datafeeds-by-rolling-insights-skill](https://github.com/Rolling-Insights/sports-datafeeds-by-rolling-insights-skill) at commit `5ef760122ce43d916c9147580aa66af2ad0c190b` (production branch). Includes `SKILL.md`, `references/`, `scripts/`, and `tests/`.

## Local test

Copy this folder to `~/.cursor/plugins/local/sports-datafeeds-by-rolling-insights`, reload Cursor, and confirm the skill and the `datafeeds` MCP server load.

## Support

support@rolling-insights.com. Docs: https://docs.datafeeds.rolling-insights.com/

## License

MIT. See `LICENSE`.

## Updating the skill

The skill copy is pinned. When the skill repo changes, re-copy the files, bump the plugin version, and record the new SHA here.
