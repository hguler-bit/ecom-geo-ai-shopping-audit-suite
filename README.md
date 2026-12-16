<div align="center">

<img src="assets/banner.svg" alt="E-Commerce GEO & AI Shopping Audit Suite" width="100%">

# E-Commerce GEO & AI Shopping Audit Suite

**Find out why AI shopping answers skip your store, fix the pages, and hand your client the report.**

Three agent skills for Claude Code, Cursor, Codex CLI and OpenClaw. $15, one-time.

### [Get it on Agensi →](https://agensi.io/skills/e-commerce-geo-ai-shopping-audit-suite)

</div>

> This is the public showcase. The skills and source code are delivered through Agensi and are not in this repository.

---

## What's inside

| | Skill | You get |
|---|---|---|
| 🔍 | **Visibility Auditor** | 0-100 score across AI crawler access, product data, facts, buyer intent and trust, with a ranked fix list |
| ✍️ | **Product Page Rewriter** | Citation-ready copy, spec table, buyer FAQ, valid Product JSON-LD, llms.txt entry. No invented specs |
| 💼 | **Agency Proposal Builder** | Client report, 30-day roadmap, three-tier proposal with editable pricing and scenarios |

## Real output

Actual run on a test store (fictional, three pages):

**AI Shopping Visibility Score: 33 / 100, Weak**

```text
Crawler access      ████████░░░░░░░░░░░░    8.0  / 20
Product data        ███████████░░░░░░░░░   14.25 / 25
Fact density        ████████░░░░░░░░░░░░   10.0  / 25
Buyer intent        ░░░░░░░░░░░░░░░░░░░░    0.2  / 15
Brand and trust     █░░░░░░░░░░░░░░░░░░░    0.5  / 15
```

| Severity | Finding | Where | Points |
|---|---|---|---:|
| CRITICAL | ChatGPT search bot (OAI-SearchBot) is blocked | `robots.txt:13` | 4 |
| CRITICAL | PerplexityBot is blocked | `robots.txt:13` | 3 |
| CRITICAL | Price has no currency in product data | `products/standing-desk-pro.html:10` | 1.25 |
| HIGH | No spec table on a product page | `products/ergonomic-office-chair.html` | 2.08 |
| HIGH | No shipping details in product data | `products/ergonomic-office-chair.html:10` | 1.25 |
| HIGH | No return policy in product data | `products/ergonomic-office-chair.html:10` | 1.25 |

The first two findings are **one line** in `robots.txt`. They are easy to miss and quick to fix.

## Who it's for

- **Store owners** on Shopify or WooCommerce who want their products in AI answers
- **Agencies and freelancers** who want to sell GEO as a service: one audit becomes a report and a proposal
- **Marketers and content teams** who need product copy with facts instead of filler

## What it does not do

It reads store files you give it. It does not crawl live sites, and it does not promise citations, rankings or sales.

## Try before you buy

The free little sibling checks a single product page for AI-sounding copy and broken structured data:

**[Product Listing AI-Smell & Schema Checker (free) →](https://github.com/hguler-bit/ecom-ai-smell-schema-checker)**

---

<div align="center">

### [Get the full suite for $15 →](https://agensi.io/skills/e-commerce-geo-ai-shopping-audit-suite)

</div>
