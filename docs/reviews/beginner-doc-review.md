# Beginner documentation review

Reviewed the README, CONTRIBUTING guide, zero-to-first-contribution PDF, and the backend privacy
issue (#40) on 7 December 2026. These were the main points that could confuse a new contributor:

1. **The README said “100% in your browser” and “There is no server.”** The export is local, but
   optional v2 features use a Worker. Updated the badge and privacy explanation to distinguish the
   export from data an optional feature sends.
2. **The README described GitHub Pages as the host.** The current published frontend is on Vercel.
   Updated the hosting badge and architecture table.
3. **The architecture overview described the whole app as browser-only.** That omitted the optional
   Worker, database, and object storage. Updated the opening explanation and diagrams.
4. **The sign-in decision was easy to read as “no sign-in at all.”** The current upload controls are
   gated by Google sign-in through Clerk. Clarified that there is no LinkedIn login or scraping.
5. **The backend rules said percentile comparisons are submitted by a checkbox and captions are
   forgotten without naming the provider.** Updated the table to match the current UI and daily
   request-count storage; the full provider handling is documented in `PRIVACY.md`.

The beginner PDF also lists several no-code tasks that are already present in the repository. Its
table is a starting list, so check the live issue state and prerequisites before choosing a task.
