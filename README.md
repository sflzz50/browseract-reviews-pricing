# BrowserAct Reviews: What Real Users and Independent Tests Say, What It Costs From $0 to $400, and Who Should Skip It

BrowserAct reviews point to a fairly consistent conclusion: it's a legitimate no-code AI scraping tool that works well for non-developers, and the complaints that keep coming back are credit burn and speed on big jobs. The numbers back that up: 4.5/5 on G2 (13 reviews), 4.4/5 on AppSumo (57 buyers), and 4.0/5 on Trustpilot (only 4 reviews). BrowserAct itself is a no-code web scraping and browser automation platform — you describe what you want in plain English, an AI agent builds a reusable Bot, and you pay in credits that also cover proxies and CAPTCHA handling.

If you're here to decide whether to buy, the short version:

> **Most people should start on Basic at $29/month ($23/month if billed yearly).** The free plan gives you 200 credits and 2 free Bot builds with no card, and eligible new accounts get a 7-day trial of a paid plan. One thing to know before you pay anything: subscription payments are non-refundable, so test first, commit second. 👉 [Check Basic's current price and the 20% yearly discount](https://www.browseract.com/pricing?fpr=li-b77c3d)

## The ratings are decent, but every sample is tiny

Treat these scores as directionally useful, not statistically solid.

- **G2: 4.5/5 from 13 reviews.** Every reviewer is a small business (50 or fewer employees), and the reviews cluster in June–July 2026. BrowserAct's own pricing page shows a 4.6 G2 badge, slightly ahead of the 4.5 G2 itself lists. Also worth knowing: G2's AI-generated FAQ for this product describes it as "customizable gaming PCs," which is flatly wrong, so ignore the AI summaries on that page.
- **AppSumo: 4.4/5 from 57 buyers.** This is the largest and most detailed sample, including long-form verified-purchaser reviews.
- **Trustpilot: 4.0/5 from 4 reviews**, only one in the past 12 months, and the profile notes no recent history of asking for reviews. Four reviews tell you almost nothing. Read them for color, not for a score.

One background fact that surprised me: the Trustpilot profile lists the company's contact location as China. That doesn't affect the product, but it's the kind of thing some buyers check.

## What users keep praising

The same points show up across all three platforms, from people who are clearly not developers:

- **Plain-English scraping actually works.** An AppSumo verified purchaser described typing requests like "scrape all the product names from this page" and getting usable output, after failing at CSS selectors with other tools.
- **It gets past protection.** That same reviewer said BrowserAct handled most standard Cloudflare checks that trip up other scrapers. The feature list covers reCAPTCHA, Turnstile and DataDome automatically, plus built-in residential proxies and 30+ attribute fingerprint consistency.
- **Tricky logins.** A Trustpilot reviewer said it handled a login flow where the password field only appears after clicking "login," without being told about it in advance.
- **Integrations and output.** n8n, Make, Zapier, Google Sheets, Airtable, CSV/JSON, REST API, webhooks and MCP servers all work as advertised, per multiple reviews.
- **Support responds.** Live chat and Discord got quick, engaged replies, including a detailed public response from founder Claire to a critical AppSumo review.

## The complaints that show up more than once

- **Credits burn fast.** Heavy users consistently flag this. Builds are the expensive part: a simple Bot costs 300–500 credits to build, then only 10–20 per run; complex ones run 800–1,500 to build and 20–30 per run. Lots of different sites means lots of builds.
- **Bulk scraping is slow.** The AppSumo reviewer noticed it on thousand-page jobs; the founder acknowledged it publicly and said parallel processing optimization was in the works.
- **Login-required pages take fiddling.** A G2 reviewer (a CEO) called the scraping setup for login pages cumbersome.
- **Price.** Another G2 reviewer named price as the main drawback. Whether that's fair depends on your usage — see the cost math below.
- **Scheduling was a 2025 gap that's now closed.** Late-2025 reviewers had to chain n8n just to schedule runs, and the founder promised native scheduling "in the next few months." By November 2026 the feature list includes on-demand and scheduled runs plus monitoring with email alerts, so this complaint appears addressed. A February 2026 Trustpilot user still wished for more workflow features, for what it's worth.

## Plans and pricing: the full list

Prices below are from BrowserAct's official pricing page, cross-checked twice in late 2026. Everything is billed in USD. (One warning: a third-party review site quotes Basic at $16/month, and G2's listing shows $16 too. Both conflict with the official $29. Go by the official page.)

