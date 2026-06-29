# 📊 Startup Cap Table Modeler

> Interactive equity dilution calculator — model ownership, funding rounds, and exit returns like a VC associate.

[![Author](https://img.shields.io/badge/author-aitmai-black?style=flat-square&logo=github)](https://github.com/aitmai)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)
[![Deploy](https://img.shields.io/badge/deploy-Vercel-black?style=flat-square&logo=vercel)](https://startup-cap-table-modeler-2jcfw054y-aitmai1.vercel.app)
[![Live Demo](https://img.shields.io/badge/live-demo-00C9A7?style=flat-square)](https://startup-cap-table-modeler-2jcfw054y-aitmai1.vercel.app)

---

## Preview

![Startup Cap Table Modeler](startup-cap-table-modeler.jpg)

---

## Overview

**🔗 Live demo: [startup-cap-table-modeler-2jcfw054y-aitmai1.vercel.app](https://startup-cap-table-modeler-2jcfw054y-aitmai1.vercel.app)**

A browser-based cap table tool that models startup equity from Day 0 through a Series B and exit. Built to demonstrate VC-associate-level financial fluency — the same mechanics used in real deal diligence.

Models the full lifecycle: founder split → seed → Series A → Series B → exit waterfall, with investor MOIC at multiple exit scenarios.

---

## Features

### Equity Modeling
- Founder equity split with configurable ownership percentages
- Round-by-round dilution across Seed, Series A, and Series B
- Option pool expansion (pre-money shuffle — dilutes founders before investor entry)
- Initial ESOP carve-out (10%) plus per-round pool additions
- Toggle rounds on/off to model different financing paths

### Cap Table Output
- Full ownership table — every stakeholder with % after each round
- Visual bar chart per row showing dilution progression
- Real-time recalculation on every input change

### Exit Scenarios
- Three configurable exit valuations (e.g. $50M / $150M / $500M)
- Pro-rata proceeds waterfall per stakeholder
- 1x non-participating liquidation preference for investors

### Investor Returns
- MOIC (Multiple on Invested Capital) per investor at each exit
- Color-coded: green (3x+), yellow (1.5x+), red (below 1.5x)

### Summary Metrics
- Total capital raised
- Latest post-money valuation
- Combined founder ownership %
- Combined investor ownership %

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML/CSS/JS |
| Charts | Chart.js 4.4.1 |
| Hosting | Vercel (static) |
| Style | CSS custom properties (dark mode ready) |

No build step. No dependencies to install. One HTML file.

---

## Setup

### Run locally

```bash
# Clone the repo
git clone https://github.com/aitmai/startup-cap-table-modeler.git
cd startup-cap-table-modeler

# Open directly in browser
open index.html
```

Or serve with any static file server:

```bash
npx serve .
# → http://localhost:3000
```

### Deploy to Vercel

```bash
npm i -g vercel
vercel
```

Or connect the repo to [vercel.com](https://vercel.com) and deploy with one click — no configuration needed.

**Live deployment:** [startup-cap-table-modeler-2jcfw054y-aitmai1.vercel.app](https://startup-cap-table-modeler-2jcfw054y-aitmai1.vercel.app)

---

## How It Works

### Option Pool Shuffle
The tool models the option pool as a **pre-money** addition, which is the standard VC practice. When a new pool is added, it dilutes all existing shareholders before the investor comes in — increasing the effective dilution to founders compared to a post-money pool.

### Liquidation Preference
Investor proceeds are modeled with a **1x non-participating liquidation preference**. At exit, investors receive the greater of their invested capital or their pro-rata share — they do not double-dip on top of the liquidation preference.

### MOIC Calculation
```
MOIC = (Exit Valuation × Investor Ownership %) / Capital Invested
```

---

## Project Structure

```
startup-cap-table-modeler/
├── index.html        # Full app — single file, no build needed
├── README.md
├── LICENSE
├── .env.example      # No env vars required for base app
└── .gitignore
```

---

## Environment Variables

This project requires no environment variables for the base cap table modeler.

If you extend it with an API (e.g. Claude for AI-generated commentary or deal memos), add the following:

| Variable | Description | Where to get it |
|---|---|---|
| `CLAUDE_API_KEY` | Anthropic API key for AI features | [console.anthropic.com](https://console.anthropic.com) |

---

## Security

- Never commit `.env` files — see `.gitignore`
- No backend, no auth, no user data stored — fully client-side
- All calculations run in the browser

---

## Roadmap

- [ ] Export cap table as CSV or PDF
- [ ] Add convertible note / SAFE modeling
- [ ] Anti-dilution clause toggle (broad-based weighted average vs. full ratchet)
- [ ] 2x participating preferred liquidation preference option
- [ ] AI deal commentary via Claude API — generate a plain-English cap table summary

---

## License

MIT © 2026 aitmai
