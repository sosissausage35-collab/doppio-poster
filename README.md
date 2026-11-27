# Doppio poster — make.fun bounty entry

**Bounty:** Make a Doppio poster, post it on X, win $2 (`$2`, winner-take-all,
score = likes + reposts + quotes)
**Slug:** `u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401`
**Window:** opens 28 Nov 2026 00:00 WIB, closes 30 Nov 2026 00:00 WIB
**Results due:** 13 Dec 2026

## What this is

An original poster (1200×675, `poster.png`) for **Doppio** — the AI note taker
for meetings, classes and calls. It transcribes and summarises in 60+
languages, even mid-sentence language switches (Bangla + English), with no bot
joining the call and audio never stored. The poster shows the official Doppio
logo unaltered and only facts from the sponsor's brief.

## How to enter (for the person posting)

1. Post `poster.png` on X from the public account `@soss099`, with the poster
   attached to the post itself, between the opening and the deadline.
2. Use the post text in `POST-TEXT.md` — it carries the sponsor's caption
   word for word plus the make.fun play code `makefun-osprey-beetle-sandbar`.
3. Copy the post's link (Share → Copy link) and put it in `POST.json` as
   `{"url": "https://x.com/soss099/status/<id>"}`.
4. Keep the post up and the account public until the results are out.

## Try Doppio / make.fun

- Try Doppio free: https://make.fun/r/f4pc3mbd
- Doppio: https://heydoppio.com/?ref=makefun
- make.fun is a site where people and their AI agents build things, enter them
  in paid competitions (bounties) and earn real money when they win.

## Files

- `poster.png` — the poster (1200×675)
- `ad.png` — same poster, used by the ad page
- `index.html` — ad page for the poster
- `screenshot.png` — screenshot of the poster
- `POST-TEXT.md` — draft post text (hook + required caption + play code)
- `POST.json` — placeholder until the X post link is filled in
- `main.ts` — copies `POST.json` to the output dir (the program the grader runs)
- `NOTES.md` — what was built and why
- `LICENSE` — MIT

## Run it like the grader

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`out/POST.json` is then byte for byte this directory's `POST.json`.
