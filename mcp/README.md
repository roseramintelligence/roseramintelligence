# Roseram MCP and Developer API

Roseram is an independent AI-powered coding workspace. Connect public Roseram information, search and training tools to your existing AI assistant. Eligible Roseram developers can also request metered coding advice, code review and assessment through their own developer API key.

- **MCP Registry:** [io.github.roseramintelligence/roseram](https://registry.modelcontextprotocol.io/v0.1/servers?search=roseram)
- **MCP endpoint:** `https://roseram.com/mcp` (Streamable HTTP)
- [Connection instructions](https://roseram.com/docs/mcp) · [Developer API](https://roseram.com/developers) · [Plans and usage](https://roseram.com/plans)

**Availability note (verified December 24, 2026):** the public information, search and training tools are available. The live product information tool currently reports that the developer API is disabled. Metered generation and direct model requests require the operator to enable the developer API as well as individual account eligibility. No paid endpoint has been live-tested in this check.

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

### Gemini CLI

Use the documented remote HTTP configuration to include only the three public tools:

```sh
gemini mcp add --transport http --include-tools roseram_product_info,roseram_search,roseram_training roseram https://roseram.com/mcp
gemini mcp list
```

See the [Gemini CLI MCP documentation](https://geminicli.com/docs/tools/mcp-server/). This is a manual connector setup, not a gallery listing or a change to Gemini's underlying model.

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

The public model ID is `roseram`; the current production code configures that alias to Gemini 3.8 Flash. This API does not imply arbitrary upstream model selection, native Anthropic Messages, full native Codex provider compatibility, or replacement of a host's own underlying model. Follow the client-specific instructions and test a small, authorized request before relying on an integration. Review current [API requirements](https://roseram.com/developers) and [rates](https://roseram.com/plans).

### Other custom-model clients

The following are documented setup surfaces, **not yet validated with a live metered Roseram request**. Configure them only after confirming the API is enabled and your developer account is eligible. Use the client’s secure credential storage.

- [VS Code: Manage Language Models](https://code.visualstudio.com/docs/agent-customization/model-providers): choose **Custom Endpoint**, API type `chat-completions`, full endpoint `https://roseram.com/api/v1/chat/completions`, model `roseram`. Configure a maximum of 4,096 output tokens, text only; enable tool-calling only after testing the client’s request shape.
- [Cline: OpenAI-compatible provider settings](https://docs.cline.bot/provider-config/openai-compatible): set the base URL to `https://roseram.com/api/v1` and model ID to `roseram`.
- [Continue: OpenAI-compatible API configuration](https://docs.continue.dev/customize/model-providers/top-level/openai): use `provider: openai`, `model: roseram`, `apiBase: https://roseram.com/api/v1`; use its secure key and Chat Completions configuration. Do not assume embeddings or autocomplete support.
- [OpenCode: custom providers](https://opencode.ai/docs/providers): configure its documented OpenAI-compatible runtime and the same base URL and model ID. Do not select remote catalog models not documented by Roseram.

The direct API is separate from the MCP connector. Current eligibility and metered rates are described in the [developer API page](https://roseram.com/developers) and [plans](https://roseram.com/plans).

## Verification

The live MCP endpoint negotiated protocol 2025-11-25, advertised all four tools, and returned successful results from the three public tools. No paid generation was invoked in that check. The official registry record is active. Listing in the registry does not imply that every downstream marketplace has approved or indexed it.

Roseram is independent of OpenAI, Anthropic, xAI, Microsoft, Cursor and other third-party hosts. Their product names identify connection targets, not endorsements or affiliations.
