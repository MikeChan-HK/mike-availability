# Mike's Availability

A public, view-only page showing which days Mike is free, 10:00–21:00 Hong Kong time.
No booking, no text search. Friends look, then message Mike themselves.

## Files

- `index.html` — the whole page. It fetches `data.json` at load and renders from it.
- `data.json` — the availability snapshot the page renders.

## How data.json updates

`data.json` holds one snapshot in this shape, all times ISO UTC:

```json
{
  "asOf": "2027-01-01T16:43:50.688Z",
  "busy": [{ "start": "...", "end": "..." }],
  "publicActivities": [
    { "title": "...", "start": "...", "end": "...", "location": "...", "certainty": "confirmed" }
  ]
}
```

Roy rewrites this file from Mike's Google Calendar on a daily schedule and whenever
the calendar changes, then commits and pushes it. GitHub Pages serves the new file
within a minute or two. The page's small refresh button re-fetches `data.json`
without a full reload, and the "Updated" line shows the snapshot's `asOf` time.

Rules baked into the snapshot and the page:

- A busy interval means something needs Mike in person, or a red deadline, quiz or exam.
  Online and reminder events never become busy intervals.
- Days before 2027-01-07 always show as not free.
- `certainty: "maybe"` activities render as "not yet confirmed".

## Privacy boundary

Only two things ever go into `data.json`: anonymous busy intervals, and public
activities Mike is happy to show with name, time and place. Private event titles,
locations and reasons never enter the file, so they can never reach the page.
Anything not clearly public is treated as private. Before publishing, check the
diff of `data.json` the same way.

## Publish to GitHub Pages

Under Mike's @MikeChan-HK account:

1. Create a public repository, for example `mike-availability`.
2. Push `index.html`, `data.json` and this README to the `main` branch.
3. In the repository, open Settings, then Pages.
4. Set Source to "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
5. The site appears at `https://mikechan-hk.github.io/mike-availability/`
   (exact casing follows the account and repository name).

Data updates after that are just commits to `data.json` on `main`.
