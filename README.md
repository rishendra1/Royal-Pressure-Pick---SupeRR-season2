# SupeRR Selector — Pressure Intelligence

**A pressure-performance scouting and auction decision tool for Rajasthan Royals' IPL 2027 strategy.**

Built for **SupeRR Selector Season 2: Help Shape Rajasthan Royals' IPL 2027 Auction Strategy** — **Round 1: Identify the Most Reliable Players Under Pressure**.

**Analyst:** Rishendra Ruppa  
**Live website:** [royal-pressure-pick.lovable.app](https://royal-pressure-pick.lovable.app)

## Overview

Overall averages do not fully describe how a player performs when a match becomes difficult. SupeRR Selector analyses official IPL and T20I ball-by-ball evidence to select **10 batters and 10 bowlers** using a **Pressure-Weighted Reliability Index (PRI)**.

It combines pressure detection, context-adjusted performance, evidence confidence, recent form, and tactical matchups. This is a historical decision-support tool—not a guarantee of future performance or auction availability.

## Features

- **Official rankings:** Separate top-10 batting and bowling lists, PRI breakdowns, pressure-match counts, and 90% uncertainty intervals.
- **IPL/T20I and phase filters:** Selection-specific evidence and exploratory re-ranking, with official PRI retained for comparison.
- **Connected Pressure Lab:** Adjust pressure thresholds to explore a separate historical scenario leaderboard; filter by four K-means profile groups.
- **Tactical Fit & Matchup Matrix:** Batter splits against fast pace, medium pace, wrist spin, and finger spin; bowler splits against right- and left-handed batters. Splits below 30 balls are flagged as low sample.
- **Practice Auction War Room:** Simulate acquisitions, manage a hypothetical purse, and identify missing tactical roles.
- **Submission support:** Download frozen official rankings as CSV and the methodology PDF. Submission itself is manual.

## Data scope

| Item | Bundled snapshot |
| --- | ---: |
| Source deliveries | 200,999 |
| Analysed deliveries | 193,988 |
| IPL / T20I deliveries | 87,673 / 106,315 |
| Matches analysed | 837 |
| Super-over deliveries excluded | 38 |
| Other-T20 deliveries excluded | 6,973 |
| Eligible batters / bowlers | 53 / 23 |

**Match dates:** 22 January 2022–1 November 2026.  
**Audit reference date:** 14 November 2026. Recent form uses the preceding 365 days; it does not automatically roll forward with today's date.

The raw official pack is not embedded in the repository. Precomputed results are bundled in `src/data/analysis.json` and `src/data/scenario.json`.

## How it works

```text
Official IPL + T20I ball-by-ball data
                ↓
Reconstruct the state before each delivery
                ↓
Estimate chase win probability and detect pressure
                ↓
Adjust performance for match context
                ↓
Apply evidence, recent-form and retirement screening
                ↓
Calculate PRI and uncertainty intervals
                ↓
Top-10 lists, scenario scouting and tactical fit
```

### 1. Pressure detection — explicit rules

**Batting pressure** is any of:
- Second-innings required run rate **strictly above 12** runs per over.
- Second-innings estimated chase win probability **strictly below 30%**.
- Powerplay with at least two wickets already lost.
- Death overs, defined as overs 16–20.

**Bowling pressure** is any of:
- Second-innings estimated defending win probability **strictly below 30%**.
- Second-innings death overs with required run rate within 3 runs per over of current run rate.
- A wicketless powerplay.
- First-innings death overs.

These are chosen research definitions, not universal cricket labels. Match states are calculated **before the delivery**.

### 2. Logistic regression — winning probability

A standardized logistic regression model estimates chase winning probability using required run rate, balls remaining, wickets lost, score, and target.

**Five-fold GroupKFold validation holds out entire matches**, so a delivery's prediction is not trained on other deliveries from its own match. The bundled snapshot records **ROC AUC 0.8905** and **Brier score 0.1345**. These measure historical win-probability performance—not PRI ranking accuracy or future forecasting accuracy.

### 3. Context adjustment — fairer comparison

```text
Batting utility = batter runs − 7 × striker dismissal
Bowling utility = 9 × credited bowler wicket − runs conceded
```

Run-outs are not bowler wickets; byes and leg-byes are not charged to the bowler.

Expected utility is calculated within **format × phase × wickets-lost band × chase-rate context**. Context means are shrunk toward the pooled role mean with **30 pseudo-deliveries**:

```text
Expected utility = (context count × context mean + 30 × pooled mean)
                   / (context count + 30)
Adjusted impact  = observed utility − expected utility
```

Negative adjusted impact means below-context performance, not a negative PRI weight.

### 4. Pressure-Weighted Reliability Index

```math
\mathrm{PRI}=C(0.40Q+0.15U+0.20T+0.15F+0.10E)+(1-C)50
```

```math
C=\sqrt{\frac{N}{N+100}\times\frac{M}{M+30}},\qquad E=100\frac{M}{M+30}
```

| Symbol | Meaning |
| --- | --- |
| Q | Normalized context-adjusted pressure quality |
| U | Normalized uplift over ordinary-context performance |
| T | Percentage of pressure matches with positive adjusted impact |
| F | Normalized adjusted pressure form over the last 365 days |
| E | Pressure-match experience score |
| N / M | Pressure balls / distinct pressure matches |
| C | Evidence confidence, between 0 and 1 |

Q, U, and F use the eligible batting or bowling cohort's mean and standard deviation: `50 + 20 × (value − mean) / standard deviation`, clipped to 0–100. All five weights are positive and sum to one.

Smaller samples pull the composite toward **50**, a neutral reference—not a 50% success probability. Confidence is an evidence factor, not a probability that the ranking is correct.

**Official eligibility:** At least 150 total batting balls or 120 legal bowling balls; 80 pressure balls; 20 pressure matches; five recent pressure matches; positive recent adjusted pressure impact; and no recorded retirement from the relevant playing format. International-only retirement does not automatically exclude IPL participation.

### 5. K-means and whole-match bootstrap

- **K-means:** Four clusters per role from standardized phase-impact features, uplift, and consistency. Groups support comparable-profile scouting; they are **not quality tiers**.
- **Bootstrap:** Resample whole pressure matches 400 times with seed 42, retaining delivery sums and counts. The 5th and 95th percentiles give approximate **90% intervals**. Overlapping intervals indicate rank uncertainty. Cohort scales, ordinary baseline, and confidence remain fixed.

## Understand the three score modes

| Mode | Calculation | Purpose |
| --- | --- | --- |
| Official PRI | Full five-factor formula on combined eligible evidence | Frozen Round 1 rankings and CSV export |
| Format/phase score | Selected pressure-rate percentile, confidence-shrunk toward 50; minimum 30 balls and five matches | Exploratory IPL/T20I or phase comparison |
| Pressure Lab scenario | Reclassifies historical deliveries and recomputes the five-factor formula with fixed official cohort scales | Explore alternative pressure definitions |

**Important:** Filter-specific scores may appear as “IPL PRI” or “T20I PRI” in the table, but use the simpler scoped formula—not the full official PRI.

Scenario rankings use the officially eligible candidate pool and require 80 pressure balls, 20 pressure matches, five recent pressure matches, and positive recent form within the selection. K-means selection filters profiles without changing scores.

Official exports and player-detail PRI remain unchanged during exploration. Scenarios have no bootstrap intervals. Tactical matchups are descriptive and do not alter PRI.

## Distinctive contribution

1. **Pressure-first evaluation** across both innings with role-specific rules.
2. **Context-aware quality and uplift**, rather than overall averages alone.
3. **Evidence-aware scoring** combining ball count, match count, recent form, and experience.
4. **Frozen official rankings alongside interactive historical scenarios.**
5. **Auction-oriented tactical fit** connecting player matchups to missing simulated squad roles.

The individual algorithms are established. The contribution is their **distinctive combination for pressure-reliability scouting and auction decisions**; absolute novelty or “world-first” status has not been established.

## Technology stack

| Layer | Tools |
| --- | --- |
| Web application | React 19, TypeScript, TanStack Start / Router |
| Interface | Tailwind CSS v4, shadcn/ui, Radix UI, Lucide icons |
| Charts | Recharts |
| Tooling | Vite, Bun |
| Offline analysis | Python, pandas, NumPy, scikit-learn |
| PDF generation | ReportLab |
| Tests | Vitest, React Testing Library, Python unittest |

Python runs **offline**, not inside the deployed website. The application consumes bundled JSON; no database, user login, or external model API is required. Watchlists and auction acquisitions are temporary React session state and are lost on reload.

## Run locally

Install a current [Bun](https://bun.sh/) release. Clone this GitHub repository, open its root folder, and run:

```sh
bun install
bun run dev
```

Open the local URL printed by Vite. No private API keys are needed for the existing bundled analysis.

```sh
bun run test --maxWorkers=2
bun run lint
bun run build
bun run preview
```

The production configuration targets Cloudflare through the project's TanStack/Vite tooling; this is not simply a static HTML site for GitHub Pages. Publish changes from Lovable to update the hosted website.

### Asset portability

The methodology PDF and original uploaded packs are referenced through `src/assets/*.asset.json` pointers. Their `/__l5e/assets-v1/...` URLs depend on Lovable's asset hosting and may not resolve on a local or independently hosted copy.

For independent hosting, obtain authorized copies, serve them from your deployment, and update the asset URLs. A source download alone does not include those binary files. Bundled JSON still supports scouting calculations without the raw pack.

## Reproduce the analysis (optional)

Running the website does **not** require Python. Rebuilding analytical outputs does.

From the repository root:

```sh
python3 -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install pandas numpy scikit-learn reportlab
```

Provide an authorized, credential-free CSV directory containing `ball_by_ball.csv`, `matches.csv`, and `competitions.csv` in the original official pack schema:

```sh
python scripts/analyze.py /path/to/approved-csv-directory
python scripts/report.py /path/to/output-methodology.pdf
```

The analysis reads the bundled prior results and retirement registry, then overwrites `src/data/analysis.json` and `src/data/scenario.json`. Back up the frozen submission before deliberately regenerating it. To regenerate only scenario evidence without writing official results:

```sh
python scripts/analyze.py /path/to/approved-csv-directory --scenario-only
```

The report generator does not upload its new PDF or update its asset pointer automatically. Seeds are fixed, but Python dependency versions are not pinned; exact cross-environment reproduction also requires recording dependency versions.

### Tests

```sh
bun run test --maxWorkers=2
python -m unittest discover -s scripts -p 'test_*.py'
```

Tests cover scoring rules and selected application behavior; they do not establish prospective predictive validity or guarantee competition selection.

## Repository structure

```text
src/
  routes/                 Application entry and shared page shell
  components/             Player profiles, Pressure Lab, auction, methodology
  lib/analysis.ts         Official/scoped helpers and auction rules
  lib/scenario.ts         Historical scenario scoring
  data/                   Bundled official results and scenario evidence
  assets/                 Stadium image and hosted-file pointers
  test/                   Frontend and scoring tests
scripts/
  analyze.py              Offline preparation, scoring and uncertainty
  report.py               Methodology PDF generation
  retirements.json        Sourced, scoped retirement registry
  test_analysis.py        Python rule tests
AGENTS.md                 Project architecture guidance
roadmap.md                Project task checklist
```

## Limitations and responsible use

- **Historical, not live data:** No automatic feed for results, injuries, retirements, or auction registration.
- **2027 availability is unverified:** Recent participation is not proof of fitness or eligibility. The retirement registry is not exhaustive.
- **Grouped, not chronological validation:** Out-of-time validation and threshold/weight sensitivity have not been established.
- **Descriptive context correction:** Venue, opponent strength, and cross-format strength differences remain unmodelled.
- **Conditional uncertainty:** Bootstrap intervals exclude eligibility uncertainty and hold several scoring inputs fixed.
- **Heuristic tactical badges:** Missing-role checks describe simulated acquisitions, not an imported official Rajasthan Royals retained squad.
- **Hypothetical auction rules:** ₹120 crore purse, 18–25 players, at most eight overseas players, and a ₹0.3 crore per-slot minimum-squad reserve are practice assumptions—not certified IPL 2027 rules or actual player valuations.
- **No guarantees:** The tool does not guarantee player success, auction results, or Top 5/Top 25 selection.

## Credits and data rights

Analysis and project concept by **Rishendra Ruppa**, developed for the SupeRR Selector Season 2 challenge.

The supplied data remains subject to its provider's terms; access does not imply redistribution rights. No open-source license is currently included in this repository. This is a competition project, not an official Rajasthan Royals product or endorsement.
