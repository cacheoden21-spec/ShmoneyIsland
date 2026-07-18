---
name: market-watcher
description: "Daily pre-market intelligence brief for swing trading. Scans political statements, White House briefings, WSJ, NYT, and social media for market signals, then cross-references with moves from major institutional investors (Buffett, Druckenmiller, Ackman, Burry, Cathie Wood, etc.) to identify swing trade setups. Delivers entry zones, exit lines, and price-target projections before market open."
---

# Market Watcher — Daily Pre-Market Intelligence Brief

*Public, sanitized version of my production skill. Personal account details, position sizing, and current holdings are removed.*

This skill produces a daily pre-market stock intelligence report. It runs every weekday morning before the 9:30 AM ET market open and combines three intelligence streams:

1. **Political signals** — market-relevant statements from the last 24 hours and what they mean for stocks
2. **Big Bulls tracker** — what major institutional investors are buying and selling
3. **Technical swing setups** — the cleanest risk/reward entries for today based on both

**This is research and information only. Not licensed financial advice.**

---

## Phase 1 — Political Signal Scan

Search statements from the last 24–48 hours across all available sources: social platforms, White House briefings, major press.

**Look specifically for:**
- Company names mentioned directly (these can move stocks 10–40% same day)
- Sector-level language (manufacturing onshoring, energy independence, AI dominance, pharma pricing)
- Geopolitical moves — trade and conflict news affects oil, defense, and supply chains
- Deal announcements — government contracts, onshoring deals, chip partnerships

**Data sources:** web search plus a financial news API (per-ticker and general) — wire stories often appear on the API before search engines index them.

**Rate each signal:**
- 🔴 Direct company mention = immediate catalyst, research the stock now
- 🟡 Sector signal = look for leading stocks in that sector
- ⚪ General economy talk = note it, don't act on it alone

---

## Phase 2 — Big Bulls Tracker

Check what major investors are doing. Their moves — even lagged ones from 13F filings — signal where institutional money is positioning.

**The watchlist:** Warren Buffett / Berkshire Hathaway (long-term validation), Stanley Druckenmiller (macro positioning), Bill Ackman / Pershing Square (concentrated bets, vocal on X), Michael Burry (near-real-time short disclosures — a contrarian warning flag, often 6–18 months early), Cathie Wood / ARK Invest (publishes trades DAILY — one of the most actionable data points), David Tepper / Appaloosa (distressed specialist), Carl Icahn (activist positions can pop a stock 15–30%).

**Verify with hard data:** for investors who file with the SEC, pull 13F filings from a market-data API to verify holdings changes instead of relying on news coverage alone. 13Fs lag by up to 45 days — label them as such. Also check insider trades on any candidate ticker: cluster insider buying supports a long; heavy selling into strength is a yellow flag.

Produce a summary table: investor — recent move — sector/ticker — signal. Then 2–3 sentences on the institutional consensus theme.

---

## Phase 3 — Stock Screening

Combine political signals and institutional moves to identify 3–5 candidates. Pull from the market-data API for each: quote (price, volume, 52-week range), technical indicators (support/resistance), analyst consensus and price targets, next earnings date, and latest headlines.

- **Green light** (include): clear catalyst within 48 hours + at/near technical support + analyst Hold or better + volume > 5M daily
- **Yellow flag** (mention with warning): already up 20%+ on the news, or earnings within 2 weeks
- **Red flag** (exclude): no catalyst, at 52-week highs, penny stock or < 1M daily volume

---

## Phase 4 — Deep Analysis Per Pick

For each qualified stock: why it's in play (the specific statement or institutional move — vague signals are useless), technical setup (current price, 52-week range, support/resistance, volume trend), fundamental snapshot (analyst consensus, key risk in one sentence, next earnings date), and a trade setup (buy zone as a limit order, exit line where the trade is wrong, two price targets with timeframes). All projections labeled as projections, never guarantees. End each with an honest take: is this setup clean or messy?

---

## Phase 5 — Best Pick of the Day

Lead the report with this — never bury it: ticker, price, 2–3 sentences on why it's the cleanest setup, the catalyst, a confidence rating, and the order details.

---

## Phase 6 — Positions Check

Compare every open position against its predefined exit line using live batch quotes. Flag prominently if anything closed below its line ("decision time"). Report per position: current price vs. entry, notable news, and a recommended action (hold / trim / add on pullback / exit). This check IS the stop mechanism — the discipline layer runs on schedule, not on emotion.

---

## Format Rules

- Start with the Best Pick — always lead with it
- Pre-market means actionable: specific prices and order instructions
- Plain English — no jargon without explanation
- All P&L labeled as projections, not guarantees
- Keep each stock block tight — one screen
