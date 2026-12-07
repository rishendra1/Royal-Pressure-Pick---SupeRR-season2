<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

# SupeRR Selector — Project Guidelines

## Purpose

Support SupeRR Selector Season 2: Help Shape Rajasthan Royals' IPL 2027 Auction Strategy — Round 1: Identify the Most Reliable Players Under Pressure. Analyst: Rishendra Ruppa. Select ten batters and ten bowlers using the Pressure-Weighted Reliability Index (PRI).

## Architecture

- Keep official scoring in the offline Python analysis script and bundle its JSON output; do not introduce a Python server into the deployed runtime.
- Preserve TanStack Start file-based routing and its root layout; never edit the generated route tree manually.
- Keep official/scoped helpers separate from historical scenario scoring so their distinct estimators remain clear.
- Keep auction acquisitions and watchlists in React session state; they are temporary simulations, not persistent user records.
- Preserve uploaded packs and the methodology PDF through asset JSON pointers; keep large binary exports out of source control.

## Score modes and integrity

- Freeze official PRI and submission exports during filtering and scenario exploration; regenerate them only for explicitly requested analytical revisions.
- Preserve the five positive-weight components: quality, uplift, consistency, recent form, and experience. Both ball count and distinct pressure-match count must affect confidence.
- Calculate pressure states before each delivery, retaining separate batting and bowling definitions and strict threshold boundaries.
- Use matching precomputed format/phase evidence for scoped counts and rates; never silently substitute combined-data evidence.
- Permit exploratory scoped re-ranking using the existing simpler scoped estimator; distinguish it from full official PRI and retain official PRI for comparison.
- Drive Pressure Lab scenarios from bundled delivery evidence with fixed official cohort scales and selection-specific eligibility; never overwrite official PRI or attach official bootstrap intervals to scenario scores.
- Use K-means groups as profile filters, not quality tiers; group selection must not change scores.
- Bootstrap whole pressure matches with delivery sums/counts and the point-score estimator; document fixed inputs and uncertainty limitations.
- Keep tactical matchup splits and role badges descriptive; they must not alter PRI.

## Evidence and eligibility

- Restrict official analysis to IPL and T20I regulation deliveries; exclude super overs and unsupported competitions.
- Record sourced retirements and exclusion reasons separately from performance; international-only retirement does not establish all-T20 retirement.
- Anchor recent form to the snapshot audit date, not silently to today's date.
- Distinguish total matches, pressure matches, and recent pressure matches in the interface.
- Treat negative adjusted utility as below-context performance, not a negative scoring weight.
- Do not infer confirmed fitness or auction availability from historical participation or missing retirement records.
- Do not claim absolute novelty, guaranteed competition selection, or validated future prediction without evidence.

## Interface and auction

- Preserve the Royals-inspired visual direction, readable layouts, and clear score-mode labels.
- Keep player-detail PRI and exports official even when exploratory rankings are active.
- Show low-sample matchup warnings and honest empty results; never fabricate evidence.
- Centralize auction budget, duplicate, squad-size, overseas, and reserve validation in the existing helpers.
- Label bids, budget rules, and squad gaps as hypothetical; do not imply an imported official retained squad or certified auction rules.

## Checks and documentation

- Add focused tests for changed scoring, thresholds, eligibility, filters, or auction rules.
- Run applicable frontend tests with `bun run test --maxWorkers=2` and Python tests with `python -m unittest discover -s scripts -p 'test_*.py'`.
- Check affected user-visible interactions in the running app; calculation tests alone do not verify displayed behavior.
- Keep README and methodology explanations aligned with their score modes; never report checks that were not performed.
- Verify hosted asset URLs when moving to independent hosting; asset pointers are deployment-dependent.
- Never commit secrets, unauthorized raw data, installed dependencies, or generated build output.
