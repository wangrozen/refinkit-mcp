# RefinKit

RefinKit provides engineering calculations for refining and petrochemicals. This plugin connects Cursor to the RefinKit MCP server.

MCP is included with a RefinKit Pro plan.

## Connect

The server address is:

```text
https://www.refinkit.com/api/mcp
```

After you install the plugin, Cursor asks you to sign in to RefinKit. Use a Pro account and approve the connection.

You can also add the server yourself:

```json
{
  "mcpServers": {
    "refinkit": {
      "url": "https://www.refinkit.com/api/mcp"
    }
  }
}
```

## Calculations

The MCP server currently offers these calculations:

- General unit conversion
- Mass calculation
- Solution dilution calculation
- Mass fraction and mole fraction conversion
- Gas concentration conversion between ppm and mg/m³
- API gravity, specific gravity and barrels-per-ton conversion
- Common chemical molecular weight lookup
- Mixed oil density
- Pipe velocity, diameter, and Reynolds number calculation

## Links

- Website: [https://www.refinkit.com](https://www.refinkit.com)
- Privacy Policy: [https://www.refinkit.com/privacy](https://www.refinkit.com/privacy)
- Terms of Service: [https://www.refinkit.com/terms](https://www.refinkit.com/terms)

## License

MIT