| Plan | Monthly | Yearly (20% off) | Credits and limits | Link |
| --- | --- | --- | --- | --- |
| Free | $0 | $0 | 200 credits on signup, 2 free Bot builds, 2 concurrent tasks, 5 local browsers | [Start free](https://browseract.com?fpr=li-b77c3d) |
| Basic | $29 | $23/mo ($276/yr) | 20,000 credits/mo, 10 concurrent tasks, 5 static proxies, 10 local browsers, unlimited MCP servers | [Get Basic](https://www.browseract.com/pricing?fpr=li-b77c3d) |
| Essential | $70 | $56/mo ($672/yr) | 50,000 credits, 20 concurrent, 25 static proxies, 50 local browsers | [Get Essential](https://www.browseract.com/pricing?fpr=li-b77c3d) |
| Advanced | $120 | $96/mo ($1,152/yr) | 100,000 credits, 40 concurrent, 50 static proxies, 100 local browsers | [Get Advanced](https://www.browseract.com/pricing?fpr=li-b77c3d) |
| Premium | $200 | listed on dashboard | see pricing page | [View Premium](https://www.browseract.com/pricing?fpr=li-b77c3d) |
| Ultra | $400 | listed on dashboard | 500,000 credits/mo | [View Ultra](https://www.browseract.com/pricing?fpr=li-b77c3d) |

The dashboard also lists Premium and Ultra for users above Advanced; those two tiers' full terms aren't published in the sources I checked, so verify on the pricing page. Prices can change and promotions have expiry dates, so treat the checkout page as final.

Three billing rules worth knowing before you click buy:

- **Credits don't roll over.** They reset each billing month and unused credits expire. Credit Packs you can buy as a subscriber also expire at the next monthly reset — a pack bought on the 14th with a reset on the 15th lasts one day.
- **No refunds.** Official docs state that all subscription payments and credit pack purchases are non-refundable. The 7-day free trial of a paid plan for eligible new users is effectively your refund policy. 👉 [See the plans and start with the 7-day trial](https://www.browseract.com/pricing?fpr=li-b77c3d)
- **Cancel anytime** and you keep access until the end of the current cycle, then drop to the free tier.

## The credit math, and the costs most reviews skip

The headline credit price is only part of the bill. Here's how it adds up.

A simple Bot (say, a daily price check on one site) uses about 300–600 credits a month in runs. Basic's 20,000 monthly credits therefore cover roughly 30–60 such daily Bots, before build costs. BrowserAct's own example: a headphone price-tracker Bot cost 320 credits to build, then 20 credits per run, about 6% of the build. That ratio is the good news.

The fine print:

- **Rotating residential traffic costs 5,000 credits per GB**, which works out to $4.00–$7.25 per GB depending on plan (lower with annual billing).
- **A US static IP is a flat 4,000 credits per month** (roughly $3.20–$5.80 by plan), and its traffic is unmetered. Long-running agents on a static IP are the cheap way to go.
- **Each extra local browser is 100 credits per month.** There's no browser-hour fee in the cloud.
- **Cloud runtime and the built-in dynamic proxy are currently free for a limited time.** Read that as a temporary subsidy, not a permanent feature; your effective cost per run can rise when it ends.

For scale: a 4-page cloud Bot run cost about $0.01 in credits on Basic, and a 10-minute local session at 0.2 GB of rotating traffic per hour works out to about $0.24. Small jobs are genuinely cheap. Big proxy-hungry jobs are not.

Here's the per-GB comparison for residential traffic from published prices:

| Service | Residential traffic price |
| --- | --- |
| Decodo | $2–4/GB |
| BrowserAct | $4.00–$7.25/GB |
| Browser Use | $5/GB |
| Anchor | $8/GB |
| Browserbase | $10–12/GB |

BrowserAct sits mid-pack per GB. The gap shows at volume: in one modeled scenario with 25 agents on rotating residential IPs and 880 GB of monthly traffic, BrowserAct's traffic alone cost $3,520–$6,380, or $1,760–$3,520 if you supply your own proxy. Full disclosure: that comparison comes from a review published by Gologin, a competitor that sells cheaper traffic, so weigh its conclusions accordingly. But the per-GB numbers are public and checkable, and the direction is clear — if your workload is mostly raw residential traffic, dedicated proxy sellers will be several times cheaper.

## An independent test found things the vendor doesn't advertise

A Gologin blog post published December 2, 2026 tested BrowserAct hands-on from November 15–23 on CLI version 1.6.4. Again, Gologin sells a competing product, so its framing isn't neutral, but the specific findings are the kind of thing you won't find in other reviews:

- **Sessions don't travel.** A session, its device fingerprint and browser storage persist only on the machine that created it. Move to a new Linux container and the login is gone, with a new fingerprint. In the cloud, Bots lose cookies under default settings; turning off the Parallel multitasking option preserves them, and a static IP keeps the exit IP stable. Cloud tasks cap at 7 hours per the API docs.
- **Speed is usable, not fast.** A local browser took a 6.34-second median to load its first page (about 2.6 seconds of that fetching the fingerprint config). A 4-page cloud Bot run took a 41.2-second median. Eight concurrent local browsers used 6.8 GB of RAM.
- **Security needs attention if you run the local browser.** Cookies are stored unencrypted in JSON files. The browser is Chromium 148 (the May 2026 stable build) launched with the security sandbox disabled, ten versions behind Chrome 158 at test time, with no stated patch policy. Telemetry uploads visited URLs by default, including query strings that can contain session tokens; you can disable it with the environment variable BROWSERACT_ANALYTICS_DISABLED=1. And the local browser won't start at all if BrowserAct's API is unreachable (Error 239901), so it's not fully offline-capable.
- **Coverage is country-level.** Rotating IPs span 37 countries, static IPs 6 countries at city level, with no ZIP-level targeting. In a small public-site test, the local browser loaded 4 of 5 sites from a home IP and 3 of 5 through BrowserAct's US proxy; the cloud Bot loaded 4 of 5.

If any of those items matters to your use case, factor it in before buying. 👉 [Open the pricing page and test everything on the free plan first](https://www.browseract.com/pricing?fpr=li-b77c3d)

## What about the AppSumo lifetime deal?

BrowserAct ran a lifetime deal on AppSumo with five tiers ranging from 20,000 to 130,000+ credits per month, and it's currently sold out. The listing advertised a 60-day money-back guarantee through AppSumo, which is a materially better safety net than the no-refund policy on direct subscriptions. Some buyers in the reviews upgraded to the top tier and reported daily use. If the deal returns and you're confident you'll use it long-term, that route removes the refund risk entirely. Otherwise, the 7-day trial on the standard plans is your test window.

## Who BrowserAct is not for

Being honest about the fit, because it saves both of us trouble:

- **Developers who want to drive a browser with their own code across machines.** As of November 2026 there's no remote browser for your own code; your code drives a local browser through the CLI, and sessions don't survive moving between machines.
- **Heavy residential-traffic users.** Dedicated proxy providers run $2–5/GB versus BrowserAct's $4.00–$7.25, and the gap multiplies at volume.
- **Security-sensitive environments.** Plaintext cookies and a sandbox-disabled Chromium build are real concerns for anything touching authenticated accounts.
- **Anyone who wants a huge marketplace of ready-made scrapers and full developer control.** Apify is the established option there (free plan includes $5 of monthly usage; Starter is $19/month plus pay-as-you-go). For point-and-click monitoring with frequent refreshes, Browse AI offers a free 50 credits/month, Personal at $19/month billed yearly, and a 60-day refund guarantee. BrowserAct reviewers themselves describe it as simpler to learn than Apify, with less control — that trade is the whole decision.

## Which plan should you pick?

- **Just exploring, or a handful of small daily jobs:** start on Free (200 credits, 2 free builds), then Basic if you hit the wall. At $29/month, or $276/year with the 20% discount, Basic covers roughly 30–60 simple daily-run Bots.
- **Multiple concurrent monitoring jobs or more proxies:** Essential at $70/month doubles concurrency and credits; Advanced at $120/month is for genuinely heavier workloads.
- **Mostly raw residential traffic at scale:** do the math against a dedicated proxy provider first; BrowserAct will likely cost more.
- **Developer wiring a browser into your own agents:** read the security notes above and trial it before committing.

Two things to confirm at checkout: the exact credit terms for your tier, and that you've used the 7-day trial, since subscription payments don't come back. 👉 [Check current prices and start your 7-day trial on the pricing page](https://www.browseract.com/pricing?fpr=li-b77c3d)
