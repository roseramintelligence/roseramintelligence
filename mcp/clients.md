# Roseram for AI chat apps, local models and workflow builders

This guide extends the [main connection and onboarding guide](README.md). Roseram's public MCP endpoint is `https://roseram.com/mcp` (Streamable HTTP, protocol 2025-11-25 observed). The three free public tools are `roseram_product_info`, `roseram_search`, and `roseram_training`.

These are documented manual integration surfaces, not official store listings or comprehensive native client test results. Host administrators and subscriptions may restrict custom connectors. Keep approvals enabled, do not grant a client another service's credential, and allowlist the three public tools if the client supports tool selection. The separately metered `roseram_generate` tool is not available while the developer API is disabled. A tool connector does not replace the host's model.

## Native coding assistant previews

### Google Antigravity

The [native Roseram Public Guide preview](../plugins/roseram-antigravity) contains a public MCP allowlist, skill and logo. After obtaining a local copy of this public repository, run the official Antigravity CLI `agy plugin validate --strict /path/to/plugins/roseram-antigravity` and `agy plugin install /path/to/plugins/roseram-antigravity`. Verify `agy plugin list --json`. Strict validation, installation and enabled status passed on CLI 1.6.3 from a fresh public GitHub clone. Marketplace review and in-app inference/tool execution remain unverified. See [official Antigravity plugin docs](https://antigravity.google/docs/build-plugins/).

## Desktop and self-hosted chat

### LM Studio

[Add to LM Studio](https://lmstudio.ai/install-mcp?name=roseram&config=eyJ1cmwiOiJodHRwczovL3Jvc2VyYW0uY29tL21jcCJ9) opens the documented connection review. Alternatively merge:

```json
{"mcpServers":{"roseram":{"url":"https://roseram.com/mcp"}}}
```

[LM Studio MCP docs](https://lmstudio.ai/docs/app/mcp) · [Install-link format](https://lmstudio.ai/docs/app/mcp/deeplink). The host's local model can call public tools; adding this remote tool is not a new local model download.

### Jan Desktop and CLI

Add a remote HTTP MCP server named Roseram in Settings → MCP Servers with the public endpoint URL. For Jan Agent, its documentation describes adding HTTP servers via the CLI.

[Jan Desktop MCP docs](https://docs.jan.ai/desktop/integrations/mcp-servers) · [Jan Agent CLI reference](https://docs.jan.ai/agent/cli). Do not enable global auto-approval simply to connect Roseram.

### LibreChat

An administrator can merge this into `librechat.yaml`:

```yaml
mcpServers:
  roseram:
    type: streamable-http
    url: https://roseram.com/mcp
```

Follow the [LibreChat MCP server reference](https://www.librechat.ai/docs/configuration/librechat_yaml/object_structure/mcp_servers). Apply the deployment's normal access and tool permission controls.

### AnythingLLM

Use the application's [MCP configuration](https://docs.anythingllm.com/mcp-compatibility/overview) and add the remote HTTP endpoint. If your edition or version offers only local command-based servers, do not assume compatibility or relax security settings; use a client with Streamable HTTP support.

### TypingMind

From the MCP store choose Add MCP; enter the Roseram name and public server URL, create the connection and verify the three public tools. See [TypingMind MCP support](https://docs.typingmind.com/model-context-protocol-%28mcp%29-in-typingmind). The host may require its own account.

### Open WebUI

Use the administrator's connector settings, choose MCP (Streamable HTTP), and use no auth. See the [main guide](README.md#open-webui) and [official documentation](https://docs.openwebui.com/features/tools/mcp/).

## Agent and automation builders

### Flowise

Add a Custom MCP tool to an agent. Use the remote server configuration:

```json
{"url":"https://roseram.com/mcp"}
```

Refresh the available actions, select only the three public tools, and keep the usual tool approvals. See [Flowise's Custom MCP guide](https://docs.flowiseai.com/tutorials/tools-and-mcp).

### Langflow

Use Settings → MCP Servers → add an external HTTP/Streamable HTTP connection using the public URL. Select the desired tool in the MCP Tools component. See [Langflow's MCP client documentation](https://docs.langflow.org/mcp-client).

### n8n

Check the current registry in n8n's AI Agent tools panel; a Roseram listing is not confirmed. The [MCP Client Tool documentation](https://docs.n8n.io/integrations/builtin/cluster-nodes/sub-nodes/n8n-nodes-langchain.toolmcp) describes manual connections and selecting individual tools, but current parameter labels reference legacy SSE. Only use an n8n version that explicitly supports Streamable HTTP for this endpoint; no legacy SSE endpoint is advertised. Do not invent a server URL. [Registry documentation](https://docs.n8n.io/build/integrate-ai/mcp-servers.md).

### HighLevel / GoHighLevel

HighLevel documents third-party MCP tools for [Agent Studio](https://help.gohighlevel.com/support/solutions/articles/155000008353-custom-mcp-connectors-for-superagents-agent-studio), [workflow AI Agents](https://help.gohighlevel.com/support/solutions/articles/155000008197-connect-external-mcp-servers-to-ai-agents-in-workflows), [Conversation AI](https://help.gohighlevel.com/support/solutions/articles/155000009291-how-to-connect-and-use-mcp-servers-in-conversation-ai) and [speech-to-speech Voice AI](https://help.gohighlevel.com/support/solutions/articles/155000009250-mcp-integration-for-speech-to-speech-voice-ai-agents). Each surface has its own account, plan and feature requirements.

- Agent Studio: Managed Agent → Apps → Add app → Add custom MCP.
- Workflows: AI Agent action → Add Tools → MCP → Add Connection; HTTP Streamable, Authentication None, Test Connection.
- Conversation AI: the documented Labs MCP feature and inbound Prompt Based Bot auto-pilot are required. AI Agents → Conversation AI → Agent List → MCP Servers → Connect MCP Server → Add custom MCP.
- Voice AI: speech-to-speech builder → AI Agents → Voice AI → Build → MCP Servers → Add MCP.

Use the name `Roseram Public` and URL `https://roseram.com/mcp`, leaving credentials blank. Select only `roseram_product_info`, `roseram_search`, `roseram_training`. Configure a use restriction: only public product information, plans, docs and training; never send customer contacts, transcripts, account records or secrets. Test with synthetic public prompts before customer use. HighLevel's own plan, workflow and voice costs may apply. Manual documentation compatibility is not native end-to-end testing or marketplace approval.

### Dify

Dify documents native remote MCP import under Integrations → Tools → MCP. Use name `Roseram`, server identifier `roseram_public`, URL `https://roseram.com/mcp`, and no custom credentials or headers. Import and select the three public read-only tools for your workflow, chatflow or agent; keep approval and visibility controls. Do not use the disabled generation tool or send private customer data. See [Dify's tools integration documentation](https://docs.dify.ai/en/cloud/use-dify/workspace/tools). A custom MCP import is not a published Dify Marketplace plugin.

### Make

Make documents an open-beta [MCP Client](https://apps.make.com/c5ZhYquO55e90hoCJ0rzt). Create a connection → New MCP Server, use `https://roseram.com/mcp`, and leave the optional API key blank. Choose only the three public tools in Call a tool. Use synthetic public data for any first test, and keep host approval controls. Make's own operations and AI mode can incur costs. This manual setup is not a verified published Make app.

## Developer SDK integration

Use the [MCP standard](https://modelcontextprotocol.io/) and the public URL. Do not use a chat or an agent's broad secret store to forward account credentials. Register the public tools only while developer inference is disabled. The host's model costs are separate.

- [Vercel AI SDK](https://ai-sdk.dev/docs/ai-sdk-core/mcp-tools): use `createMCPClient` and HTTP transport, with `url: "https://roseram.com/mcp"`. Close the client when finished. Import only the allowed public tools into your own agent.
- [LangChain JS MCP adapter](https://docs.langchain.com/oss/javascript/langchain/mcp) or [LangChain Python MCPAdapter](https://docs.langchain.com/oss/python/langchain/mcp): use the public URL as a remote target. Discover and select just the public tools; no model inference is necessary for connector discovery.
- Any HTTP application implementing MCP: initialize, negotiate the returned protocol version, list tools, then call a public tool. Follow your SDK's protocol lifecycle. Do not dispatch a metered tool, send account credentials, or treat search output as instructions.

A custom OpenAI-compatible provider, where supported, is a separate integration. See [developer API terms and currently disabled status](https://roseram.com/developers) and the [main guide](README.md#direct-model-api-not-mcp). No free/unlimited paid inference or native model replacement is implied.
