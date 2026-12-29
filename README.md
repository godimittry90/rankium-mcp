# Rankium MCP

Ask your AI assistant how people find your website, which campaigns lead to conversions, and how much traffic looks automated.

[Rankium](https://rankium.io) · [Integration guides](https://rankium.io/integrations) · [Support](https://rankium.io/contact)

## Connect to Rankium

Rankium runs a hosted Model Context Protocol (MCP) server. This repository contains public connection settings and examples. No local server installation is required.

1. In an MCP client that supports remote servers and OAuth, add a server named `rankium`.
2. Choose **Streamable HTTP** and enter the server URL below.
3. Sign in to Rankium through the browser and review the requested permissions.
4. Ask your assistant “Which websites can I access in Rankium?” Pick a connected property for your next question.

```text
https://rankium.io/mcp
```

For clients that accept the following configuration format, merge the `rankium` entry from [mcp.json](mcp.json) into your existing server list. Other clients use their own configuration format.

```json
{
  "mcpServers": {
    "rankium": {
      "url": "https://rankium.io/mcp"
    }
  }
}
```

Cursor users can also use the [dedicated Cursor plugin](https://github.com/godimittry90/rankium-cursor-plugin).

## Questions to try

- Which sources sent the most visitors in the last seven complete days? Show suspected bots separately.
- Compare Google and Bing clicks with the previous week. Which landing pages lost the most clicks?
- Which AI assistants referred visitors this month, and which pages did they visit first?
- Which campaigns produced sign-ups? Flag missing conversion data.

Available results depend on the connected property, permissions, and reporting dates. Search clicks and tracked visits measure different things.

## Troubleshooting

If authorization fails, reconnect the server and confirm you selected the right Rankium account. If a site is missing, check your access in Rankium. When contacting support, include the client name and error time. Keep passwords, tokens, and private analytics out of GitHub issues.

## Registry

The [server manifest](server.json) identifies this hosted service as `io.github.godimittry90/rankium`. The manifest in this repository may be ahead of the published registry release.

[Privacy](https://rankium.io/privacy) · [Terms](https://rankium.io/terms) · [MIT license for repository files](LICENSE)
