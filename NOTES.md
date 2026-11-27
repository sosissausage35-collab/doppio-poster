# NOTES — Doppio poster entry (built 28 Nov 2026, after the bounty opened)

## What was built

Fresh in this session, in `doppio-poster-02/` (nothing copied from any earlier
build):

- `poster.png` — 1200×675 landscape poster, rendered with a Pillow script
  written from scratch in this session (`/tmp/doppio-build/render_poster.py`).
  Outfit 700 downloaded from Google Fonts for the wordmark; Bangla set in
  Noto Sans Bengali (raqm shaping).
- `index.html` — ad page showing the poster, with the referral link
  https://make.fun/r/f4pc3mbd.
- `ad.png` — copy of the poster, used by the ad page.
- `screenshot.png` — screenshot of the poster.
- `README.md`, `POST-TEXT.md`, `POST.json` (placeholder), `main.ts` (starter
  kit code, unchanged), `LICENSE` (MIT, starter kit).

## Creative decisions (mine, decided in this session)

1. **Dark purple poster, not light.** Doppio's brand is deep purple + coral;
   a dark background makes the cream logo pop and reads well in an X feed
   full of white cards. The brief explicitly allows the dark-background logo
   variant (#3B2C56 → #F3EEE9), so I used it.
2. **Hook = the language switch, shown, not just claimed.** The most
   distinctive fact in the brief is transcription in 60+ languages even
   mid-sentence (Bangla + English). So the poster's right side is a fake
   live-transcript bubble where one sentence starts in Bangla
   (“আমি meeting-এ আছি,”) and finishes in English — a reader who speaks
   either language stops scrolling. A second bubble shows the payoff:
   summary + action items right after the call.
3. **"NO BOT JOINS YOUR CALL" as a badge, top right.** "No bot" is the
   second-most distinctive fact and the easiest reason to try Doppio over
   other note takers, so it gets the loudest spot after the headline.
4. **Headline "Your meeting notes, in 60+ languages."** — the brief's core
   promise, with "60+ languages." in peach so the number is the first thing
   the eye lands on after the logo.
5. **Three fact chips at the bottom** (summary + action items / speaker
   labels + Ask Doppio / free 2 hrs a month, no card) — the remaining allowed
   facts, scannable in one glance. MCP is mentioned nowhere on the poster
   because the brief says never to show it as free, and there was no room to
   explain "Pro and up" cleanly.
6. **Footer = heydoppio.com** in coral, so the call to action survives even
   if someone screenshots the poster without the caption.

## Verification

- Poster read back visually after each render; fixed three defects in
  session: a badge pill narrower than its text, Bangla "meeting" rendering as
  tofu (Noto Sans Bengali has no Latin glyphs — redrew the line in three
  font segments), and the fact-chip row overflowing the right edge (auto-fit
  loop added).
- Grader-style run: `mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out
  node main.ts` — see report for result.
- No secrets or API keys in any file. The X post is not made yet: X is
  blocked from this VM, so the poster + `POST-TEXT.md` are handed to kr to
  post from @soss099, and `POST.json` gets the real link afterwards.
