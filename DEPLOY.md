# Deploying DPX Docs

The site is hosted on **Cloudflare Pages** (project `dpx-docs`) at **https://docs.untitledfinancial.com**.

## Normal deploys

Cloudflare Pages is connected to this repository. Every push to `main` builds and deploys the site automatically:

- Build command: `npm run build`
- Output directory: `dist`

Pushes to other branches get a preview URL on `dpx-docs-git.pages.dev`.

## Deploying by hand (rarely needed)

```bash
npm run deploy        # build, then upload dist/ to Cloudflare Pages
npm run deploy:quick  # upload an existing dist/ without rebuilding
```

Both need Wrangler signed in to the Untitled Financial Cloudflare account.

## What's deployed (all pages)

| Path | Content |
|---|---|
| `/` | Hero landing page |
| `/beta` | Beta access and waitlist |
| `/agent-quickstart` | 5-step settlement loop + sandbox |
| `/running` | How to start oracles |
| `/fees` | Fee structure |
| `/financial-model` | Financial model |
| `/api/stability-oracle` | Stability Oracle API reference |
| `/api/esg-oracle` | ESG Oracle API reference |
| `/integrations/mcp` | Claude Desktop / MCP |
| `/integrations/gpt-actions` | ChatGPT Custom GPT |
| `/integrations/langchain` | LangChain Python tools |
| `/integrations/n8n` | n8n workflows |
| `/protocol/stability-oracle` | Oracle v6.0 architecture |
| `/protocol/esg-oracle` | ESG oracle + redistribution |
| `/protocol/contracts` | Smart contracts |
| `/llms.txt` | LLM navigation index |
| `/llms-full.txt` | Full compiled docs |
| `/openapi.json` | OpenAPI 3.0 schema |
| `/.well-known/ai-plugin.json` | Agent plugin manifest |
| `/sitemap-index.xml` | Sitemap |
| `/robots.txt` | Crawler permissions |
