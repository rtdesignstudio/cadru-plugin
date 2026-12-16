# Cadru for Claude

Make Instagram carousels, printed hardcover photo albums, 8-page zines and social covers from your own photos, by asking Claude. This plugin is the Cadru skill; it works with the Cadru connector, which you add once:

- **The Cadru connector** (`https://cadru.photo/mcp/account`): the tools that make and edit posts in your Cadru account. Add it from the Claude directory (Customize -> Connectors -> Cadru -> Connect) and sign in with your Cadru account. If it is missing, the skill tells you how to add it.
- **The Cadru skill** (this plugin): how to use those tools well - find the post you have open before changing it, ask once for the story behind the photos, build an album as a story rather than a grid, size words for paper, check the result before calling it ready, and never order, pay or publish for you.

Everything Claude makes opens in the Cadru editor at https://cadru.photo, where you change anything, export the images, or order the printed album yourself.

## Install

Claude Code:

```
/plugin marketplace add rtdesignstudio/cadru-plugin
/plugin install cadru@cadru
```

claude.ai and the Claude desktop app: Customize -> Plugins -> add the marketplace `rtdesignstudio/cadru-plugin`, install Cadru, then connect the Cadru connector from Customize -> Connectors.

Claude Code also needs the connector: add `https://cadru.photo/mcp/account` as an http MCP server named `cadru` and sign in when asked.

## Try

- "Make a carousel from these photos of our trip to Lisbon"
- "Turn these 60 photos into a printed album for my parents' anniversary"
- "Make a zine from my last carousel"
- "Make a LinkedIn cover from this photo with the title 'Studio notes'"

More: https://cadru.photo/ai
