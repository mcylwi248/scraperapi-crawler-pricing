# ScraperAPI Crawler: How to Scrape Any Website at Scale Without Managing Proxies Yourself — Full Plan Breakdown, Pricing Math, Use Cases, and Honest Verdict

There's a specific moment every developer hits when building a web scraper. Everything works fine locally. You get the data you need, the script runs clean, you feel good about it. Then you push it to production, let it run overnight, and wake up to a dashboard full of 403s, CAPTCHAs, and rate limit errors.

That moment is basically the origin story for every web scraping API on the market. And ScraperAPI is one of the most widely used solutions for handling exactly that problem — proxy rotation, CAPTCHA bypass, JavaScript rendering, retry logic — so you can focus on what to do with the data rather than fighting the infrastructure to get it.

If you've been searching around for a reliable **scraperapi crawler** setup, or trying to figure out whether ScraperAPI's Crawler feature is actually worth using over rolling your own solution, this article walks through everything: what the Crawler does, who it's built for, how the credit system really works (the part most reviews gloss over), and a full breakdown of every available plan.

---

## **What Is ScraperAPI, Actually?**

ScraperAPI is a web scraping API that's been around since 2018. The core pitch is simple: you send it a URL, it rotates through a pool of 40 million IPs across 50+ countries, handles CAPTCHAs, renders JavaScript if needed, and returns the HTML. You only get charged when a request succeeds.

Over 10,000 brands use it, including Deloitte, Sony, and Alibaba. The platform processes around 36 billion API requests per month. It's a large-scale infrastructure play, not a toy.

But the product has evolved significantly. The original scraping API has been joined by structured data endpoints (pre-parsed JSON for Amazon, Google, Walmart, and more), an async service for sending millions of requests in bulk, a DataPipeline feature for scheduled no-code scraping, and — the feature this article focuses on — the **ScraperAPI Crawler**, which launched as a stable general-availability product in early 2026.

---

## **The ScraperAPI Crawler v2.0: What It Actually Does**

Here's the thing about most web scraping workflows: the data you want isn't on one page. It's spread across hundreds. A product catalog spans dozens of paginated search results. A real estate listing site links from a search page to individual property pages. A competitor's pricing documentation lives across multiple nested sections.

That's where a crawler comes in. Instead of scraping individual URLs one by one, you hand the Crawler a seed URL and let it discover and scrape linked pages automatically based on your rules.

**ScraperAPI Crawler v2.0** (launched January 2026, moved to general availability April 2026) handles the full pipeline:

- **Automatic page discovery**: Starts from a single seed URL, finds linked pages, and scrapes them according to your configuration.
- **Duplicate detection**: Skips URLs it has already visited, so you don't end up in infinite loops or burning credits on the same page twice.
- **Graceful failure handling**: Failed requests don't cost credits. The job summary tells you exactly what failed and why.
- **Budget and depth controls**: Set a credit budget and a link depth limit, and the Crawler stops automatically when either is hit.
- **Real-time results streaming**: Page results are sent to your webhook as they're processed, not just bundled at the end.
- **Full job summary**: When the crawl finishes, you get a complete summary report.
- **Flexible scheduling**: Run a crawl once, or schedule it to repeat hourly, daily, weekly, or monthly.

The Crawler is ideal for use cases where data spans multiple linked pages — product listings, paginated search results, real estate catalogs, documentation sites, job boards, competitor price monitoring across multiple SKUs.

> **Free vs. Paid Plan Crawler Differences:**
> Free plan users are capped at link depth 1 (seed URL plus direct links only), and recurring scheduling is not available. Paid plans get unlimited link depth and full scheduling access.

