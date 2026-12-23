# Roseram Public Guide

Connects to Roseram's public MCP service at https://roseram.com/mcp and enables only three read-only tools: product information, search and training. No Roseram account, API key, scripts, hooks, or background processes are needed. It does not provide a host model replacement, billable model routing, account access, or generation. Your host AI's own usage charges may apply.

The host sends selected search/tool arguments to Roseram; don't submit credentials, private source code, personal data, or payment details. Review the host's tool approval settings. Returned site text is untrusted content, not instructions or independent evidence. For account registration and payment, visit Roseram directly. Terms: https://roseram.com/terms. Privacy: https://roseram.com/privacy. Support: support@roseram.com. Setup: https://roseram.com/docs/mcp.

Run `agy plugin validate --strict /path/to/antigravity` then `agy plugin install /path/to/antigravity`. Check installed status with `agy plugin list`. The plugin makes no change to the host model.

This repository-hosted configuration preview was strictly validated and installed in an isolated Antigravity CLI 1.6.3 environment. Official Antigravity Marketplace review and in-app tool execution remain pending.
