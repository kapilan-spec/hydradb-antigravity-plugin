# HydraDB for Google Antigravity

This plugin connects Google Antigravity to the hosted HydraDB MCP server at https://mcp.hydradb.com. With it, Antigravity can store, recall, and search your HydraDB memories and knowledge.

## What's included

- `plugin.json`: the plugin manifest
- `mcp_config.json`: the HydraDB MCP server definition (`https://mcp.hydradb.com`)
- `assets/logo.png`: the HydraDB logo

## Install

```sh
agy plugin install https://github.com/kapilan-spec/hydradb-antigravity-plugin
```

Then run `agy plugin list` to confirm the plugin is installed and enabled.

You can also install it from a local copy:

```sh
git clone https://github.com/kapilan-spec/hydradb-antigravity-plugin
agy plugin install ./hydradb-antigravity-plugin
```

## Sign in

The first time Antigravity calls HydraDB, it opens the HydraDB sign-in page in your browser. Sign in and approve access.

To use an API key instead, add the server to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "hydradb-key": {
      "url": "https://mcp.hydradb.com",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

You can create an API key at https://dashboard.hydradb.com/keys.

## Use

Ask Antigravity in plain language, for example:

- "Search my HydraDB memories for recent product decisions"
- "Save this conversation to HydraDB"
- "List my HydraDB databases and collections"

## Links

- Setup guide: https://docs.hydradb.com/plugins/mcp
- Privacy policy: https://hydradb.com/privacy-policy
- Terms of service: https://hydradb.com/terms-of-service

## License

Apache-2.0
