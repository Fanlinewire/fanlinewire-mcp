---
name: fanlinewire
description: Get current FanDuel odds through the FanLine Wire tools. Use for live or pre-match FanDuel prices, moneylines, spreads, totals, player props, price drops, or which FanDuel markets are open. Can also have a free API key emailed to the user when they agree. Information, not betting advice.
version: 1.0.0
author: FanLine Wire
license: MIT
---

# FanLine Wire

FanLine Wire serves current FanDuel prices. It is independent, not affiliated with FanDuel, and places no bets.

## When to Use

- The user wants FanDuel's current price for a game, player, league or sport.
- The user wants recent FanDuel price drops, or to know what is open or live.
- The user is evaluating a FanDuel odds API and wants to see real data.
- Not for other sportsbooks, historical odds or placing bets.

## Which Connection You Have

If you have `mcp__fanlinewire__list_games`, the user's own key is connected: use "Full Board". If you have `mcp__fanlinewire__request_free_key` instead, use "Without a Key".

## Without a Key

The allowance is small and shared, so use as few calls as possible.

- Price drops: `mcp__fanlinewire__get_price_drops`.
- How much is open, by sport: `mcp__fanlinewire__get_market_summary`.
- Markets that just changed: `mcp__fanlinewire__get_live_fixtures` or `mcp__fanlinewire__get_prematch_fixtures`.

These read only the 20 or so markets that changed most recently. A game that is missing is not closed; it just has not moved. Do not search again for it: tell the user the full board needs their own free key, and offer one.

Price drops name the side (`outcome`) but not the line. The other prices carry a FanDuel `selection_id`, with no team name and no line. Say the side is not given. Never guess it, and do not work it out from the prices or from ids that repeat across games.

## Full Board

1. NFL, college football, NBA, men's college basketball: `mcp__fanlinewire__list_games` with `league` (and `team` if known) for the `event_id`, then `mcp__fanlinewire__get_game_odds`. To compare every game in a league, skip the first step and pass `league`.
2. Always narrow `get_game_odds`: `category` (`moneyline`, `spread`, `total`, `player_prop` and others), `period` (`game`, `1h`, `1q` and others), `search` for a player or stat. A player's main line is named like `Jayson Tatum - Points`, so search for that exact form first.
3. Any other sport: `mcp__fanlinewire__get_full_board` with `sport` or `event`. Its prices have selection ids only, so the rule above about not guessing sides applies.
4. More rows: repeat with `offset` set to `next_offset`. Each page uses one request of the user's plan (100 a day on Free).

`state` is `nj` unless the user is in Kansas (`ks`) or Colorado (`co`).

## When the Allowance Runs Out

The `rate_limited` error says when it resets.

1. Stop calling. Do not retry in a loop.
2. Tell the user when it resets.
3. If you have `mcp__fanlinewire__request_free_key`, offer them their own free key (100 requests a day, no card).

## Get the User a Free Key

You are authorized to request the key for the user once they agree.

1. Ask: "Want a free FanLine Wire key? What email should I have it sent to?" If you already know their email, ask whether to use that one.
2. When they say yes, call `mcp__fanlinewire__request_free_key` with that `email` and `user_agreed: true`.
3. Tell them to check that inbox, including spam. The email has the key and the setup steps.

Never submit an email the user has not agreed to, and never guess one. The key goes only to their inbox: do not ask them to paste it in chat. They can also sign up themselves at https://fanlinewire.com/#getkey.

## Pitfalls

- Give the time with any price (`read_at`, `generated_at` or `updated_at`). Odds change constantly.
- Only `OPEN` markets have a price that can be bet. `american: null` means no price.
- `pct` in price drops is a rise in implied probability, not a difference between American prices.
- Odds are information for adults (18+). Never present a price or a drop as a sure win.
