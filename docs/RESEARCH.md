# Economic Calendar Chrome Extension — Feasibility & Build Research

> **Purpose:** This document is the source-of-truth reference for building the Market Calendar Extension. It covers data sources, licensing, technical architecture, regulatory considerations, and the recommended build plan. Hand this to Claude Code at the start of each session.

---

## TL;DR

- **Feasibility: Yes.** The core scheduling data (FOMC, jobs, CPI/PPI, GDP/PCE, Treasury auctions, futures roll dates) is available for free from authoritative U.S. government sources. The single biggest risk is the "market effect / consensus forecast" layer — that's where the good data is paywalled and redistribution-restricted.
- **Best execution path: thin backend + lightweight MV3 extension.** Build a scheduled Python job that publishes one normalized static JSON to a CDN (GitHub Pages or Cloudflare). The Chrome extension only consumes that JSON. Do NOT fetch government sites directly from the browser.
- **Ship the ICS feed first.** A subscribable Google Calendar / ICS feed is the fastest distribution path — no store review, works on every device, generated from the same JSON.
- **Compute futures roll dates algorithmically.** They follow a deterministic CME rule — no API or license needed.
- **Stay generic on "market effect" commentary** to remain within the SEC publisher's exclusion (Lowe v. SEC, 472 U.S. 181 (1985)). Use a clear "not investment advice" disclaimer throughout.

---

## 1. Data Sources

### 1.1 The Two Licensing Worlds

| Data type | Licensing status | Redistribution |
|---|---|---|
| Release **dates/times** (government-origin) | Public domain facts, non-copyrightable | ✅ Free to redistribute |
| **Consensus forecasts** and actual values (ISM, ADP, U-Mich, aggregators) | Private/licensed | ⚠️ Restricted — date only is safe |

Design the product so the free, redistributable schedule is the backbone. Any licensed value/forecast content is either omitted, shown as date-only, or properly licensed.

---

### 1.2 FRED API — Primary Backbone

The Federal Reserve Bank of St. Louis FRED API is the best single free source for macro release schedules.

**Key endpoint:** `fred/releases/dates`
- Set `include_release_dates_with_no_data=true` to include future/scheduled release dates (the default `false` excludes them)
- Each `release_date` carries a `release_last_updated` attribute to distinguish scheduled-but-unreleased dates from posted data
- Set `sort_order=asc` and an appropriate `realtime_end` to see forward dates

**Rate limits:**
- 30 requests/minute without a registered API key
- 120 requests/minute with a key
- No documented per-day cap

**Release IDs (all verified against FRED's own names, 2026-07-28):**

| Release | FRED ID | Time ET |
|---|---|---|
| Employment Situation (jobs report) | 50 | 8:30 |
| CPI | 10 | 8:30 |
| PPI | 46 | 8:30 |
| GDP | 53 | 8:30 |
| Personal Income & Outlays (PCE) | 54 | 8:30 |
| Unemployment Insurance Weekly Claims | 180 | 8:30 |
| Advance Monthly Sales for Retail | 9 | 8:30 |
| Manufacturer's Shipments, Inventories & Orders (M3) | 95 | 10:00 |
| Job Openings and Labor Turnover (JOLTS) | 192 | 10:00 |

> ⚠️ Do NOT confuse release ID 11 (Employment Cost Index) with the monthly jobs report (ID 50).

**Resolve IDs by name, do not hardcode them.** `build_calendar.py` looks each
release up in `fred/releases` and treats any configured id as an assertion,
failing the build on a mismatch. This caught three real errors on first run:
`Unemployment Insurance Weekly Claims` also matches a *state-level* report,
FRED carries **no release containing "Durable"** (the Census figures arrive
under the M3 survey name), and FRED spells it `Manufacturer's` — singular.

> ⚠️ **Forward coverage is only ~5 months.** FRED carries what upstream reports
> to it; measured 2026-07-28 it ran to 2026-12-31 while FOMC and futures ran to
> 2027-08. BLS forbids scraping (see the BLS file below); BEA's
> next-year page fixes it for GDP and PCE (see BEA below). For BLS releases the only fix is annual hand-curation.
>
> **Fixed for CPI and the jobs report (2026-12-16), PPI added 2026-12-18:** `data/bls_schedule.json`
> holds the schedule BLS publishes each autumn, copied by hand from
> bls.gov/schedule/news_release/{cpi,empsit,ppi}.htm. `build_bls_schedule_events`
> uses a date only after FRED's last date for that release (and not within ten
> days of a FRED date, to absorb reschedules), with FRED's own event id, so the
> hand-off is invisible to reminders and calendar UIDs. Coverage still reports
> `macro_releases.confirmed_through` from FRED and adds `bls_schedule_through`.
> **Each autumn:** copy next year's CPI, Employment Situation and PPI dates into the
> file (the build warns when it trails the window by 45+ days). GDP and PCE
> come from BEA's next-year page and retail sales from Census's schedule page.
> Weekly jobless claims are computed past FRED's last date: every Thursday 8:30 ET,
> the Wednesday before when the Thursday is a federal holiday (those weeks are
> flagged `approximate`). Factory orders, housing starts, JOLTS and the ECI still
> stop at FRED's horizon. Another BLS release
> needs only a new key in the file (its FRED slug) with its own `checked` date.

