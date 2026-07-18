# shmoneyisland

**An AI agent system for pre-market intelligence — built with Claude, no formal coding background.**

I'm a self-taught builder and marketing student. This repo documents an agent system I designed and run daily using Claude (Anthropic) with scheduled tasks, web research, and live market-data APIs. Everything here was built through iteration: writing agent instructions ("skills"), testing outputs against real market days, and refining the pipeline.

> **Disclaimer:** This is a personal research tool. Nothing in this repo is financial advice. Personal account details have been removed from the public version.

---

## What it does

The system runs three coordinated agents:

### 1. Overnight Pre-Market Brief
Runs automatically before market open. Scans political statements, White House briefings, WSJ, NYT, CNBC, and social signals from the prior 24–48 hours, then screens for stocks with a live catalyst. Output: a ranked brief with a "best pick of the day," entry zones, exit lines, and price targets — waiting for me when I open my trading platform.

### 2. Big Bulls Tracker
Cross-references institutional investor activity: 13F filings (Buffett/Berkshire, Ackman/Pershing Square, Tepper/Appaloosa, Druckenmiller, Icahn), ARK Invest's daily trade disclosures, and near-real-time short disclosures. It verifies news coverage against hard SEC filing data via a market-data API rather than trusting headlines, and labels stale data (13Fs lag up to 45 days) so I don't over-weight it.

### 3. Intraday Exit Checker
A scheduled agent that compares every open position against its predefined "exit line" during the trading day and flags anything that closes below it. I don't run resting stop orders — this agent *is* the discipline layer.

## How it's built

- **Claude skills** — each agent is a structured instruction file (see [`market-watcher-SKILL.md`](market-watcher-SKILL.md)) defining its phases: signal scan → institutional cross-reference → screening rules (green/yellow/red criteria) → per-pick analysis → output format
- **Scheduled tasks** — agents run automatically on weekday cadences
- **Live data** — Financial Modeling Prep API for quotes, technicals, analyst consensus, 13F filings, insider trades, and congressional trading disclosures; web search for narrative context
- **Format discipline** — every brief leads with the top pick, states levels matter-of-factly, and labels all projections as projections

## Why I built it

Tools like this used to require an institutional desk. I wanted to see how far one person could get with an AI agent and public data. Building it taught me more about prompt design, data reliability, source verification, and failure handling than any course I've taken — and left me convinced the interesting question is who gets access to this kind of leverage next.

## Other things I've built with Claude

- Custom mock websites for local small businesses (freelance web design outreach pipeline: lead research → tailored demo site → personalized email → tracker spreadsheet)
- Canva template systems and animations
- Automated outreach and tracking workflows

---

*Built by Cache Oden ("Shmoney") — Edmond, OK*
