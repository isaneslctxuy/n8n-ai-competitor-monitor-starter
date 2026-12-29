# n8n AI Competitor, Pricing & Lead Monitor (Free Starter)

Free, open-source starter kit to self-host **n8n** and run an automated **Multi-RSS to AI Executive Briefing** workflow in 2 minutes.

Need the **full 5-workflow production suite** (Competitor Pricing Table Diff Monitor, Automated Docs-to-RAG Qdrant Sync, Hacker News High-Intent Buyer Lead Radar, GitHub Competitor Pain-Point Miner + RSS Briefing)?

> **Get the Complete 5-Workflow Pack ($24 one-time — use code `KIT30` for 30% off):**  
> https://www.creem.io/product/prod_6SAjpp47lfqtyK1fWEiOML

---

## What's Free in This Repo
- `workflow_rss_ai_briefing_lite.json` — Ready-to-import n8n workflow that fetches RSS feeds daily, deduplicates unseen stories, and drafts an AI executive briefing + social hooks.
- `docker-compose.n8n-starter.yml` & `.env.example` — 1-command self-hosted n8n Docker starter.

## Powered By Ultra-Low-Cost Web Extraction (Apify Store)
Our Competitor Pricing Monitor and Docs-to-RAG Sync workflows run on our lightweight HTTP + Cheerio Apify Actor (~$0.002/page — 10× cheaper than headless Playwright):
- **Apify Store Actor:** https://apify.com/crismonstudio/ai-web-markdown-table-extractor

## Full 5-Workflow Pro Pack ($24 One-Time, Zero Subscriptions)
| # | Workflow | What It Automates |
|---|---|---|
| **01** | Competitor Pricing Table Change Monitor | Extracts structured JSON pricing tables every 12h, SHA-256 diffs, LLM summarizes changes, alerts Slack/Discord |
| **02** | Docs-to-RAG Incremental Vector Sync | Crawls docs into token-bounded RAG chunks, embeds only changed chunks, upserts to Qdrant |
| **03** | HN High-Intent Buyer Lead Radar | Monitors Hacker News Algolia API, scores buyer intent 1–10 in strict JSON, drafts non-spammy replies |
| **04** | Competitor GitHub Pain-Point Miner | Mines high-comment competitor GitHub issues weekly into product wedge opportunities |
| **05** | Multi-RSS AI Executive Briefing | Daily deduplicated executive briefing + LinkedIn/X post angles |

👉 **[Download All 5 Importable n8n JSONs ($24 — 30% off with `KIT30`)](https://www.creem.io/product/prod_6SAjpp47lfqtyK1fWEiOML)**

---

### More Indie Developer Kits by Crismon Studio
- **SoloDev Multi-Currency Finance & Invoice OS ($19 — Excel + Google Sheets, 9 currencies + live FX script):** https://www.creem.io/product/prod_2ZTouEic2OYClU9JXQqr2w
- **LocalKit — 12 Free Offline Browser Privacy Tools:** https://localkit-cpg.pages.dev