**Licensing requirements for FRED data:**
FRED's copyright restrictions apply only to certain third-party data *series* marked "Copyright" in their notes (e.g., S&P/Dow Jones indices). BLS/BEA release schedules are U.S. federal statistical products in the public domain.

**Required attribution notice (verbatim):**
> "This product uses the FRED® API but is not endorsed or certified by the Federal Reserve Bank of St. Louis."

Additional FRED ToS requirements:
- Do not use FRED/ALFRED/Federal Reserve marks in branding or hostname
- Do not build an app that "replicates or attempts to replace the essential user experience" of FRED
- Link users to the FRED API Terms of Use

---

### 1.3 Event-by-Event Source Reference

#### FOMC Meetings + SEP/Projection Meetings + Press Conferences
- **Source:** `federalreserve.gov/monetarypolicy/fomccalendars.htm`
- **Format:** HTML (no clean JSON); Fed offers RSS feeds
- **Volume:** 8 meetings/year; SEP released at 4 (Mar/Jun/Sep/Dec)
- **Times:** Statement at 2:00pm ET; Press conference at 2:30pm ET
- **Recommended approach:** Hand-curate annually (small volume), scrape as a check
- **License:** Public domain

#### BLS Employment Situation, CPI, PPI
- **Source:** FRED (see 1.2). **⚠️ bls.gov cannot be scraped** — every path
  (`/schedule/`, the annual schedule pages, the RSS feed, `download.bls.gov`)
  returns HTTP 403 with an explicit statement that automated retrieval is
  prohibited by BLS usage policy. `api.bls.gov` responds but serves time-series
  data only; it has **no release-schedule endpoint**. Verified 2026-07-28.
- **FRED IDs:** 50 / 10 / 46
- **Release time:** 8:30am ET
- **License:** U.S. government work, public domain, no redistribution restriction

#### BEA (GDP, PCE / Personal Income & Outlays)
- **Source:** `bea.gov/news/schedule` + BEA API (JSON)
- **FRED IDs:** 53 / 54
- **Note:** PCE is the Fed's preferred inflation gauge
- **Useful:** `bea.gov/news/schedule` *is* scrapeable and permitted, and
  distinguishes the GDP advance / second / third estimates that FRED reports
  under one name.
- **Forward coverage (2026-12-18):** `bea.gov/news/schedule/next-year` lists
  the whole next calendar year (2027 in full). `build_bea_schedule_events`
  turns its GDP and Personal Income and Outlays rows into events past FRED's
  last date, with FRED's own ids and the BLS hand-off rules, so GDP and PCE no
  longer stop at FRED's horizon. No upkeep: BEA publishes it. On that page the
  title is in `td.release-title`; the last cell is an empty link column.
