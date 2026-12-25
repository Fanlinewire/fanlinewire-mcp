# FanDuel Odds API for Hermes Agent, by FanLine Wire

Get live and pre-match FanDuel odds in Hermes. Start with no account and no key: see which FanDuel markets are moving, recent price drops and how many markets are open in each sport. Add a free key, sent by email, to open the full FanDuel odds board: moneylines, spreads, totals, alternate lines and player props for every NFL, college football, NBA and men's college basketball game, plus named prices and lines for soccer, tennis, hockey and every other sport FanDuel lists.

The data comes from the [FanLine Wire FanDuel odds API](https://fanlinewire.com/fanduel-odds-api) through its hosted MCP server. FanLine Wire is an independent service and is not affiliated with or endorsed by FanDuel. It places no bets. Odds are information for adults (18+), not betting advice.

## Install

```bash
hermes plugins install fanlinewire-fanduel-odds --enable
```

Start a new session, then try:

- "Which FanDuel prices just dropped?"
- "How many FanDuel markets are live right now, by sport?"
- "Get me a free FanLine Wire key."

With your own key:

- "Show me FanDuel's spread and total for tonight's NBA games."
- "What are FanDuel's player points lines for the Celtics game?"

## Free use

| | Without a key | With your own free key |
| --- | --- | --- |
| What you see | The 20 or so markets that changed most recently, the last 12 price drops, and market counts | All of that, plus the full board |
| Detail | Fixture, market and American price. Team or player name, line and American price for the markets that just changed | Names, lines, American and decimal prices for every sport, plus player props and alternate lines for NFL, NCAAF, NBA and NCAAB |
| Allowance | 5 calls a minute, 42 an hour, 1,000 a day, **shared by all Hermes users** | 100 board requests a day (20 a minute), just for you |
| Sign-up | None | Email only, no card |

If the shared allowance is used up, Hermes tells you when it resets. Hourly limits reset on the hour, daily limits at 00:00 UTC.

## Use your own key

1. Ask Hermes: "Get me a free FanLine Wire key." It asks which email to use and submits it once you agree. Or enter your email yourself at [fanlinewire.com](https://fanlinewire.com/#getkey). Either way, the key arrives by email.
2. Run this in a terminal. Answer `Y` to the authentication question, paste the key, then `Y` to enable the tools:

   ```bash
   hermes mcp add fanlinewire --url https://api.fanlinewire.com/mcp --auth header
   ```

3. Start a new session. Your own connection replaces the shared one.

Paid plans use the same steps. To go back to the shared allowance, run `hermes mcp remove fanlinewire`.

## Tools

| Hermes tool | Use |
| --- | --- |
| `mcp__fanlinewire__get_live_fixtures` | In-play markets that just changed. |
| `mcp__fanlinewire__get_prematch_fixtures` | Upcoming markets that just changed. |
| `mcp__fanlinewire__get_fixture_by_name` | Look for one match among the markets that just changed. |
| `mcp__fanlinewire__get_market_summary` | How many markets are open, live and pre-match, by sport. |
| `mcp__fanlinewire__get_price_drops` | The most recent price drops, before and after. |
| `mcp__fanlinewire__get_feed_health` | Whether the feed is up and how fresh it is. Uses no allowance. |
| `mcp__fanlinewire__request_free_key` | Emails you a free key, only after you agree. Shown until you add your own key. |
| `mcp__fanlinewire__list_games` | Your key: every NFL, NCAAF, NBA and NCAAB game in New Jersey, Kansas or Colorado. |
| `mcp__fanlinewire__get_game_odds` | Your key: named odds and lines for a game or league, filtered by market, period or player. |
| `mcp__fanlinewire__get_full_board` | Your key: every FanDuel market in every sport, by sport, event or market. |

The odds tools are read-only. There is no odds history and no way to place a bet.

## What a user should know

- Requests go to `https://api.fanlinewire.com/mcp` with the tool name and arguments the agent picks (sport, team, game, market, limits).
- `demo-hermes` in `mcp.json` is a public, rate-limited key shared by everyone. It is not a secret.
- Your email is sent to FanLine Wire only if you agree to a free key. It is stored with your key, and used to send it and for messages about your FanLine Wire account.
- FanLine Wire's server sees your IP address, like any website, and counts requests per key.
- Data is for personal use. Odds may not be resold. See the [terms](https://fanlinewire.com/terms) and [privacy policy](https://fanlinewire.com/privacy).
- The package is one connection and one skill. It has no code, shell commands, local files, background processes, telemetry or self-updater.
- FanLine Wire runs this service and maintains this plugin.

## Links

- [FanDuel odds API](https://fanlinewire.com/fanduel-odds-api)
- [FanDuel live odds](https://fanlinewire.com/fanduel-live-odds)
- [API documentation](https://fanlinewire.com/docs)
- [API reference for AI agents](https://fanlinewire.com/llms.txt)
- Support: support@fanlinewire.com

## License

MIT for this package. The FanLine Wire service has its own [terms](https://fanlinewire.com/terms). FanDuel is a trademark of its respective owner.
