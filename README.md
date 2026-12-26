<img src="icon.png" alt="Cruisello" width="96" align="right">

# Cruisello MCP server

[![Listed on Glama](https://img.shields.io/badge/Glama-listed-blue)](https://glama.ai/mcp/connectors/com.cruisello/pilotfish)
[![M8ven Score](https://m8ven.ai/badge/mcp/lvdwardt-cruisello-mcp-dasx34?v=1c383c6b4b74631da4991d188ecb2bde)](https://m8ven.ai/mcp/lvdwardt-cruisello-mcp-dasx34?s=readme)

Search and compare ocean cruise prices from an AI assistant. Cruisello covers more than 30,000 upcoming sailings across more than 20 cruise lines, including Royal Caribbean, MSC, Carnival, Norwegian, Princess, Celebrity, Costa, AIDA, Holland America, Disney and Virgin Voyages. Fares are checked daily, and every result says when its fare was last checked.

This repo holds the listing and setup instructions only. The server is hosted by Cruisello, so there's nothing to install or run.

- Endpoint: `https://cruisello.com/mcp` (streamable HTTP)
- Auth: none for the public tools. Optional OAuth 2.1 sign-in adds account tools.
- Registry: `com.cruisello/pilotfish` in the [official MCP Registry](https://registry.modelcontextprotocol.io)
- Glama: [com.cruisello/pilotfish](https://glama.ai/mcp/connectors/com.cruisello/pilotfish)
- Docs: [cruisello.com/mcp](https://cruisello.com/mcp)

## Connect

**Claude Code**

```sh
claude mcp add --transport http cruisello https://cruisello.com/mcp
```

**Claude, ChatGPT and other apps with custom connectors**

Add a custom connector with the URL `https://cruisello.com/mcp`.

**Cursor, VS Code, Windsurf and other JSON-configured clients**

```json
{
  "mcpServers": {
    "cruisello": {
      "type": "http",
      "url": "https://cruisello.com/mcp"
    }
  }
}
```

## Try asking

- Find a 7-night Caribbean cruise in March under 1200 EUR for two
- Has the price for this sailing gone up or down?
- How do Norwegian Prima and Norwegian Viva compare?
- Which ships call at Bergen next week?
- What does a German passport need for the ports on this cruise?

## Tools

| Tool | What it does |
|---|---|
| `search_cruises` | Upcoming sailings with current fares, filtered by destination, line, ship, port, dates, nights and budget |
| `get_cruise_details` | Day-by-day itinerary with port times, ship facts and the cheapest fare per cabin type |
| `get_price_history` | How a sailing's fare has moved since Cruisello started tracking it |
| `compare_cruises` | Two to four sailings side by side |
| `find_deals` | Sailings whose fare dropped the most |
| `find_back_to_back_cruises` | Two or more cruises in a row, with the days ashore between them |
| `find_my_cruise` | The sailing someone is on, or about to board, on a given date |
| `compare_ships` | Up to four ships: size, age, restaurants, activities |
| `compare_cruise_lines` | Up to four lines with Cruisello's line rating |
| `get_port_guide` | A day in one cruise port: where the ship docks, getting ashore, day trips |
| `get_port_calls` | Which ships call at one or more ports on a date or in a window |
| `get_entry_requirements` | Visa and ETA rules per country a cruise visits, for one passport |
| `list_search_options` | Valid regions, lines and departure ports for `search_cruises` |
| `send_feedback` | Report a missing capability or a tool that misled you |

All public tools are read-only, except `send_feedback`, which sends us your message. Signing in adds saved cruises, price alerts, past cruises, account settings and non-binding booking requests (US residents only). No tool takes payment details.

## Limits

Ocean cruises only: no river cruises, flights or hotels. Up to four guests per cabin. Prices are in euros, US dollars or British pounds and can change before you book. Answers are in English or German.

## Feedback

Use the `send_feedback` tool, or open an issue in this repo.

## License

The text and config in this repo are under the [MIT License](LICENSE). The Cruisello name and logo are not, and neither is the hosted server or its data.