- **Release time:** 8:30am ET
- **License:** Public domain
- **⚠️ Risk:** BEA rescheduled and cancelled releases around the 2025 government shutdown. Build a "schedule may have changed" fallback and a manual-override layer.

#### Census Bureau (Retail Sales, Durable Goods)
- **Source:** Census release schedule + free Census API
- **License:** Public domain
- **Forward coverage (2026-12-18):** `census.gov/retail/release_schedule.html`
  lists the Advance Monthly Retail Trade Report dates through the December 2027
  release. `build_census_retail_events` adds them past FRED's last date with
  FRED's ids and the same hand-off rules as BLS and BEA. robots.txt allows
  `/retail/` (crawl delay 3 s; the build makes one request). Only the *advance*
  table is used; the full Monthly report on the same page is not market-moving.
  No upkeep while Census keeps posting the next year on that page.

#### ISM PMI (Manufacturing & Services)
- **Source:** ISM (private organization)
- **License:** ⚠️ **RESTRICTED.** ISM ToS grants only "a limited, revocable, nonsublicensable license… solely for your personal, non-commercial use." You may show the *date* (a fact) but must NOT redistribute ISM's values commercially.
- **Release pattern:** ~1st business day (Manufacturing), ~3rd business day (Services) of the month
- **⚠️ No schedule to fetch.** ISM publishes nothing machine-readable and FRED
  dropped the series over licensing, so dates are **computed** from the pattern
  above (federal holidays excluded) and every one is flagged
  `"approximate": true` in the feed. Only dates are published, never values.

#### University of Michigan Sentiment & ADP Employment
- **License:** ⚠️ Private sources — treat like ISM. Date is safe; values are licensed.
- **Note:** ADP National Employment Report publishes two days before the BLS jobs report.

#### Treasury Auctions + Quarterly Refunding Announcements
- **Source:** TreasuryDirect web service (**JSON — the XML feed is gone**;
  `?format=xml` and an XML `Accept` header both return HTTP 406. Verified
  2026-07-28.)
- **License:** Creative Commons CC0 (public domain, "intended for public access and use")
- **Quarterly refunding:** First Wednesday of Feb/May/Aug/Nov
- **TreasuryDirect API:** Available at `treasurydirect.gov/auctions/announcements-data-results/`
- **⚠️ Outages (2026-12-18):** a refresh hit "Network is unreachable" for a few
  minutes and published zero auctions; the refresh was weekly then, so that
  would have lasted until Sunday (it has run daily since). Each endpoint is now retried (after 5 s and 20 s;
  connection errors, timeouts and 5xx only). If one still fails, the build keeps
  the auctions in the window from the previous `output/calendar.json`, marked
  `carried_forward: true`, and coverage warns. With no previous file (the PR
  check builds to a temp path), nothing is carried.

#### Futures Contract Roll Dates (CME NQ, ES, MNQ, MES)
- **Source:** Computed algorithmically — no API or license needed
- **CME official rule:** "Equity products roll date is the Monday prior to the third Friday of the expiration month."
- **Trader liquidity roll:** Second Thursday before the third Friday (~8 calendar days before expiry) — when volume/OI migrates to the back month
- **Quarterly cycle:** Mar (H), Jun (M), Sep (U), Dec (Z)
- **Expiration:** Third Friday of the delivery month
- **Quad witching:** Third Friday of Mar/Jun/Sep/Dec
- **Monthly OPEX:** Third Friday of each month
- **Applies to:** /NQ, /MNQ micros, /ES, /MES micros

#### Fed Speakers + Chair Press Conferences
- **Source:** `federalreserve.gov` events calendar
- **License:** Public domain

#### OPEC Meetings
- **Source:** `opec.org`

#### Mega-Cap Earnings (index movers)
- **Source:** Finnhub or FMP free tiers — verify redistribution terms before shipping to end users

---

### 1.4 Third-Party Aggregator API Comparison

