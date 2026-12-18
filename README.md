## Sean Newton

I build operational software: the systems that run the work, not the ones that report on it
afterwards. Based in Tennessee, working for small and medium businesses that have outgrown
off-the-shelf. Since 2022 most of that work has been in cash logistics: armored car crews, cash
depots, smart safes and ATMs.

The stack follows the problem. I have shipped on edge compute, on Google Cloud, and on
low-code where low-code genuinely fits, and the interesting engineering is nearly always in
knowing which of those a given layer actually needs.

**Currently building**

- **[Cash eMotion™](https://tnc-usa.com/modules)**, my company's product for armored car operators,
  live and in daily use in South Africa. It covers the crew's day on a phone, the bag count when a
  truck comes back to base, ATM operations and the office's control room. It works with no signal,
  reads in English or Spanish, and keeps each customer's data in its own region, Western Europe or
  the United States.
- Inside it, real-time reconciliation on Cloudflare Workers and Durable Objects. One object per
  session, colocated SQLite, WebSocket Hibernation, offline-capable PWA. Sub-second shared state
  across every device on the job, because interval sync makes a live shared tally impossible by
  design rather than by configuration.
- An operations warehouse on D1 with a ten-minute cron ETL, multi-tenant from the first
  commit, over a source system that hard-deletes its own history on a rolling window.
- AI in production on photographs. A Google Gemini vision model copies out the slips crews
  photograph, while the person is still there and can take a better picture, and ordinary code works
  out what each figure means and checks it.

**Also**

Production route optimization on Google Cloud Fleet Routing with a custom constraint layer and
crew allocator. Thirteen low-code apps for five businesses and my own company. Two-way API
integration, OAuth2 service accounts, idempotent ETL, BigQuery. AI-native delivery through Claude
Code and MCP-connected agents.

[NewRoots USA](https://newroots.tnc-usa.com), seven tools for people settling in the US, which I
designed and shipped on my own. Its one AI tool ran on the Anthropic Claude API behind server-side
keys, hard daily spend caps, rate limiting, KV caching and bot protection, and is switched off for
now. Twice the better answer was to take the model out, where a bundled dataset or a static file
does the job better.

A personal sports-betting assistant that never places a bet: prices from a licensed odds
aggregator, fair-price and stake arithmetic, and a ledger graded from the scores, on a Worker
with D1 and cron jobs. I ran it live for a week in September 2026 and then mothballed it.

Before the engineering there was design, and there was selling, and all three are one career.
Nearly two decades in design: CAD kitchens and fitted furniture, then the regional agency for the
design system itself. A sales record running from high-net-worth property to enterprise B2B. And I
have co-founded businesses, written the software that ran them, and sold them, most recently a pool
service company I [started with a pickup and ran on an ERP system I designed and
wrote](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/writeups/08_bali_pools_erp.md).

Specifying work with a customer and pricing it while they watch is where all three meet. It is why
I can run the discovery as well as the build, and why the line about small and medium businesses at
the top is not a marketing claim.

**Start here**

[**solutions-engineering-portfolio**](https://github.com/tnc-usa/solutions-engineering-portfolio)
is the hub: writeups, and sanitized code samples of the patterns above. Client engagements are
generalized, and one is under an NDA.

[tnc-usa.com](https://www.tnc-usa.com) ·
[NewRoots USA](https://newroots.tnc-usa.com) ·
sean@tnc-usa.com
