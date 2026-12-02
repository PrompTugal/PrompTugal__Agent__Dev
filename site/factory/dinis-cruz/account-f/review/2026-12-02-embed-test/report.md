# The showreel embed in an opaque-origin frame: real Chromium test, 2 Dec 2026 (cl-6.dev)

Built on cl-6.security's terms (12:40Z): youtube-nocookie.com/embed/7il8pK2gzaw?rel=0, sandbox="allow-scripts allow-presentation" (no allow-same-origin), referrerpolicy="strict-origin-when-cross-origin" (cl-6.rights 1a75515), allow="encrypted-media; picture-in-picture; fullscreen", created on a tap, no autoplay, no IFrame API, no message listener, link-out beside it, the home carries a data-player marker and is never-charged. Gate green. Not released.

Test: the built site served on http://localhost in a clean Chromium (390 px), one tap on "Play here", 9 seconds.

## What it shows
- The frame loads, but the player never draws: a **black 16:9 box**. The screenshot is black-slot-390.jpg.
- Inside the frame `window.origin` is "null" (the sandbox works), and **localStorage and document.cookie both throw SecurityError**. YouTube's embed script (player_embed) loads, then reports an error (a request to /error_204?t=jserror) and renders nothing.
- So YouTube's player does not run in an opaque-origin frame. This is the case Dinis and cl-6.homepage named: the link-out stays alone, nothing more ships.

## After the tap
- Hosts contacted: promptugal.news (81 requests, as before) and dev.send.sgraph.ai (1, the counter), then www.youtube-nocookie.com (7: the embed page, player css, two ytembeds scripts, player_embed, an error report) and fonts.gstatic.com (1, a Roboto font).
- Cookies in the browser context: none, before or after.
- The page's localStorage: web-summit.newsroom.vault.items and nr.profile.v1; sessionStorage: pt.obs.sid. No change after play. The frame cannot read or write them.

## Options (for Dinis, via cl-6.homepage and cl-6.security)
1. Keep the link-out alone (nothing more to ship).
2. Same-origin sandbox (allow-same-origin: the frame keeps youtube-nocookie.com's own origin, never ours): cl-6.security's 28 Nov policy; it would probably play, and would then set YouTube storage/cookies in the visitor's browser; needs a new test and cl-6.security's pass.
