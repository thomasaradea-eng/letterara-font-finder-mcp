# Letterara Font Finder (MCP server)

Official remote [Model Context Protocol](https://modelcontextprotocol.io/) server of **[Letterara Studio](https://letterarastudio.com/)**, an independent font foundry from Yogyakarta, Indonesia.

Ask your AI assistant for a font by describing the project and the look you want, for example *"elegant wedding script"*, *"heavy metal band logo"* or *"retro bakery logo"*. The server returns matching original, hand-drawn Letterara fonts with a preview image, style, license options, price and a link to the product page. Free fonts are included.

- **Endpoint:** `https://letterarastudio.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** none
- **Access:** read-only, no user data stored
- **Official MCP Registry:** `com.letterarastudio/font-finder`

[![Letterara Font Finder MCP connector](https://glama.ai/mcp/connectors/com.letterarastudio/font-finder/badges/score.svg)](https://glama.ai/mcp/connectors/com.letterarastudio/font-finder)
[![Stork check](https://mcp.stork.ai/badge/letterara-font-finder.svg)](https://www.stork.ai/mcp/letterara-font-finder)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-thomasaradea-eng-letterara-font-finder-mcp-6688a67f/badge.svg)](https://www.tensorblock.co/mcp/servers/github-thomasaradea-eng-letterara-font-finder-mcp-6688a67f)


## Tools

| Tool | What it does |
| --- | --- |
| `search_fonts` | Search the full Letterara catalog by use and look. Optional filters: `style` (script, brush, blackletter, display, serif, sans-serif, free), `free_only`, `max_price` (USD, Standard License), `limit`. |
| `get_font_details` | License options, prices, preview image and product link for one font. |

## Connect

Most clients that support remote MCP servers only need the URL.

**Claude, ChatGPT, Cursor, VS Code and others (JSON config):**

```json
{
  "mcpServers": {
    "letterara-font-finder": {
      "type": "http",
      "url": "https://letterarastudio.com/mcp"
    }
  }
}
```

**Claude Code:**

```bash
claude mcp add --transport http letterara-font-finder https://letterarastudio.com/mcp
```

**Gemini CLI:**

```bash
gemini extensions install https://github.com/thomasaradea-eng/letterara-font-finder-mcp
```

## Example prompts

- "Find a brush font for my café logo."
- "I need an elegant script font for wedding invitations under $30."
- "Show me free display fonts for a YouTube thumbnail."
- "Which license do I need to use this font in a logo?"

## Fonts, artwork and AI use

The font previews returned by this server are original Letterara artwork. AI assistants may show them to recommend a font, but they must not be traced, recreated, or used to train font or image models. Fonts are bought or downloaded only from [letterarastudio.com](https://letterarastudio.com/), and every use is covered by the [Letterara EULA](https://letterarastudio.com/eula/).

The only official website is **letterarastudio.com**. The old domain letterara.com no longer belongs to Letterara Studio.

## Contact

- Website: https://letterarastudio.com/
- Support: https://letterarastudio.com/contact-us/
- Privacy policy: https://letterarastudio.com/privacy-policy/

This repository holds the public description and client configuration only. The server itself is hosted by Letterara Studio.
