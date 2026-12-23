# Roseram MCP and Developer API

Roseram is an independent AI-powered coding workspace. Connect public Roseram information, search and training tools to your existing AI assistant. Eligible Roseram developers can also request metered coding advice, code review and assessment through their own developer API key.

- **MCP Registry:** [io.github.roseramintelligence/roseram](https://registry.modelcontextprotocol.io/v0.1/servers?search=roseram)
- **MCP endpoint:** `https://roseram.com/mcp` (Streamable HTTP)
- [Connection instructions](https://roseram.com/docs/mcp) · [Developer API](https://roseram.com/developers) · [Plans and usage](https://roseram.com/plans)

## Add the public MCP server

Public tools do not require a key. A host supporting custom remote Streamable HTTP MCP servers can add the endpoint manually.

### Claude Code

```sh
claude mcp add --transport http roseram https://roseram.com/mcp
```

Or merge the server into your project's `.mcp.json`:

```json
{"mcpServers":{"roseram":{"type":"http","url":"https://roseram.com/mcp"}}}
```

### Codex CLI

```toml
[mcp_servers.roseram]
url = "https://roseram.com/mcp"
```

### VS Code and GitHub Copilot

Merge into `.vscode/mcp.json`:

```json
{"servers":{"roseram":{"type":"http","url":"https://roseram.com/mcp"}}}
```

Or use Copilot CLI:

```sh
copilot mcp add --transport http roseram https://roseram.com/mcp
```

### Grok Build

```sh
grok mcp add --transport http roseram https://roseram.com/mcp
```

In the xAI Responses API, use the public tools only unless you deliberately configure authorized metered access:

```json
{"type":"mcp","server_url":"https://roseram.com/mcp","server_label":"roseram","allowed_tools":["roseram_product_info","roseram_search","roseram_training"]}
```

### Cursor, Continue, Cline and other compatible MCP clients

Add `https://roseram.com/mcp` using the client's remote HTTP MCP configuration. Use the client's secure credential inputs for a personal key; don't paste keys into shared configuration or version control.

## What the tools do

| Tool | Access | Purpose |
|---|---|---|
| `roseram_product_info` | Public | Current plans, usage terms and developer API requirements |
| `roseram_search` | Public | Search public Roseram documentation, reviews and guides |
| `roseram_training` | Public | Public training and lesson links |
| `roseram_generate` | Metered | Coding advice, reviewing supplied code, or assessing possible issues |

Metered generation requires an eligible Pro Super membership, an enabled developer API, a valid personal developer API key and enough prepaid credits. Configure `Authorization: Bearer <your Roseram developer API key>` securely in a supported client. It does **not** execute code, alter files, inspect repositories not supplied by the user, deploy changes, or certify code security. Your existing client subscription and Roseram usage credits remain separate.

## Direct model API (not MCP)

Some clients permit a custom OpenAI-compatible text endpoint. Roseram exposes a documented subset of Chat Completions and Responses functionality. Use the following developer API settings in clients which support that subset:

```text
Base URL: https://roseram.com/api/v1
Chat Completions: POST /chat/completions
Responses: POST /responses
Model ID: roseram
Authentication: your own Roseram developer API key
```

The public model ID is `roseram`; this API does not imply arbitrary upstream model selection, native Anthropic Messages, full native Codex provider compatibility, or replacement of a host's own underlying model. Follow the client-specific instructions and test a small, authorized request before relying on an integration. Review current [API requirements](https://roseram.com/developers) and [rates](https://roseram.com/plans).

## Verification

The live MCP endpoint negotiated protocol 2025-11-25, advertised all four tools, and returned successful results from the three public tools. No paid generation was invoked in that check. The official registry record is active. Listing in the registry does not imply that every downstream marketplace has approved or indexed it.

Roseram is independent of OpenAI, Anthropic, xAI, Microsoft, Cursor and other third-party hosts. Their product names identify connection targets, not endorsements or affiliations.