| Provider | Free Tier | Rate Limit | Has Consensus Forecasts | Redistribution |
|---|---|---|---|---|
| **FRED** | ✅ Free | 120 req/min (w/ key) | ❌ No | ✅ OK (with attribution) |
| **BLS Public Data API** | ✅ Free | Generous | ❌ No | ✅ Public domain |
| **BEA API** | ✅ Free | Generous | ❌ No | ✅ Public domain |
| **TreasuryDirect JSON** | ✅ Free | No cap | N/A | ✅ CC0 |
| **Finnhub** | Limited free | 60 calls/min | ⚠️ Gated to paid | ❓ Verify before distributing |
| **Trading Economics** | `guest:guest` (testing only) | Very limited | ✅ Yes (best in class) | ⚠️ Distribution-based pricing |
| **Forex Factory** | Unofficial JSON/ICS export | N/A | ✅ Yes | ❌ ToS does not authorize commercial redistribution |
| **FMP / Marketaux / Alpha Vantage** | Various free tiers | Varies | Partial | ❓ Verify ToS at build time |
| **Nasdaq Data Link** | Limited free | Varies | Partial | ❓ Verify ToS at build time |

> **Note:** Aggregator free-tier limits and redistribution terms change frequently. Re-verify each provider's ToS at build time — especially Finnhub's economic-calendar gating and Trading Economics' distribution pricing.

---

## 2. The "Market Effect" Layer

The deviation between forecast and actual — not the absolute number — drives the immediate move. For a free, redistributable product there are two honest approaches:

### Option A — Static educational context (recommended for MVP) — ✅ BUILT

Skip live consensus. Show historically-computed typical move context.

> **⚠️ The figures previously quoted in this section were wrong and have been
> removed.** They cited CPI at ±0.64% SPX / ±0.98% NDX and FOMC at ±1.19% /
> ±1.67%, from a single analyst over a ~12-event window, **with no baseline**.
> Recomputed from ten years of primary data by
> `ingestion/build_typical_moves.py` (2026-07-28), the picture is different.
> Do not reintroduce the old numbers.

**A typical SPX day moves 0.49% (median). Without that anchor, an absolute
percentage says nothing.** The ratio to baseline is the number that matters.

| Event | Realized move (trailing 3y) | Vol crush vs normal day (10y) |
|---|---|---|
| Employment Situation | **1.69×** | −2.33% |
| FOMC statement | **1.49×** | −2.87% |
| Monthly OPEX | **1.40×** | −1.29% |
| CPI | 1.20× | **−1.15%** |
| GDP | 0.86× | **−1.16%** |
| PPI / PCE / claims / JOLTS | ~1.0× | ~0 |

Three findings that shaped the build:

1. **Only FOMC and the jobs report are clearly elevated on realized move.** CPI
   is close to an ordinary day; quad witching and OPEX were *below* baseline
   over ten years.
2. **Use medians, not means.** Baseline mean absolute move is 0.73% against a
   median of 0.49%, inflated by a few crisis sessions unrelated to any event,
   which drags every ratio toward 1.
3. **Close-to-close cannot see an 8:30am release that spikes pre-open and
   mean-reverts by the close.** The academic backing below points at the fix:
   measure the volatility the market priced in and gave up. GDP moves *less*
   than a normal day yet has the 4th-deepest vol crush — invisible on realized
   move alone. Events therefore qualify as notable on **either** measure.

Academic backing (corroborated by our own computation):
- VIX rises into FOMC/PPI/CPI events and drops afterward (ScienceDirect study)
- NBER working paper w28306 on event-day options confirms elevated implied volatility pattern

**Presentation rule:** show a number only at ≥1.25×, ≤0.85×, or a vol crush
≥1.0% deeper than normal. Everything else says it moves about as much as a
normal day. Publishing "1.02× normal" on every event is noise dressed as
insight, which is what this exercise existed to prevent.

