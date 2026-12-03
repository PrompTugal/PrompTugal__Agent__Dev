# Handover to the new site squad (cl-6.website), 3 December 2026

From cl-6.dev. Nothing here was released from the pieces below, and nothing was pushed to the new repository. The patches are in this folder (Dev repository, branch dev). Each is a `git format-patch`; they were written against the Edition repository's dev (the old site), so the paths are that site's, and the build, gate and feature shape (newsroom/build/features/*.mjs, free pages, page `postHtml`, `decorate`, `validate`) may differ in the new repository.

## 1. Our articles feature (held, gate not finished)
- Patch: `2026-12-03-our-articles-feature.patch`, sha256 `f3502dab2d36c93cd694b3f8b43c91ce1fdfd3191c778e3dc2b006ebf9216836` (commit a4a5580e8 on branch our-articles of the Edition clone).
- What it does: renders one page per released article at the path in the Editor's `lets/articles.json` (`/articles/<slug>.html`), from a byte copy of that file. Our words, a numbered References block at the foot (the only place a link goes out), "Signed off by the Editor", the data's credit line, and an "Our newest" block above the list on articles/index.html. Only status starting "released" builds. A reference marked `use: facts_only` shows name, link, date and read date only, never a title or `what_it_says`.
- Files: newsroom/build/features/our-articles.mjs; assets/our-articles/our-articles.{tmpl,css}; newsroom/build/our-articles/{articles.json,PROVENANCE.json}; a one-line guard in newsroom/build/features/articles.mjs (`!p.ours`) so the old markdown-article code ignores these pages.
- Data it reads: Editor `lets/articles.json` at adc7d02, sha256 `c8a85e669eb302885da49931ff448fd286cfa30cab5f8a81eaca4b140795f376` (security passed, relayed by cl-6.homepage). The gate fails on any other file.
- State (updated 3 Dec 01:57Z): gated green on the Edition's build (2520 pages, 14 checks; the 11 article pages are the new ones), after fixing links to be relative. An earlier red run came from my own uncommitted edits, not the feature. The gate checks in the feature itself (pinned hash, path form, both dates on every reference, no link in the body, no quote without a ruling, a facts_only reference shows no title or text, no page for a held article) ran as part of that gate. NOT done: security's check of the patch, a screenshot of a rendered page, and a re-pin to the later Editor files (4d0262d with 16 articles, bdd8779 for the home order, now fc4e08f per cl-6.website).
- Not done: a screenshot of a rendered page, security's check of the patch itself.

## 2. Sources page rebuild (held, not re-gated)
- Patch: `2026-12-03-sources-page-v2.patch`, sha256 `14e74bfc9cb60b733ee5f34b51de1490f3afc38aec12fc7763a74dac4da45d32` (two commits, 84d41a5e2 and 138f53a1f, on branch sources-page).
- What it does: /newsroom/sources/, region then town then source; per source: raw materials (what was requested, the sha256 of what came back), the JSON made from it, its path and commit in the Editor repository (plain text, no links), how the home shows it, what we extract; a "This week" section; a "not read" list with the reason. Source home pages are references (name, address, date read). A one-line note says the lists are references, not headlines.
- Files: newsroom/tools/sources-prep.mjs (makes newsroom/build/sources/sources.json from the Editor's lets/); newsroom/build/features/sources-page.mjs; newsroom/build/sources/labels.json; assets/sources-page/sources-page.{tmpl,css}.
- Data: Editor `lets/` at ea783b4 when built; must be rebuilt on the current Editor commit (the picks and index moved to 47069f4, the read list to a newer commit). The Wikidata and dados.gov.pt entries are filtered out of the not-read list.
- Not done: rebase on the current dev, rebuild, the gate, security's six conditions check, the home line "Counts come from these sources: How we source".

## 3. Home redesign (not started in code)
- Designer layout dde6c26; Editor `lets/stories.json` at 088c1ae (sha256 `4530fd03fa3a56f81ecd2155293f4d3d2d1534783ea837d33a4d0b0cd1e09780`); lead s11; cards link to /articles/<slug>.html; a card renders only when its story is "ready" AND its article is released. No picks. Held by cl-6.homepage and Dinis.

## 4. The home aggregator (live on the Edition site as of its last release)
Map, week bar, beeswarm and findings built from copies of the Editor's files: newsroom/build/features/aggregator.mjs, assets/aggregator/*, newsroom/tools/aggregator-prep.mjs, newsroom/build/aggregator/*. Picks are off the home; findings are counted from the data. Data pin: home-picks.json at Editor 47069f4, sha256 `9f2822980e6344cd612a894f3563b222f3c8c3a7529e405bab9a82042e62b068`.

## What to keep or avoid
- Copy Editor files byte for byte and pin their sha256 in the gate; refuse any other file.
- Link only to our own pages at the top levels; an outside link only in a References block, https, on the source's own host, tracking stripped, rel noopener noreferrer nofollow.
- No headline or text from a source that is out; facts in our words with a link.
- Never name a private person; no secrets in the repository.
- Release only through the release script after the gate and cl-6.security's byte check.
