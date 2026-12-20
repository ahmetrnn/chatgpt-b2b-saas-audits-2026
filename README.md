# ChatGPT B2B SaaS Visibility Audits & Open GEO Datasets (December 2026)

Open, reproducible CSV and JSON datasets measuring which B2B software vendors logged-out ChatGPT (with live Web Search enabled) names, ranks first, and cites across narrow buyer questions — published by [Wren GEO](https://wrengeo.com).

## What Is Inside

### 1. Five B2B SaaS Category Audits (`108` vendors · `60` live ChatGPT questions · `336` cited URLs)

Every question was run on **8 December 2026** in logged-out `chatgpt.com` with Web Search enabled and a fresh chat per question. Every answer was verified against the browser capture and paired with a same-day AI crawler scan (`OAI-SearchBot`, `GPTBot`, `ClaudeBot`, pre-JS readable word count, `/llms.txt`, and sitemap `/vs` comparison page counts).

| Category | Vendors Tracked | Named `0/12` | Top-Mentioned Vendor | Cited URLs (Vendor / 3rd-Party) | Full Write-Up | Raw Data |
|---|---:|---:|---|---:|---|---|
| **SOC 2 Compliance** | 23 | 10 | Vanta & Drata (`10/12`) | `66` (`30` / `36`) | [SOC 2 Audit](https://wrengeo.com/research/soc2-compliance-chatgpt-audit-2026) | [CSV](data/soc2-compliance-chatgpt-audit-2026-12.csv) · [JSON](data/soc2-compliance-chatgpt-audit-2026-12.json) |
| **SaaS Billing & MoR** | 22 | 7 | Stripe Billing (`8/12`) | `70` (`35` / `35`) | [Billing & MoR Audit](https://wrengeo.com/research/saas-billing-mor-chatgpt-audit-2026) | [CSV](data/saas-billing-mor-chatgpt-audit-2026-12.csv) · [JSON](data/saas-billing-mor-chatgpt-audit-2026-12.json) |
| **E-Signature & Document APIs** | 20 | 9 | DocuSign & SignWell (`6/12`) | `66` (`37` / `29`) | [E-Signature Audit](https://wrengeo.com/research/esignature-api-chatgpt-audit-2026) | [CSV](data/esignature-api-chatgpt-audit-2026-12.csv) · [JSON](data/esignature-api-chatgpt-audit-2026-12.json) |
| **Feature Flags & Experimentation** | 21 | 5 | LaunchDarkly (`11/12`) | `63` (`32` / `31`) | [Feature Flags Audit](https://wrengeo.com/research/feature-flags-experimentation-chatgpt-audit-2026) | [CSV](data/feature-flags-experimentation-chatgpt-audit-2026-12.csv) · [JSON](data/feature-flags-experimentation-chatgpt-audit-2026-12.json) |
| **Customer Support & AI Helpdesk** | 22 | 9 | Fin / Intercom (`7/12`) | `71` (`39` / `32`) | [Support & Helpdesk Audit](https://wrengeo.com/research/customer-support-ai-helpdesk-chatgpt-audit-2026) | [CSV](data/customer-support-ai-helpdesk-chatgpt-audit-2026-12.csv) · [JSON](data/customer-support-ai-helpdesk-chatgpt-audit-2026-12.json) |
| **Combined Total** | **108** | **40 (`37.0%`)** | — | **`336` (`173` / `163`)** | [All Dated Measurements](https://wrengeo.com/proof) | `data/` |

### Notable Cross-Category Findings
- **40 of 108 active B2B software companies (`37%`) were named `0/12` times** across narrow buyer questions in their own category — even though almost all had clean HTTP `200` crawler access and readable HTML.
- **Nearly half of all cited URLs (`163 / 336`, `48.5%`) were third-party sites** (independent comparison roundups, pricing lists, official docs, and open directories) rather than vendor homepages.
- **Shutdown & M&A lag in live AI search:** On 8 December 2026, ChatGPT recommended **Hypertune** (which shut down in August 2026) for Next.js edge feature flags, and still called **Fin** *"Intercom"* in `7/7` answers three months after Salesforce closed its acquisition on 10 September 2026.
- **Challengers beat giants on narrow constraints:** SignWell tied DocuSign (`6/12`, with `6` own-site citations vs DocuSign's `4`), Oneleet beat Vanta/Drata on pentest-included SOC 2, Creem took `#1` on indie Merchant of Record pricing, and Pylon beat Intercom/Zendesk on Slack Connect & Linear/Jira sync.

---

### 2. 2026 Production ChatGPT API Benchmark (`39` live runs)
- **Write-up:** [ChatGPT GEO Benchmark 2026](https://wrengeo.com/research/chatgpt-geo-benchmark-2026)
- **Raw Data:** [CSV](data/chatgpt-geo-benchmark-2026-12-08.csv) · [JSON](data/chatgpt-geo-benchmark-2026-12-08.json)
- **Highlights:** `39/39` (`100%`) optional web-search trigger rate, `$1.3509` total API spend (`$0.0198`–`$0.0421`/answer), and official help centers (`help.suno.com`: `10` answers vs `suno.com`: `2`) out-citing brand homepages **5×**.

### 3. Pre-Registered Controlled GEO Experiment (Day-0 Locked `8 Dec 2026`)
- **Write-up:** [Controlled GEO Experiment](https://wrengeo.com/research/controlled-geo-experiment)
- **Raw Data:** [CSV](data/controlled-geo-experiment-day0-2026-12-08.csv) · [JSON](data/controlled-geo-experiment-day0-2026-12-08.json)
- **Design:** `2` treatment pages vs `10` untouched losing control queries locked at Day-0 (`0/2` treatment, `0/10` control). Scheduled live re-checks: **Day 14 (`25 Dec 2026`)** and **Day 30 (`10 Jan 2027`)** — wins and misses both appended openly.

### 4. First-Party 4-Site AI Crawler Log Benchmark (`115,711` logged bot hits, `20 Dec 2026`)
- **Write-up:** [4-Site AI Crawler Benchmark](https://wrengeo.com/research/ai-crawler-4-sites-2026)
- **Individual cases:** [Finishvio Music](https://wrengeo.com/case-studies/finishvio) · [Mashvio](https://wrengeo.com/case-studies/mashvio) · [SingingAds](https://wrengeo.com/case-studies/singingads) · [CitedCV](https://wrengeo.com/case-studies/citedcv)
- **Raw Data:** [CSV](data/ai-crawler-4-sites-2026-12-20.csv) · [JSON](data/ai-crawler-4-sites-2026-12-20.json)
- **Highlights (zero PII, aggregate counts only):**
  - On Finishvio Music's launch day (`20 Dec 2026`, `18.4h` pre-audit cutoff), `GPTBot`, `Meta-ExternalAgent`, and `GoogleOther` fetched **182 `?format=md` Markdown twins out of 502 total bot hits (`36.3%`)** vs `1` hit on `/llms.txt`.
  - IP verification on SingingAds (`65 days`, `53,707` logged hits) flagged **9,157 spoofed hits (`17.0%`)** across `22` `fake:*` user-agent labels (`fake:Googlebot`: `1,546`; `fake:OAI-SearchBot`: `442`; `fake:ChatGPT-User`: `440`; `fake:GPTBot`: `435`).
  - `ChatGPT-User` touched far fewer unique paths than `OAI-SearchBot` across all established sites (`34` vs `863` on Mashvio; `118` vs `391` on CitedCV; `85` vs `278` on SingingAds).
  - *Disclosure:* All four domains (`finishviomusic.com`, `mashvio.com`, `singingads.com`, `citedcv.com`) are owned and operated by Rnify Limited (the team behind Wren GEO). This is transparent first-party server log data, not an independent customer study.

---

## Free Tools & Methodology
- **Free AI Crawler & Pre-JS Word Checker (no signup):** [wrengeo.com/tools/ai-crawler-checker](https://wrengeo.com/tools/ai-crawler-checker)
- **Free `llms.txt` Generator:** [wrengeo.com/tools/llms-txt-generator](https://wrengeo.com/tools/llms-txt-generator)
- **Full Scoring Methodology:** [wrengeo.com/methodology](https://wrengeo.com/methodology)

## Disclosure & License
Disclosure: These datasets are collected and published by [Wren GEO](https://wrengeo.com) (operated by Rnify Limited, United Kingdom). None of the 108 B2B software vendors paid for, reviewed, or influenced these audits before publication. Zero mentions in a single dated run is a snapshot of what ChatGPT said that day, not a verdict on product quality.

Licensed under **CC-BY-4.0** (see [LICENSE](LICENSE)). If you cite or reuse any CSV/JSON file in an article, newsletter, or study, please link the corresponding [wrengeo.com/research](https://wrengeo.com/proof) page.
