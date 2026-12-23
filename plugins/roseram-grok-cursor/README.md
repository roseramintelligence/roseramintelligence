# Roseram Public

Find public Roseram plans, documentation, and training in an agent session. Configuration-only plugin with no hooks, executable scripts, login, telemetry or credentials.

The client connects to https://roseram.com/mcp over Streamable HTTP, and tool input is sent to Roseram when called. The public integration supports roseram_product_info, roseram_search and roseram_training. The server also advertises a separately metered roseram_generate tool; the developer API is disabled. Do not enable or select generation, and never provide sensitive inputs or credentials. The plugin's skill is usage guidance, not an enforcement boundary; use host tool permissions to allow only the public tools.

## Local preview

Follow the current Grok Build plugin guide at https://docs.grok.com/build/agents-window/plugins. In the editor, the documented local plugin directory is ~/.cursor/plugins/local; place the extracted plugin folder there and reload. For the terminal UI, use grok --plugin-dir <path> to load the folder, or the documented ~/.grok/plugins location; respect trust prompts and workspace policies. Do not modify the global permission settings or auto-approve all tools. In the MCP settings, enable only the public tool names and verify the server URL.

For an initial smoke test, list tools and inspect the product information or training catalog; no Roseram login is required. Search public material using a non-sensitive query such as "Roseram plans". Disable the plugin and remove the server to disconnect.

This is not a paid routing integration or replacement for the host model. The platform's model subscription or usage limits may apply.

[Privacy](https://roseram.com/privacy) · [Terms](https://roseram.com/terms) · [Plans](https://roseram.com/plans) · Support: support@roseram.com

Repository-hosted configuration preview only. Official Grok CLI 2.0.25 manifest validation passed and isolated CLI discovery identified one skill and one MCP server, with no hooks. Full installation stopped at the normal plugin trust prompt; in-app execution, publisher authorization, open-source licensing and official marketplace review are still pending.
