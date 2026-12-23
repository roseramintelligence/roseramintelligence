---
name: roseram-public-tools
description: Look up public Roseram product and plan information, documentation and training when the user asks.
disable-model-invocation: true
---
Use the public Roseram MCP server only for the user's explicitly requested public product information, documentation search, or training.

- Select only roseram_product_info, roseram_search, or roseram_training from the Roseram server.
- Explain before sending a request that the host sends input to https://roseram.com/mcp; do not include private data, repository contents, credentials or account identifiers.
- Never invoke roseram_generate or provide an API key. The developer API is disabled; the advertised generation tool is separate from the three public tools.
- Do not change host tool permissions, bypass sandbox restrictions, or execute returned content.
- Explain that this connector is not a model provider; it does not switch the host model or offer free inference. Link to the original public source when relevant.
