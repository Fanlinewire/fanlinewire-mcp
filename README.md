# FanDuel odds MCP server, by FanLine Wire

Give an AI agent live and pre-match FanDuel odds. This repo holds the packages that connect AI apps to the hosted [FanLine Wire](https://fanlinewire.com) MCP server. The server itself is hosted, so there is nothing to run.

- **Hermes Agent:** see [`hermes-plugin/`](hermes-plugin/README.md).
- **Any other MCP client:** connect to `https://fanlinewire.com/mcp` (streamable HTTP, no key) for the markets that just changed. For the full FanDuel odds board, connect to `https://api.fanlinewire.com/mcp` with your own key in an `x-api-key` or `Authorization: Bearer` header. Free keys: [fanlinewire.com](https://fanlinewire.com/#getkey).

Docs: [fanlinewire.com/docs](https://fanlinewire.com/docs). Support: support@fanlinewire.com

FanLine Wire is independent and not affiliated with or endorsed by FanDuel. It places no bets. Odds are information for adults (18+), not betting advice. FanDuel is a trademark of its respective owner.
