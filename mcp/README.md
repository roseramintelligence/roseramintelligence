# Roseram MCP and Developer API

Roseram is an independent AI-powered coding workspace. Connect public Roseram information, search and training tools to your existing AI assistant. Eligible Roseram developers can also request metered coding advice, code review and assessment through their own developer API key.

- **MCP Registry:** [io.github.roseramintelligence/roseram](https://registry.modelcontextprotocol.io/v0.1/servers?search=roseram)
- **MCP endpoint:** `https://roseram.com/mcp` (Streamable HTTP)
- [Connection instructions](https://roseram.com/docs/mcp) · [Developer API](https://roseram.com/developers) · [Plans and usage](https://roseram.com/plans)

**Availability note (verified December 24, 2026):** the public information, search and training tools are available. The live product information tool currently reports that the developer API is disabled. Metered generation and direct model requests require the operator to enable the developer API as well as individual account eligibility. No paid endpoint has been live-tested in this check.

For additional local-model chats, workflow builders and SDKs, see the [extended MCP client integration guide](clients.md): LM Studio, Jan, AnythingLLM, LibreChat, TypingMind, Flowise, Langflow, n8n (conditional transport support), Vercel AI SDK and LangChain.

## Repository-hosted plugin preview

A configuration-only Roseram public connector plugin is available directly from the Roseram GitHub repository. It has no local executable, hooks or credentials. This is not an official public app-store approval.

Claude Code:

```sh
claude plugin marketplace add roseramintelligence/roseramintelligence
claude plugin install roseram-public@roseram-connectors
claude mcp list
```

Codex:

```sh
codex plugin marketplace add roseramintelligence/roseramintelligence
codex plugin marketplace list
```

Then open the local marketplace in the supported Codex plugin installation interface and select Roseram Public. See the [plugin preview source](../plugins/roseram-public). The published GitHub marketplace was registered in clean temporary Claude Code and Codex environments. Claude Code installed the plugin and connected to the endpoint; one health check timed out fetching tools but a subsequent check connected. No model calls were made. Codex marketplace registration succeeded; live Codex plugin execution has not been verified.

## One-click connection links

- [Add to VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522roseram%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Froseram.com%252Fmcp%2522%257D) ([official configuration link format](https://code.visualstudio.com/api/extension-guides/ai/mcp)).
- [Add to Cursor/Grok Build](https://cursor.com/install-mcp?name=roseram&config=eyJ1cmwiOiJodHRwczovL3Jvc2VyYW0uY29tL21jcCJ9) ([install-link documentation](https://docs.grok.com/build/agents-window/mcp/install-links)).
- [Add to Kiro](https://kiro.dev/launch/mcp/add?name=Roseram&config=%7B%22url%22%3A%22https%3A%2F%2Froseram.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D).

These links contain only the public server URL and its name, not credentials. The app must be installed and you must review the connection before accepting.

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

### Kiro (IDE, CLI, web and mobile)

[Add Roseram to Kiro](https://kiro.dev/launch/mcp/add?name=Roseram&config=%7B%22url%22%3A%22https%3A%2F%2Froseram.com%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D) opens the client with the public endpoint prefilled, without auto-approving any tools. Review the configuration before saving. Alternatively, merge the remote server into the appropriate Kiro MCP settings:

```json
{"mcpServers":{"roseram":{"url":"https://roseram.com/mcp","disabled":false,"autoApprove":[]}}}
```

See [Kiro's official install and sharing documentation](https://kiro.dev/docs/mcp/share/). The install link is distinct from approval in Kiro's reviewed registry.

### Perplexity (Computer, web, desktop)

In the supported [custom remote connector surface](https://www.perplexity.ai/help-center/en/articles/11502712-local-and-remote-mcps-for-perplexity), name the connector Roseram, enter `https://roseram.com/mcp`, select Streamable HTTP and no authentication for public tools. Keep the host's tool approvals enabled. Subscription and organization restrictions of the host may apply.

### Zed

Open Zed's AI settings and add a remote MCP server. Merge this into the [documented context server settings](https://zed.dev/docs/reference/all-settings) if configuring manually:

```json
{"context_servers":{"roseram":{"url":"https://roseram.com/mcp"}}}
```

If your client requires OAuth even for this public endpoint, use another compatible client while the account-authenticated connector is being prepared.

### JetBrains AI Assistant / Junie / IDE Codex

Use Settings → Tools → AI Assistant → Model Context Protocol (MCP) and add a remote Streamable HTTP server. [JetBrains documentation](https://www.jetbrains.com/help/ai-assistant/mcp.html) explains the setup and the IDE's scope settings.

### Open WebUI

An administrator can use Settings → Integrations → Tools → Connectors → MCP, set the connection ID to `roseram`, use `https://roseram.com/mcp` and select None for authentication. Verify the connection before saving, then enable it in the chat. [Open WebUI documentation](https://docs.openwebui.com/features/tools/mcp/) explains this setup. Do not use a single personal bearer key shared among an entire Open WebUI deployment.

### Devin Desktop (formerly Windsurf) and compatible local coding agents

Use your installed client's MCP settings to add the remote HTTPS endpoint. [Devin Local's customization guide](https://docs.devin.ai/desktop/devin-local/customizations) links to its client-specific MCP setup. No marketplace approval or live client-specific test is represented by these manual instructions.

### Cline CLI

```sh
cline mcp add roseram https://roseram.com/mcp --transport http --yes
```

[Cline's MCP documentation](https://docs.cline.bot/mcp/mcp-overview) explains remote setup. Installation of this exact public endpoint was verified in a clean Cline 3.0.77 CLI configuration; the isolated workspace was not trusted, so the client tool-list/agent execution check was not performed. Do not change your own workspace trust settings just for this connector.

### Cursor, Continue, Cline and other compatible MCP clients

Add `https://roseram.com/mcp` using the client's remote HTTP MCP configuration. Use the client's secure credential inputs for a personal key; don't paste keys into shared configuration or version control.

## Transparent onboarding and cost

1. **Explore without registering or paying.** Connect the public MCP endpoint and run `roseram_product_info` for plans and current developer API status. The public search and lesson catalog are also usable without Roseram credentials. The host application may have its own subscription or usage charges.
2. **Sign in or register on Roseram itself.** Start at [Roseram](https://roseram.com/) using the site's account controls; don't enter passwords or payment details in an AI prompt or an unofficial connector.
3. **Check eligibility before upgrading.** [Developer settings](https://roseram.com/developers) currently say **Preview only — inference disabled**. Do not upgrade just to use a currently unavailable endpoint. When enabled, developer API access requires an active Pro Super subscription and enough prepaid credits. See [current plans](https://roseram.com/plans).
4. **Keep account credentials private.** When access is enabled, generate your own personal developer key in the signed-in developer settings; the page warns that a newly created key replaces the old key. Save it in a supported client's secure credential store, not a chat, repository, shared workspace, URL or public config. Never send a key to a third-party directory.
5. **Review charges and disconnect.** Check the usage and billing section in developer settings for actual metered usage and funding source. An MCP host subscription is separate from Roseram credits. Remove the connector from the host when no longer needed. If a developer key is compromised, rotate it from Roseram and update all authorized clients because rotation replaces the previous key.
6. **Read the policies.** Review Roseram's [privacy policy](https://roseram.com/privacy), [terms](https://roseram.com/terms), and contact support@roseram.com for account or billing questions. The public connector returns reference information; only submit code or other data that you are allowed to share.

Current production verification covers the public tool protocol, not account creation, payments or paid model execution. A universal login-free model provider or guaranteed cost saving is not claimed.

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
