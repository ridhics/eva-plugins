# Ridhics EVA — Claude plugins

EVA brings provenance-cited, institutional equity-valuation data and workflows into Claude
(claude.ai web, Desktop, and Cowork), backed by the Ridhics remote MCP connector.

## Install (self-serve)

**1. Add the marketplace** (in claude.ai → Customize → Connectors → Personal plugins → "+" → Create plugin → Add marketplace):
```
https://github.com/ridhics/eva-plugins
```
Then install the **eva-valuation** plugin from it.

**2. Add the EVA connector** (Customize → Connectors → "+" → Add custom connector):
```
https://mcp.ridhics.com/sse
```
Sign in when prompted. The plugin's skills call this connector for data.

## What's inside
- **eva-valuation** plugin — skills that guide Claude to answer with EVA's source-backed data and a deep
  link to ridhics.com for the full interactive analysis.

For deeper / interactive analysis (full report PDF, interactive DCF, Excel): https://www.ridhics.com