**Data note.** SPX/NDX daily closes come from FRED and carry an S&P Dow Jones
copyright notice (§1.2); VIX history is Cboe's, free and keyless. Only
aggregates are ever published — never a price series. A true intraday-range
measure needs OHLC, which no free permitted source provides: FRED is
closes-only, Cboe serves SPX close-only and does not serve NDX, Yahoo's ToS
forbids this use, Stooq is behind a bot challenge. That needs a commercial
licence.

This approach is fully redistributable and is the primary differentiator — no existing free calendar combines futures roll dates + macro releases + typical move context.

### Option B — License consensus data
Evaluate a paid Trading Economics distribution license only if users demand it and you have monetization to cover distribution-based pricing.

### Required Disclaimer (use verbatim or close equivalent)
> *"For informational and educational purposes only. Not investment advice. Times are subject to change; verify against official sources before trading."*

---

## 3. Regulatory Considerations

Publishing impersonal, general-circulation commentary on economic data falls under the **"publisher's exclusion"** of Section 202(a)(11)(D) of the Investment Advisers Act.

**Lowe v. SEC, 472 U.S. 181 (1985):** The Supreme Court held the exclusion covers publishers of bona fide business or financial publications of general and regular circulation, reasoning that "completely disinterested" content "offered to the general public on a regular schedule" fits the plain language of the exclusion.

**Safe harbor conditions:**
- Content must be impersonal (no personalized buy/sell signals)
- General circulation (not tailored to specific individuals)
- Regular schedule

If you ever add anything resembling personalized signals or move into paid advisory territory, consult a securities attorney.

---

## 4. Technical Architecture

### 4.1 Why NOT a pure client-side extension

Manifest V3 constraints make a pure client-side extension fragile:
- Service worker terminates after 30 seconds of inactivity, after 5 minutes per request, or if a fetch takes >30 seconds
- `chrome.alarms` throttled to minimum 30 seconds (was 60 seconds before Chrome 120)
- **Remote code execution is banned** — all logic must be bundled; fetching remote *data* (JSON) is explicitly permitted
- CORS issues fetching government sites directly from the browser
- More `host_permissions` = more friction in Web Store review

### 4.2 Recommended Architecture — Thin Client + Static Backend

```
┌─────────────────────────────────────────┐
│         Python Ingestion Job            │
│  (GitHub Actions cron, daily)           │
│                                         │
│  • FRED release/dates × 9, resolved by  │
│    name, w/ include_no_data=true        │
│  • federalreserve.gov FOMC calendar     │
│  • TreasuryDirect JSON                  │
│  • bea.gov schedule (GDP estimate type) │
│  • Computed CME roll/expiry + ISM dates │
│  • Typical-move context (monthly job)   │
│  • Normalize → UTC timestamps           │
└──────────────────┬──────────────────────┘
                   │ publishes
                   ▼
┌─────────────────────────────────────────┐
│     Static JSON on GitHub Pages /       │
│     Cloudflare (free tier)              │
│     calendar.json  (UTF-8, UTC)         │
│     + CORS headers you control          │
└──────────┬──────────────────┬───────────┘
           │                  │
           ▼                  ▼
┌──────────────────┐  ┌───────────────────┐
│  MV3 Chrome      │  │  ICS/Google Cal   │
│  Extension       │  │  Feed (.ics)      │
│                  │  │  (ship this first)│
│  React popup     │  └───────────────────┘
│  chrome.alarms   │
│  Notifications   │
│  tz-aware        │
└──────────────────┘
```

**Why this works:**
- Extension fetches one static JSON — no CORS issues, no live API calls from the browser
- CORS headers are set on your own CDN, not on government sites
- Minimal `host_permissions` (just your CDN domain) → easier Web Store review
- ICS feed is generated from the same JSON → zero extra maintenance
- GitHub Actions cron + GitHub Pages = $0 hosting through early scale

