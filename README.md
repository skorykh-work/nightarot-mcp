# Nightarot MCP server

Free tarot tools for AI assistants. A remote, read-only MCP server: no account, no API key, nothing is stored, and it never calls an AI model.

Endpoint: https://nightarot.com/mcp (Streamable HTTP, JSON)

## Add it to your client

```bash
# Claude Code
claude mcp add --transport http nightarot https://nightarot.com/mcp
```

```json
// Cursor: .cursor/mcp.json, and the same shape in most MCP clients
{ "mcpServers": { "nightarot": { "url": "https://nightarot.com/mcp" } } }
```

In Claude (claude.ai or the desktop app): Settings, Connectors, add a custom connector, paste the URL.

## Tools

- `draw_tarot_cards`: one card, three cards or a Celtic Cross, each card upright or reversed at random.
- `get_tarot_card_meaning`: any of the 78 cards, upright and reversed, in love and at work.
- `get_daily_tarot_card`: one card for the day.
- `yes_or_no_tarot`: a card with a yes, no or maybe verdict.

Languages: en, ru, es, pt, de, fr, it, pl, tr, id, uk.

## Example

Ask your assistant "What does the Star mean in love?" and it calls `get_tarot_card_meaning` with `{"card": "The Star", "language": "en"}`. The server answers with text like this:

```
The Star
Keywords: hope, healing, inspiration, faith
Upright: A naked woman kneels by a pool and pours water onto the earth and into the stream, with a great star above her. After the storm comes calm and quiet hope. ...
In love: In love it means a gentle renewal of trust, healing after pain and an openness to the future. A hopeful meeting is possible. Reversed, disappointment or a lack of faith in feelings.
Advice: Take one small step that supports your hope, and do not compare yourself with others.
Full page: https://nightarot.com/en/cards/the-star
```

The result also comes back as structured data (`structuredContent`: card, keywords, meanings).

To check the raw protocol, POST `{"jsonrpc":"2.0","id":1,"method":"tools/list"}` with content-type `application/json` to the endpoint.

## Limits

20 requests a minute per address, and a daily ceiling for the whole endpoint. The card texts are the ones published on nightarot.com, also available as an open dataset: https://github.com/skorykh-work/tarot-card-meanings (CC BY 4.0).

For reflection and entertainment, not for predictions or advice.

Site: https://nightarot.com
Docs: https://nightarot.com/en/blog/nightarot-tarot-mcp-server
Registry name: io.github.skorykh-work/nightarot
License: MIT.
