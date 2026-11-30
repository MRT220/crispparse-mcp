---
name: crispparse
description: Deterministic web-to-Markdown, JSON-LD, multi-URL fusion, and C2PA v2.4 provenance extraction via CrispParse MCP or REST API. Use when fetching webpages, docs, or structured web data for LLM context.
license: MIT
---

# CrispParse Web Extraction Skill

1. **Auth:** Use `CRISPPARSE_API_KEY` (`Bearer cpm_...`), claim 50 free trial credits via MCP, or pay per request via x402 v2 Base Mainnet USDC (`$0.00165`/credit).
2. **Fast Markdown (1 credit):** `POST https://api.crispparse.com/v1/extract/fast` with `{"url": "<target>", "mode": "markdown"}`.
3. **Structured JSON-LD / C2PA (2-4 credits):** `POST https://api.crispparse.com/v1/extract` with `{"url": "<target>", "mode": "json"}`.
4. **Instant Prefix Reader:** `GET https://api.crispparse.com/r/<target_url>`.
