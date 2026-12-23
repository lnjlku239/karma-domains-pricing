# Karma Domains Pricing: Every Plan and Credit Pack Explained, Plus Which One Actually Fits How You Buy Domains

Karma.Domains is an aggregator and analytics tool for expired and auction domains — it pulls listings from dozens of marketplaces into one searchable database and checks each domain's Wayback Machine history for spam before you bid. It does not sell domains, and there is no free plan in the traditional sense, but the entry price is low: credit packs start at $14.99 one-time, and full access starts at $27.99 for 30 days. New accounts also get 5 free credits, and you can browse and sort the live domain list without signing up at all.

Here is the full pricing structure as listed on the official Karma Domains plans page. Every row below is priced in USD, and payment works by card or, for most plans, some cryptocurrencies:

| Plan | Price | Billing | What you get | Where to buy |
| --- | --- | --- | --- | --- |
| 99 credits | $14.99 | One-time | Unlocks 99 domain reports; credits never expire; no API | [get the 99-credit pack](https://karma.domains/?atp=RteEX5) |
| 200 credits | $19.99 | One-time | 200 report unlocks; credits never expire; no API | [get the 200-credit pack](https://karma.domains/?atp=RteEX5) |
| 400 credits | $27.99 | One-time | 400 reports or 100 custom tasks on your own domain lists; credits never expire; no API | [get the 400-credit pack](https://karma.domains/?atp=RteEX5) |
| Unlimited, monthly | $27.99 | 30 days | Every report unlocked, plus 400 credits for your own lists; no API or MCP | [start Unlimited monthly](https://karma.domains/?atp=RteEX5) |
| Unlimited, yearly | $279.90 | 12 months | Same access for a full year, plus 4,800 credits valid for the year (works out to about $23.32/month) | [start Unlimited yearly](https://karma.domains/?atp=RteEX5) |
| Pro, monthly | $57.99 | 30 days | Everything in Unlimited, plus 800 credits, a public REST API, an MCP server, webhooks, and report printing, sharing and notes | [start Pro monthly](https://karma.domains/?atp=RteEX5) |
| Pro, yearly | $579.90 | 12 months | Everything in Pro for a year with 9,600 credits (about $48.32/month) | [start Pro yearly](https://karma.domains/?atp=RteEX5) |

One number worth doing before you pick: monthly Unlimited for a year costs $335.88, while yearly Unlimited costs $279.90 — so paying yearly saves roughly 17% for the identical access. Same story on Pro: $695.88 monthly-billed versus $579.90 yearly.

## How the credit packs work

Credits are the right model if you check domains occasionally rather than camping on daily auctions. One credit opens one domain report, and credits bought in packs never expire — the $14.99 pack you buy today still works next year. The catch is that table data stays hidden until you spend a credit, so you can't browse a domain's full report for free and then decide. The 400-credit pack adds something the smaller packs don't: custom tasks, letting you upload your own domain list (up to 100 domains at that tier) and run it through the same analysis pipeline. That's genuinely useful if someone sends you a shortlist of candidate names and you want them scored in bulk.

If you're sizing a pack, the 99-credit option at $14.99 covers a few dozen shortlisted domains with room to spare, and it costs the same as one month of Unlimited — so if you'd realistically need more than one month, the subscription math flips quickly.

## Unlimited vs Pro: where the real dividing line is

Both subscriptions unlock every report in the database without spending credits, so for pure browsing they're identical. Pro adds three things, and you should only pay for them if you'll use at least one:

- **REST API and MCP server** (shared limit of 60 requests per minute). The MCP server is the interesting one — it connects Karma.Domains to AI assistants like Claude and Cursor, so you can search, shortlist and analyze domains in plain language from a chat window. Browser-based OAuth sign-in for Claude.ai and ChatGPT was added in September 2026, which removed most of the setup friction.
- **Webhooks**, which push filter matches and auction changes to Zapier, Make, n8n or any HTTPS URL. If you've saved a filter for "domains with DR 40+ ending in 24 hours under $200," this turns it into a live feed.
- **Report printing, sharing and notes** — full PDF reports, shareable report links valid 60 days for guests, and private notes up to 200 characters with up to 10 tags.

A practical note on subscription credits: the 400 or 800 credits that come with monthly plans last 30 days and don't roll over, while yearly plans grant 4,800 or 9,600 credits valid for the full year. Credits in one-off packs never expire; credits bundled with subscriptions do. Don't mix those two rules up when budgeting.

## What you're actually paying for

The pitch is scale plus history checking, and the current numbers back it up. As of late December 2026, the database holds over 21.8 million domains across 1,408 TLDs, with roughly 740,000 added in the last 24 hours and more than 112,000 auctions ending within a day. Sources include GoDaddy, Dynadot, NameJet, Sedo, DropCatch, Namecheap, NameSilo and NicSell, with live bids, prices and end times — Dynadot alone accounts for about a third of the listings.

The filtering is where this tool separates itself from a plain list. You get 90+ filters spanning Ahrefs (DR, UR), Majestic (Trust Flow, Citation Flow, topics), Moz (DA, Spam Score, backlink anchors), Semrush (Authority Score, traffic splits, EDU/GOV backlinks), SimilarWeb visits, Google index status, Keywords Everywhere traffic value, and a set of Wayback Machine filters covering content changes, languages, redirect shares and 403 errors. There's also AI natural-language search that turns a sentence like "German domains with DR over 30 and no gambling history" into an applied filter set.

The Karma Score itself is the vendor's own metric: a rating of how clean a domain's Wayback Machine "biography" is, flagging pharma, casino, adult, piracy, hacked redirects and doorway-page content, plus suspicious content-theme shifts and 3xx/4xx/5xx response patterns. It matters more than most people assume — on the current database, gambling and betting makes up 7.6% of categorized domains and adult content another 5.7%, and a domain with a spam-laden past can carry toxic backlinks into whatever project you point it at.

Smaller touches that earn the subscription for active bidders: saved filters with daily email digests, RSS feeds on Pro, and a reminder one hour before an auction you're tracking ends.

## Fine print to know before you pay

- **Karma.Domains doesn't sell domains.** Every report links to the platform where the name is listed — GoDaddy, DropCatch, a backorder service, whatever — and you bid or register there. Budget for the actual domain cost on top of the subscription.
- **Not every domain gets a history analysis.** The vendor prioritizes auction domains by price and bidding activity, and analyzes expired domains only if they have at least 2 years of Wayback Machine history and aren't blacklisted. A fresh registration with a thin archive may come back unanalyzed.
- **Refunds are strict.** Requests need to come fast after purchase with a specific reason showing the paid features materially failed, and approval is discretionary — treat a subscription as effectively non-refundable when deciding.
- **Support is email-only**, with replies usually inside 24 hours. The core team is small (development in Buenos Aires, support in Bali), and the interface ships in 12 languages.
- **Don't automate outside the official API.** Their terms allow the account to be frozen or deleted for unofficial scraping or bot activity — if you need programmatic access, that's exactly what the Pro plan's API is for.

## How it stacks up against the alternatives

Fair comparison, because the right answer isn't always this tool:

- **SpamZilla** is the closest rival, with its own spam score and a free plan, and paid access from $37/month — pricier than Unlimited. If you want a free tier with spam scoring before committing any money, SpamZilla's free plan is the reason to look there first.
- **ExpiredDomains.net** is free and covers pending-delete and expired lists across 669 TLDs. If you only check a handful of domains now and then and are willing to do your own Wayback Machine digging, it's genuinely hard to beat free. What it doesn't do is the automated spam analysis and history scoring — that work lands on you.
- **DomCop** runs $98/month on monthly billing for one seat, with no free trial, and suits teams that want paid metrics across the whole market rather than auction-focused hunting.

Karma.Domains sits in the middle on price and leans hardest on the history analysis. If Wayback checking before bidding is the core of your workflow, it's the strongest fit at this price point.

## So which plan should you buy?

Checking a few dozen shortlisted domains occasionally: the 99-credit pack at $14.99, once, with credits that never expire. Running daily auction sweeps or building sites at scale: Unlimited — yearly at $279.90 unless you genuinely want the flexibility to cancel. Scripting searches, feeding an AI assistant via MCP, or wiring alerts into Zapier: Pro, and yearly again if you're keeping it.

If you're unsure, the zero-cost route is real: sign up, claim your 5 free credits, and browse the live domain list without a card. That tells you whether the database covers your niches before you spend a dollar. When you're ready, the plans page is here: 👉 [Karma.Domains plans and pricing](https://karma.domains/?atp=RteEX5).