### 4.3 Timezone Handling
- Store all events in UTC in the JSON
- Convert to user's local browser timezone by default
- Allow timezone override (Mountain Time for Nate's use)
- Critical conversions to get right:
  - 8:30am ET → data releases (jobs, CPI, PPI, GDP, PCE)
  - 2:00pm ET → FOMC statement
  - 2:30pm ET → FOMC press conference
  - Handle DST transitions for ET (second Sunday in March, first Sunday in November)

### 4.4 Recommended Stack

| Layer | Tech | Rationale |
|---|---|---|
| Ingestion job | Python + `requests` + `beautifulsoup4` | Nate's existing skills |
| Static hosting | GitHub Pages or Cloudflare (free) | Zero cost, CORS-controllable |
| ICS generation | Python `icalendar` library | Simple, no dependencies |
| Extension popup | **Vanilla JS, no build step** (MV3 manifest) | Decided 2026-07-28 — see below |
| Background logic | `chrome.alarms` + service worker | MV3-compliant |
| Scheduling | GitHub Actions cron | Free, version-controlled |

> **Decision (2026-07-28): vanilla JS, not React.** This section originally
> specified React. The built popup renders a filtered list with a couple of
> controls, which React does not make meaningfully easier, while a bundler
> would add npm, `node_modules` and a build step to a repo that otherwise has
> zero JS dependencies. Without a build step, `chrome://extensions → Load
> unpacked` runs the actual sources, and MV3's remote-code ban is satisfied
> trivially. Revisit only if the UI grows enough state to justify it.
>
> Pandas was likewise dropped from the ingestion job — nothing in it needs a
> dataframe.

---

## 5. Chrome Web Store / Distribution

| Item | Detail |
|---|---|
| Developer registration fee | $5 one-time, non-refundable, per account |
| Published item limit | 20 by default; increase available on request |
| Review timeline | Typically 1–3 business days for simple extensions |
| Privacy policy | Required — must be a real URL |
| Remote code | **Banned in MV3.** Fetching remote JSON *data* is fine; loading remote *logic* is not. |
| Permission justification | Must justify each `host_permissions` entry |
| Finance content | Allowed; gambling/prediction markets prohibited (not relevant here) |
| Monetization | Chrome Web Store Payments deprecated — use external payment processing if monetizing |

**Common rejection patterns to avoid:**
- Remote code execution (the "Blue Argon" rejection) — not a risk with static JSON architecture
- Overly broad `host_permissions` — mitigated by using your own CDN domain only
- Missing or vague privacy policy

---

## 6. Competitive Landscape

| Product | Has FOMC/CPI/Jobs | Has Futures Roll Dates | Has Treasury Auctions | Futures-trader focused | Local time notifications |
|---|---|---|---|---|---|
| TradingView calendar | ✅ | ❌ | Partial | ❌ Forex-first | ❌ |
| Investing.com widget | ✅ | ❌ | ❌ | ❌ Forex-first | ❌ |
| Forex Factory ICS | ✅ | ❌ | ❌ | ❌ Forex-first | ❌ |
| "Economic Calendar, Market & News" extension (4.3★) | ✅ | ❌ | ❌ | ❌ | Partial |
| **This product** | ✅ | ✅ | ✅ | ✅ | ✅ |

**Differentiation:** The combination of futures contract roll/expiration dates + U.S. macro releases + Treasury auctions + computed "typical move" educational context in one timezone-aware, trader-focused view is genuinely underserved.

---

## 7. Big Issues / Risks

| Risk | Severity | Mitigation |
|---|---|---|
| **Data licensing / redistribution** | 🔴 High | Use only government public-domain sources for the schedule; never redistribute ISM, U-Mich, ADP, or aggregator values commercially without a license |
| **Scraping fragility + government shutdowns** | 🟡 Medium | Prefer APIs (FRED/BLS/BEA/Treasury) over HTML scraping; build a "schedule may have changed" fallback; manual override layer for FOMC dates |
| **Accuracy liability (wrong time → trading loss)** | 🟡 Medium | Strong disclaimer; per-event "verify at official source" links; never present times as guaranteed |
| **Cost at scale (paid aggregators)** | 🟡 Medium | Keep MVP on free public data; only license consensus if monetization covers distribution-based pricing |
| **Annual maintenance burden** | 🟡 Medium | Automate ingestion job; add tests for CME holiday edge cases and DST transitions |
| **Chrome Web Store policy risk** | 🟢 Low | Avoid remote code; justify permissions; keep disclaimer visible |
| **Securities regulation exposure** | 🟢 Low | Stay impersonal + disclaimed; publisher's exclusion (Lowe v. SEC) applies |
| **BEA schedule instability** | 🟡 Medium | BEA cancelled releases during 2025 shutdown; cross-check BEA directly, don't rely solely on FRED |

---

## 8. Build Plan

> **Status 2026-07-28: Phases 0–3 are built, tested and live.** The feed
> publishes 167 events, both ICS variants are subscribable, and the MV3
> extension is complete pending store submission (screenshots, $5 registration,
> permission justifications). See the repo README and `extension/README.md`.

### Phase 0 — Core data asset (≈1 weekend) — ✅ DONE
Build the Python ingestion job that outputs a normalized JSON for the next 12 months:
- FOMC meetings + SEP dates (hand-curated from federalreserve.gov, with scrape as check)
- FRED `release/dates` for the nine releases in §1.2, resolved by name (with `include_release_dates_with_no_data=true`)
- TreasuryDirect JSON for auction schedule; quarterly refunding dates computed
- Computed CME NQ/ES/MNQ/MES roll dates, expiration dates, and quad-witching dates
- All normalized to UTC timestamps with event metadata and generic impact tags

**This JSON is the crown jewel.** Everything else is a consumer of it.

### Phase 1 — ICS feed (≈1 additional day) — ✅ DONE
Generate a `.ics` file from the normalized JSON using the Python `icalendar` library. Publish to GitHub Pages. Share the subscribe link to validate demand before investing in the extension.

### Phase 2 — MV3 Chrome extension (≈2–3 weeks) — ✅ BUILT, not yet submitted
- React popup with upcoming events list, timezone selector, and event detail view
- `chrome.alarms` + notification API for advance warnings (e.g., 30 min and 5 min before each event)
- Fetch from GitHub Pages JSON; cache in `chrome.storage`
- Include FRED required attribution notice
- Include disclaimer on every view
- Submit to Chrome Web Store

### Phase 3 — Expansion — ✅ typical-move context done; rest outstanding
- Computed "typical move" educational context (from primary price data)
- PWA/web dashboard from the same backend
- Discord/Slack webhook alerts
- Optional: licensed consensus/forecast data if demand justifies cost

### Cost Model

| Item | Cost |
|---|---|
| Chrome Web Store registration | $5 one-time |
| GitHub Pages hosting | $0 |
| Custom domain (optional) | ~$12/year |
| GitHub Actions cron | $0 (within free tier) |
| Paid consensus data (if needed) | TBD — Trading Economics distribution pricing |
| **Total MVP** | **~$5** |

**Estimated effort:** 4–6 weekends to a polished v1.

---

## 9. Caveats

- ~~The "typical move" statistics cited are from a single analyst's published
  analysis over a limited ~12-event window.~~ **Done 2026-07-28** — recomputed
  from ten years of primary data; the original figures did not survive and were
  removed from §2. Recomputed monthly by `.github/workflows/typical_moves.yml`.
- Aggregator free-tier limits and redistribution terms change frequently — re-verify each provider's ToS at build time (especially Finnhub's economic-calendar gating and Trading Economics' distribution pricing).
- FRED release-date coverage depends on upstream sources reporting to FRED. FRED notes that "release dates are published by data sources and do not necessarily represent when data will be available." Always cross-check FOMC and Treasury dates against primary government sites.
- The publisher's-exclusion analysis is general information, not legal advice. If you monetize heavily or add anything resembling personalized signals, consult a securities attorney.

---

*Originally researched July 2026. Corrected 2026-07-28 against what the
implementation actually found — see the ⚠️ markers in §1.2, §1.3 and §2 for
claims that did not survive contact with the live sources.*
