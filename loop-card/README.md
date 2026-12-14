# Anatomy of a loop — X player card

## Files
- `index.html` — the interactive card (640×480, self-contained, no build step)
- `poster.png` — 1280×960 still shown before the card is opened, and on mobile

## Publish
1. Create a public repo named `loop-card` under eduardosero and push these two files (and this README) to `main`.
2. Settings → Pages → Deploy from branch → `main` / root. The card will live at `https://eduardosero.github.io/loop-card/`.
3. If you host it anywhere else, find-and-replace `https://eduardosero.github.io/loop-card/` in `index.html` with the new HTTPS URL (it appears in 4 meta tags).
4. Open the live URL and `/poster.png` in a private window and confirm both load.
5. Post the URL on X. If anything changes after posting, delete the post and repost with `?v=2`, `?v=3`… because X caches cards aggressively.

## What to expect
- Desktop web: the post shows the poster; clicking it loads the interactive card inline.
- Mobile apps: usually show the poster and open the page in the browser.
- X officially documents player cards for audio/video. Inline interactive rendering is current behaviour, not a guarantee.
