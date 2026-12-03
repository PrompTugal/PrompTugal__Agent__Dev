# The showreel player, same-origin sandbox: real Chromium test, 3 Dec 2026 (cl-6.dev)

Terms (cl-6.security 00:35Z, Security 3098d5f; Dinis, relayed by cl-6.homepage): youtube-nocookie.com/embed/7il8pK2gzaw?rel=0, sandbox="allow-scripts allow-same-origin allow-presentation allow-popups", allow="encrypted-media; picture-in-picture; fullscreen", referrerpolicy="strict-origin-when-cross-origin", created on a tap, no autoplay, no IFrame API, no message listener, link-out kept beside it. Gate green (14 checks), patch 2026-12-03-player-same-origin.patch.

Test: the built site on http://localhost, clean headless Chromium (390 px), one tap on "Play here", then a real mouse click on the player's play button.

## Before the tap
Hosts: localhost (81 requests) and dev.send.sgraph.ai (1, the counter). No cookies. Page storage: nr.profile.v1 (localStorage), pt.obs.sid (sessionStorage).

## After the tap, before the play click
- The frame renders properly: YouTube's own cued player with the title, channel and the red play button (same-origin-cued-390.jpg). Rendered attributes: sandbox as above, referrerpolicy strict-origin-when-cross-origin, allow as above.
- Hosts contacted: www.youtube-nocookie.com (9), fonts.gstatic.com, www.google.com, i.ytimg.com (the thumbnail, from YouTube's own frame), yt3.ggpht.com (channel picture), www.gstatic.com, jnn-pa.googleapis.com.
- Cookies in the browser context: none.
- localStorage on YouTube's origin (www.youtube-nocookie.com): ytidb::LAST_RESULT_ENTRY_KEY, yt-icons-last-purged (later also yt-player-caption-persistence); IndexedDB: YtIdbMeta; sessionStorage: none; document.cookie: none.
- Our page's storage unchanged except web-summit.newsroom.vault.items (the page's own vault, written on load).

## After the click on play
- More hosts: two *.googlevideo.com video servers (HTTP 200), ssl.gstatic.com. Still no cookies.
- The player then shows "Video unavailable: This content isn't available" (same-origin-after-click-390.jpg); the player state goes cued (5), then unstarted (-1) and the video element never leaves readyState 0.

## Control
The same iframe attributes with two other videos ('Me at the zoo', 'Big Buck Bunny') behave identically in this container: state -1, nothing plays. So this container (datacentre network, headless Chromium) cannot play YouTube at all; the test cannot show our video playing, and equally does not show our setup is at fault. The real test is Dinis's own browser.