👉 [Start Your Free 7-Day Crawler Trial](https://www.scraperapi.com/?fp_ref=coupons)

---

## **How the ScraperAPI Crawler Fits Into the Broader Product Suite**

Before diving into pricing, it helps to understand how the Crawler fits alongside ScraperAPI's other tools — because they're not interchangeable.

| Feature | Best For |
| --- | --- |
| **Scraping API** | Single-page targeted extraction; full request customization |
| **Async Scraper Service** | Sending millions of URLs in bulk asynchronously |
| **ScraperAPI Crawler v2.0** | Multi-page linked crawls; automatic page discovery |
| **DataPipeline** | Scheduled no-code scraping with no infrastructure |
| **Structured Data Endpoints** | Pre-parsed JSON from Amazon, Google, Walmart, eBay, Redfin |

If you need to scrape one URL at a time with precise control over headers, sessions, and retries — use the Scraping API directly. If you need to crawl an entire site or extract data from dozens of linked pages automatically — that's where the Crawler is the right tool.

---

## **The Credit System: Read This Before You Subscribe**

This is the most important section in any ScraperAPI review, and also the one most articles skip.

ScraperAPI bills on a credit system. The marketed plan numbers — 100,000 credits on Hobby, 1,000,000 on Startup — sound generous. The reality is more complicated, because credits aren't 1:1 with pages.

**Domain-based multipliers apply automatically:**

| Domain Type | Credits per Request | Examples |
| --- | --- | --- |
| Standard websites | 1 | News sites, blogs, simple HTML |
| E-commerce | 5 | Amazon, eBay, Walmart |
| Search engines (SERP) | 25 | Google, Bing |
| Social media | 30 | LinkedIn |

**Feature flag multipliers add on top:**

| Feature | Extra Credits |
| --- | --- |
| JavaScript rendering (`render=true`) | +10 |
| Screenshot (`screenshot=true`) | +10 |
| Premium proxy (`premium=true`) | +10 |
| Ultra-premium proxy | +30 |
| Premium + JS rendering combined | +25 (not +20 — non-linear) |
| Ultra-premium + JS rendering combined | +75 (not +40 — non-linear) |

**The key gotcha:** combining features costs more than the sum of individual costs. Ultra-premium (+30) plus JS rendering (+10) should logically cost +40 extra credits. ScraperAPI actually charges +75. This non-linear stacking is documented, but it's buried — and it's the primary reason users report credits disappearing faster than expected.

**What does that mean for the Hobby plan ($49/month, 100,000 credits)?**

| Scenario | Credits/Request | Actual Requests |
| --- | --- | --- |
| Standard page | 1 | 100,000 |
| E-commerce (Amazon) | 5 | 20,000 |
| Google SERP | 25 | 4,000 |
| Ultra-premium + JS rendering | 75 | 1,333 |

A $49/month plan can mean 100,000 requests or 1,333 — depending entirely on what you're scraping and which features you enable. Know your use case before choosing a plan.

Also worth noting: **credits do not roll over.** Unused credits expire at the end of each billing cycle. And **Pay-As-You-Go top-ups are only available on the Scaling plan ($475/month) and above** — users on Hobby, Startup, or Business who exhaust their credits mid-cycle are cut off until the next billing period.

---

## **Full ScraperAPI Plans Comparison Table**

Here's every current plan, with pricing for both monthly and annual billing:

| Plan | Monthly Price | Annual (per mo) | API Credits | Concurrent Threads | Geotargeting |
| --- | --- | --- | --- | --- | --- |
| **Free** | $0 | — | 1,000/month | 5 | No |
| **Hobby** | $49 | $44 | 100,000 | 20 | US & EU only |
| **Startup** | $149 | $134 | 1,000,000 | 50 | US & EU only |
| **Business** | $299 | $269 | 3,000,000 | 100 | 50+ countries |
| **Scaling** | $475 | $427 | 5,000,000 | 200 | 50+ countries |
| **Enterprise** | Custom | Custom | 5,000,000+ | 200+ | Full |
| Plan | Purchase Link |  |  |  |  |
| --- | --- |  |  |  |  |
| **Free** (7-day trial with 5,000 credits) | [Get Free Trial](https://www.scraperapi.com/?fp_ref=coupons) |  |  |  |  |
| **Hobby** | [Start Hobby Plan](https://www.scraperapi.com/?fp_ref=coupons#pricing) |  |  |  |  |
| **Startup** | [Start Startup Plan](https://www.scraperapi.com/?fp_ref=coupons#pricing) |  |  |  |  |
| **Business** | [Start Business Plan](https://www.scraperapi.com/?fp_ref=coupons#pricing) |  |  |  |  |
| **Scaling** | [Start Scaling Plan](https://www.scraperapi.com/?fp_ref=coupons#pricing) |  |  |  |  |
| **Enterprise** | [Contact for Enterprise](https://www.scraperapi.com/?fp_ref=coupons#pricing) |  |  |  |  |

**Key plan differences to know:**

- **Free plan**: Great for testing. 1,000 credits per month, plus a 7-day trial with 5,000 credits. No credit card required. Crawler link depth capped at 1, no scheduling.
- **Hobby**: Entry point for real projects. Geotargeting limited to US and EU. 20 concurrent threads.
- **Startup**: Significant credit jump. Still US/EU geotargeting only.
- **Business**: Country-level geotargeting across 50+ countries unlocks here. Doubles concurrent threads to 100.
- **Scaling**: Pay-As-You-Go top-ups become available. 200 concurrent threads.
- **Enterprise**: Custom pricing, dedicated support, custom SLAs.

---

## **Where ScraperAPI Crawler Performs Best (And Where It Struggles)**

Based on independent benchmark data from Scrapeway, ScraperAPI has an overall success rate around 62-63% — slightly above the industry average. But that average hides a wide range of performance by target site.

**Sites where ScraperAPI is genuinely excellent:**

- **Zillow**: 100% success rate in testing. Ideal for real estate data collection.
- **Amazon**: 98% success rate. The Structured Data endpoint returns parsed JSON with 18+ fields.
- **Etsy**: 99% success rate.
- **Walmart**: 93% success rate.
- **Google SERP**: Strong, though at 25 credits per request, costs stack fast.

**Sites where ScraperAPI struggles:**

- **Instagram**: 0% success rate in independent testing.
- **Twitter/X**: 0% success rate.
- **Booking.com**: 0% success rate.
- **Realtor.com**: 12% success rate.

If your scraping target falls into the first category, ScraperAPI is a solid choice. If you're targeting social platforms or travel booking sites, you'll need a different solution.

One additional note: ScraperAPI applies a 10-minute forced cache on difficult targets. If you're scraping time-sensitive data like live pricing or inventory levels, results may be up to 10 minutes stale.

---

## **Real Use Cases for the ScraperAPI Crawler**

Let's be concrete about where the scraperapi crawler actually shines in practice.

**1. E-commerce price monitoring across product catalogs**

You have a list of competitor product category pages. Each one has 50–200 products, with pagination. You configure the Crawler with the category page URLs as seeds, set link depth to follow product links, and let it run. Every product page result gets streamed to your webhook in real time. Schedule it daily. Done.

**2. Real estate listing aggregation**

Real estate platforms like Zillow (100% success rate on ScraperAPI) have search results that link to individual property pages. The Crawler handles the two-level structure automatically: search page → individual listings. No need to manually manage URL queues.

**3. Competitor documentation scraping for AI/RAG systems**

You want to ingest a competitor's full documentation site into your RAG pipeline. The Crawler starts at the root URL, discovers all linked documentation pages, and scrapes them into a webhook-delivered dataset. Depth controls ensure it doesn't crawl beyond the docs section.

**4. Job board monitoring**

Job posting aggregation requires crawling pagination pages and then individual job detail pages. The Crawler's duplicate detection prevents re-crawling the same listing twice even across scheduling cycles.

**5. SERP tracking at scale**

Using the Structured Data endpoints for Google, you can track keyword rankings, featured snippets, and People Also Ask results over time. At 25 credits per SERP request, this is one of the more expensive use cases — but the data quality is solid.

---

## **Setting Up Your First ScraperAPI Crawler Job**

Getting started is genuinely fast. Here's the basic API structure for a Crawler job:

python
import requests

payload = {
    "apiKey": "YOUR_API_KEY",
    "url": "https://example.com",
    "link_depth": 3,
    "webhook_url": "https://your-server.com/webhook",
    "max_credits": 5000
}

response = requests.post(
    "https://async.scraperapi.com/crawler",
    json=payload
)

print(response.json())
