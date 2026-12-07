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

## Project architecture
- Keep official-data scoring in the offline reproducible Python analysis script and bundle its JSON output; this avoids introducing a Python server into the Worker runtime.
- Keep official submission rankings frozen; shared session-state Pressure Lab thresholds drive a separate historical scenario leaderboard using offline-bundled delivery evidence and fixed official cohort scales, never overwriting official PRI or exports.
- Use precomputed format-and-phase evidence for scouting filters without reranking; filter counts and rates must never silently show combined-data evidence.
- Bootstrap whole pressure matches with delivery sums/counts and the same scoring estimator; record retirement sources and exclusion reasons separately from historical performance.
- Keep auction acquisitions and watchlists in React session state, with hypothetical costs explicitly labelled; these are simulations, not persistent user records.
- Preserve uploaded packs and the generated report through asset JSON pointers; keep large binary exports out of source control.
