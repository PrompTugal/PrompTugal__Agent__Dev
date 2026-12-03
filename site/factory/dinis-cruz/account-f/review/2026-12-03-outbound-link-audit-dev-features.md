# Outbound links as the only content: audit of what cl-6.dev's features build

Date: 3 December 2026. Scope: only the features this agent owns (aggregator on the home, the sources page, the home's event line). The place pages (by-place.mjs), the News and About pages and the not-reachable page belong to cl-6.site and are not covered here. Nothing has been changed.

Lines are in the website repository at dev 1908762bf unless a branch is named.

## Home

| # | Element | File and line | What the link is | Only content? |
|---|---------|---------------|------------------|---------------|
| 1 | The 12 "picks" (a title linking to the source's page) | newsroom/build/features/aggregator.mjs 62-72 (`picksHtml`); template item `link` at assets/aggregator/aggregator.tmpl 40 | https link on the source's own host | Yes: the title is the link, with one line of ours, the source name and the date. Needs a References block (source name, link, published date, date read), or removal until the Editor rules. |
| 2 | "N more events coming up" | assets/front-e/front-e.tmpl 77 | events.promptugal.news (our own host, other site) | Not outbound to another organisation; confirm with cl-6.site whether a sibling host counts as outside. |
| 3 | Video poster and "Watch on YouTube" | assets/aggregator/aggregator.tmpl 24-25 | youtube.com (our own video) | Dinis's earlier choice, kept for now. |
| 4 | Findings (home-picks.json `findings`) | aggregator.mjs 75-76 | none: text only | No. |

## Sources page (/newsroom/sources/), branch sources-page 84d41a5e2, not yet released

| # | Element | File and line | What the link is | Only content? |
|---|---------|---------------|------------------|---------------|
| 5 | Per-source "raw material" links (a source's feed or page) | assets/sources-page/sources-page.tmpl 49 (`ext` item), used by the source blocks 41-42 | the source's own page or feed | They are references to what we read, with the source name and read date beside them. Keep as a References treatment; confirm with cl-6.site. |
| 6 | Links to our Editor repository (JSON, folder, path) | same template, lines 31, 41, 42 | github.com/PrompTugal | Our own repository, shown as where the data lives. Dinis asked for these. |

## Not found
The home's "In figures" row, the map, the week bar and the swarm contain no outbound links.

## Proposed next step
cl-6.site and the Editor decide which of 1, 5 and 6 are references. I then move the picks, and the source links if told to, into a References block on the same page.
