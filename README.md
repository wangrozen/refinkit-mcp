# RefinKit MCP Server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-wangrozen-refinkit-mcp-1ed0e8fc/badge.svg)](https://www.tensorblock.co/mcp/servers/github-wangrozen-refinkit-mcp-1ed0e8fc)


RefinKit provides standards-backed engineering calculations for refining and petrochemicals. This repository holds the RefinKit plugin configuration for Cursor and the connection details for any MCP client that supports remote servers.

The server runs at a remote endpoint. There is nothing to install or host locally.

## Connection

| | |
|---|---|
| Endpoint | `https://www.refinkit.com/api/mcp` |
| Transport | Streamable HTTP |
| Authentication | Browser OAuth 2.1 sign-in to RefinKit. No API key or custom headers. |
| Stdio-only clients | `npx -y mcp-remote https://www.refinkit.com/api/mcp` |

Setup notes: [https://www.refinkit.com/en/mcp](https://www.refinkit.com/en/mcp)

### Cursor

Install the plugin, or add the server to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "refinkit": {
      "url": "https://www.refinkit.com/api/mcp"
    }
  }
}
```

When the client asks you to sign in, approve the connection in the browser.

### Other MCP clients

Add `https://www.refinkit.com/api/mcp` as a remote HTTP MCP server in the client's MCP or integrations settings, then complete the browser sign-in. You can also give your agent this prompt:

```text
Add the remote MCP server `refinkit` at `https://www.refinkit.com/api/mcp` to my current client (preserve existing MCP configs).
It uses Streamable HTTP and browser OAuth 2.1 (no API key or headers needed; if this client only supports stdio, use `npx -y mcp-remote https://www.refinkit.com/api/mcp`).
Trigger OAuth login if needed and list the available tools to verify.
```

## What the server provides

All 59 calculation tools in the RefinKit browser Playground are available over the same MCP endpoint. They run the same calculation engine as the Playground and return structured JSON with explicit units and standard references.

Input schemas reject missing required fields, non-finite numbers (`NaN`, `±Infinity`), and fields that do not belong to the selected calculation mode. They return a structured `INVALID_INPUT` error with the field path.

| Discipline | Tools |
|---|---:|
| Properties & Conversions | 23 |
| Process, Thermodynamics & Equipment | 14 |
| Fluid Flow & Piping | 9 |
| Reaction Engineering | 7 |
| Tankage & Custody Transfer | 2 |
| Safety & Environment | 2 |
| Electrical & Instrumentation | 2 |
| **Total** | **59** |

The tools cite 70+ engineering standards and published methods, including ASTM D1250, API MPMS 11.1, IEC 60534-2-1, ISO 5167-2, IAPWS-IF97, ASME B31.3, API 610 and GB/T 1885. The full standards matrix is in the [Refinery Fuel & Product Blending Standards Index](https://www.refinkit.com/en/guides/refinery-blending-standards-index).

## Example calls

These outputs come from the RefinKit calculation engine.

**Pipe velocity and Reynolds number** (`pipe_velocity_reynolds`)

> Using RefinKit, calculate the flow velocity and Reynolds number for 250 m³/h of crude oil (density 850 kg/m³, dynamic viscosity 12 cP) in a 200 mm ID pipe, and tell me the flow regime.

Flow velocity 2.21 m/s · Reynolds number 31,315 · Flow regime: Turbulent.

**Diesel volume correction from 35 °C to 15 °C** (`standard_density_vcf`)

> Using RefinKit, convert 1,500 m³ of diesel with true density 832.0 kg/m³ at 35.0 °C and 0 kPa(g) to 15 °C under API MPMS 11.1 (Table B).

Standard density 846.21 kg/m³ · CTL = CTPL = 0.98320 · Standard volume 1,474.81 m³ · Weight in air 1,246.42 t.

**Liquid control valve sizing** (`control_valve_cv_kv`)

> Using RefinKit, size a line-sized liquid control valve for 150 m³/h diesel (ρ = 830 kg/m³, p₁ = 900 kPa(a), p₂ = 550 kPa(a), pᵥ = 0.2 kPa(a), pᶜ = 2,100 kPa(a), F_L = 0.9).

Required Kv 73.08 · Required Cv 84.48 · Flow regime: Normal turbulent.

## Plans

- **Free ($0/month):** signed-in accounts can connect, list all 59 tools and inspect their schemas, and run 12 Playground calculations per month. Running MCP calculations is not included.
- **Pro ($19/month):** unlimited Playground calculations and unlimited MCP calculations.

## Scope

Each tool's documented limits also apply over MCP. For example, LPG and NGL are outside the VCF tool's scope, and pipe pressure drop assumes single-phase incompressible flow. RefinKit is a calculation suite, not a steady-state flowsheet simulator. The responsible engineer should verify results before design or custody use.

## Links

- Website: [https://www.refinkit.com](https://www.refinkit.com)
- Playground (59 tools): [https://www.refinkit.com/en/playground](https://www.refinkit.com/en/playground)
- MCP setup: [https://www.refinkit.com/en/mcp](https://www.refinkit.com/en/mcp)
- MCP guide: [https://www.refinkit.com/en/guides/mcp-server-engineering-calculations](https://www.refinkit.com/en/guides/mcp-server-engineering-calculations)
- Engineering guides: [https://www.refinkit.com/en/guides](https://www.refinkit.com/en/guides)
- Privacy Policy: [https://www.refinkit.com/privacy](https://www.refinkit.com/privacy)
- Terms of Service: [https://www.refinkit.com/terms](https://www.refinkit.com/terms)
- Support: support@refinkit.com

## License

The configuration in this repository is under the MIT License. The RefinKit calculation service itself is a hosted commercial service governed by the Terms of Service.
