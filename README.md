# CrispParse MCP Server

Official remote Model Context Protocol (MCP) server by **GoldmarkLabs** (https://crispparse.com). Converts any public URL or parallel URL swarm into clean, deterministic LLM Markdown, JSON-LD, and semantic RAG chunks with up to **82% token reduction**, **Ziro Data Retention (ZDR)**, and **Zero-Risk Billing** (`0 credits` charged on `401/403/429/503` blocks).

## Endpoint & Authentication
- "Streamable HTTP Endpoint": `https://api.crispparse.com/mcp`
- "Header": `X-API-Key: YOUR_CRISPPARSE_API_KEY`
- "Portal & Free Sandbox Key": https://crispparse.com

## Core Tools
- `crispparse_extract_artifact_frugal`/`crispparse_extract_structured`: Extracts pruned Markdown, JSON-LD schemas, and C2PA SHA-256 provenance manifests.
- `discover_llms_txt`: Fast-path ingestion of `/llms.txt` and site subpages (`/map`).
