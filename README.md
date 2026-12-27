## Sean Newton

I build operational software: the systems that run the work, not the ones that report on it
afterwards. Based in Tennessee, working for small and medium businesses that have outgrown
off-the-shelf. Since 2022 most of that work has been in cash logistics: armored car crews, cash
depots, smart safes and ATMs. My newest product is for companies that manage short-term rentals.

The stack follows the problem. I have shipped on edge compute, on Google Cloud, and on
low-code where low-code genuinely fits, and the interesting engineering is nearly always in
knowing which of those a given layer actually needs.

**Currently building**

**[Cash eMotion™](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/systems/cash-emotion.md)**, my company's product for armored car operators: six web
apps and a developer portal on one sign-in, live and in daily use in South Africa
([tnc-usa.com/modules](https://tnc-usa.com/modules)). It works with no signal, reads in English or
Spanish, and keeps each customer's data in its own region, Western Europe or the United States.

- **[BoxRoom™](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/systems/cash-emotion.md#boxroom)**, the live bag count when a truck comes back to
  base. Cloudflare Workers and Durable Objects, one object per session, colocated SQLite, WebSocket
  Hibernation, offline-capable PWA. Sub-second shared state across every device on the job, because
  interval sync makes a live shared tally impossible by design rather than by configuration.
- **[BagBoss™](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/systems/cash-emotion.md#bagboss)**, the crew's working day on a phone: every load,
  pickup and delivery scanned and signed for.
- **[CashCentre](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/systems/cash-emotion.md#cashcentre)**, the control room: the day's sites, orders,
  route sheets and ledger.
- **[ATM Operations](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/systems/cash-emotion.md#atm-operations)**, a dashboard and a partner portal
  over a warehouse on D1 with a ten-minute cron ETL, multi-tenant from the first commit, over a source
  system that hard-deletes its own history on a rolling window.
- **[MySafe™](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/systems/cash-emotion.md#mysafe)**, for the retailer with a manual safe, whose staff announce each sealed
  bag as it goes into the safe. Linked to CIT MySafe graduates manual safes to Smarter Safes.
- **[Cash handover](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/systems/cash-emotion.md#cash-handover)**, on a tablet at the cash center: each
  seal scanned as it changes hands, and both sides sign.
- **[Developer portal](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/systems/cash-emotion.md#developer-portal)**: a partner describes the data it
  needs in plain English and gets an endpoint that serves that and nothing else.

It has AI in production too: a Google Gemini vision model copies out the slips crews photograph, while
the person is still there and can take a better picture, and ordinary code works out what each figure
means and checks it.

**[TennPM](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/systems/tennpm.md)**, my company's product for companies that manage
short-term rentals, live since December 2026 in English and Spanish ([tennpm.com](https://tennpm.com)).
It runs a home between checkout and check-in, on a phone: the cleaning, the inspection, the supplies and
the repairs. Inspecting, cleaning and reporting keep working with no signal. A home can't be marked
guest-ready while a standard is unanswered, a correction has no photo of the result or an urgent problem
is open, and the server works that out from the answers it has stored instead of taking the phone's word
for it. A Cloudflare Worker with D1 and R2, in plain JavaScript.

**Also built**

- **[NewRoots USA](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/systems/newroots-usa.md)**, seven tools for people settling in the US, which I
  designed and shipped on my own ([live](https://newroots.tnc-usa.com)). Its one AI tool ran on the
  Anthropic Claude API behind server-side keys, hard daily spend caps, rate limiting, KV caching and
  bot protection, and is switched off for now. Twice the better answer was to take the model out, where
  a bundled dataset or a static file does the job better.
- **[Route planning for cash-in-transit](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/writeups/01_route_optimization.md)**, production route
  optimization on Google Cloud Fleet Routing with a custom constraint layer and crew allocator.
- **[FLOW](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/writeups/08_bali_pools_erp.md)**, the ERP system and the technician's app that my own
  pool company ran on.
- **[Thirteen low-code apps](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/writeups/02_engineering_discipline_lowcode.md)** for five businesses and
  my own company. I have since rebuilt three of them on Cloudflare: the crew's app, the control room
  and the cash handover above.
- **[Four smaller tools](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/systems/small-tools.md)**: visit records for a
  companion-care service for seniors, printing from a web app to a pocket printer over Bluetooth, a
  customer system that works offline on a phone, and a script that files my mailbox.
- **[A personal sports-betting assistant](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/systems/betting-assistant.md)** that never places a bet:
  prices from a licensed odds aggregator, fair-price and stake arithmetic, and a ledger graded from the
  scores, on a Worker with D1 and cron jobs. I ran it live for a week in September 2026 and then
  mothballed it.

Across those: two-way API integration, OAuth2 service accounts, idempotent ETL and BigQuery, with
AI-native delivery through Claude Code and MCP-connected agents.

**[Concepts in exploration](https://github.com/tnc-usa/solutions-engineering-portfolio#concepts-in-exploration)**

Five ideas I have researched and not built as products: a home-services marketplace with a binding price,
a courier that runs a timetable, a darts scorer you talk to, an artificial window for rooms with no
daylight, and a network of small indoor farms for restaurants.

Before the engineering there was design, and there was selling, and all three are one career.
Nearly two decades in design: CAD kitchens and fitted furniture, then the regional agency for the
design system itself. A sales record running from high-net-worth property to enterprise B2B. And I
have co-founded and owned businesses and written the software that ran them. The most recent was a pool
service company that I [started with a pickup and ran on an ERP system I designed and
wrote](https://github.com/tnc-usa/solutions-engineering-portfolio/blob/main/writeups/08_bali_pools_erp.md),
and we sold it in 2024.

Specifying work with a customer and pricing it while they watch is where all three meet. It is why
I can run the discovery as well as the build, and why the line about small and medium businesses at
the top is not a marketing claim.

**Start here**

[**solutions-engineering-portfolio**](https://github.com/tnc-usa/solutions-engineering-portfolio)
is the hub: a page for each system, writeups, and sanitized code samples of the patterns above. Client engagements are
generalized, and one is under an NDA.

[tnc-usa.com](https://www.tnc-usa.com) ·
[TennPM](https://tennpm.com) ·
[NewRoots USA](https://newroots.tnc-usa.com) ·
sean@tnc-usa.com
