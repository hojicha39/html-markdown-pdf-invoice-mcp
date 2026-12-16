# HTML & Markdown to Print-Ready PDF, Invoice & Report MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-hojicha39-html-markdown-pdf-invoice-mcp-0af311e2/badge.svg)](https://www.tensorblock.co/mcp/servers/github-hojicha39-html-markdown-pdf-invoice-mcp-0af311e2)

Deterministic hosted MCP server for AI agents to convert HTML, GitHub-Flavored Markdown, structured Invoice JSON, or Executive Report JSON into print-ready PDFs (Chromium/Playwright, SSRF-hardened) with signed download URLs and Page-1 JPEG previews.

- **Hosted Streamable HTTP MCP (tokenless `initialize` & `tools/list`):** `https://alpery-mcp-gateway.hojicha39.workers.dev/mcp/pdf-generator`
- **Direct Apify MCP:** `https://mcp.apify.com/?tools=alpery/html-markdown-pdf-invoice-mcp`
- **Apify Store:** https://apify.com/alpery/html-markdown-pdf-invoice-mcp
- **Docs & Live Page:** https://hojicha39.github.io/html-markdown-pdf-invoice-mcp/
- **OpenAPI 3.1 REST Spec:** https://alpery-mcp-gateway.hojicha39.workers.dev/openapi.json

## Quick MCP Client Config

```json
{
  "mcpServers": {
    "html-markdown-pdf-invoice-mcp": {
      "url": "https://alpery-mcp-gateway.hojicha39.workers.dev/mcp/pdf-generator",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```
