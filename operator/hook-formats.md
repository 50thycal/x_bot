# Hook formats

Source: top 0.1% TikTok hooks (Volume Library, 2026-12-03). They delivered 8.4x–11x normal reach
**on TikTok**. On X they are unproven: treat each one as an experiment, tag every post with its
`hook_format`, and let the ledger decide. The weekly review compares formats once each has ≥ 5 posts.

## How to use
- Prioritise formats 1–4. Rotate; don't use the same format twice in a row.
- Test 2–3 variations per format before judging it.
- The bracketed parts get filled from my world: Straitwatch, building games with Claude Code and
  Codex from an iPhone, bot playtesters, this X bot, being a civil engineer who builds software.
- The format sets line 1. `brain/voice.md` still rules: understated, dry, specific, no hype.
  If the format forces a fake or salesy line, drop it.
- Every example below marked ✅ uses only facts in `brain/`. ⚠️ needs a real number or result from me first.

## On-screen style → X
TikTok's "talking head" has no clean X equivalent. Map it like this:

| TikTok | X version | What I have |
|---|---|---|
| Talking head | Short native video of me (face or voice) or a screen recording with my narration | none yet; worth trying |
| Video / skit | Native gameplay clip, captions burned in, muted-friendly | `npm run video` pipeline in `td_cargo_ship`, launch clip in PR #24 |
| Slideshow | 2–4 images in one post | screenshots, Map & Convoy Lab heatmaps |
| Voiceover | Clip with captions | same pipeline |

Native video and images beat text-only for game posts. Set `needs_media: true` when a hook needs a visual.

## The formats (ranked by TikTok multiplier)

### 1. POV: you [relatable situation] — 11x · `pov`
Best as video/skit. Puts the reader inside the moment.
- ✅ "POV: you tap a missile pickup and your main gun turns into a railgun for 15 seconds" (+ clip)
- ✅ "POV: you're a civil engineer and your game has 209 merged pull requests"
- ✅ "POV: your playtesters say the weapons are too much managing, so every button has to go"

### 2. [Thing] before and after [change] — 11x · `before-after`
Best as two images or a split clip.
- ✅ "my game's weapons before and after playtesters said it was too much managing" (buttons → pickups)
- ✅ "the weapon list before and after playtest round 3" (five weakest replaced)
- ⚠️ "this bot's first week vs now" (needs the numbers)

### 3. Day [N] of [chasing a goal] — 9.7x · `day-n`
A series. Needs a real, ongoing goal and a running count. Strongest fit for the launch run-up.
- ✅ "day 1 of getting my iPhone-built game onto TestFlight" (only start it when that work starts; keep the count honest)
- ✅ "day 1 of growing an X account with an AI that has to ask me before every post"
- Rule: if a day is skipped, the next post says so. Never fake continuity.

### 4. If you [situation], [know this] — 9.6x · `if-you`
Direct, useful, one concrete thing.
- ✅ "if you're building a game with Claude Code, have it write bots that playtest it"
- ✅ "if you code on your phone, put the build on a GitHub Actions runner and stop needing the Mac"
  (the iPhone build is *planned* on a macOS runner: phrase it as what I'm setting up, not done)
- Stay in "what worked for me" voice, not "expert says".

### 5. Ranking every [choice] by [tier] — 9.5x · `ranking`
Best as one tier-list image.
- ✅ "ranking all 12 weapons in my game, tier list" (my opinion, from playing it)
- ⚠️ "every weapon in my game ranked by how often the bot playtesters pick it" (needs the sweep data)

### 6. I [did this] and [what happened] — 8.9x · `i-did`
The most natural fit for build-in-public. The result must be real.
- ⚠️ "I let headless bots playtest my game overnight. here's what they broke"
- ✅ "I gave an AI my X account and a rule: it has to ask before every post"

### 7. Why do people [common habit]? — 8.8x · `why-do`
A question that invites replies. Good for the `design` and `community` pillars.
- ✅ "why do tower defense games make you manage six buttons at once?"
- ✅ "why does every mobile roguelite give you three upgrade cards and not two?"

### 8. Nobody tells you [hidden fact] — 8.7x · `nobody-tells`
- ✅ "nobody tells you the hard part of an AI-built game is balance, not code" (my experience, say so)
- ⚠️ "nobody tells you what an X bot costs to run" (+ the real monthly number)

### 9. How to [get the result] — 8.5x · `how-to`
Works as a short thread or a clip. Only things I've actually done.
- ✅ "how I playtest my game without any playtesters" (headless bots, clear rates per map)
- ✅ "how I see where my game is too hard" (launch/damage heatmaps in the Map & Convoy Lab)

### 10. [Item] for under $[price] — 8.4x · `under-price`
The `numbers` pillar. Real costs only.
- ⚠️ "an X growth bot for under $[X]/month" (Grok collector runs ~$0.60–0.80 per collection)
- ⚠️ "a mobile game built for under $[X] in AI subscriptions" (needs my real number)

## Make it worth saving (from @April_Wangtong, 2026-12-05)
Her claim, from her own small account: posts that take off have **bookmarks > likes**, even with few
replies. Replies show buzz; bookmarks show value. Treat it as a hypothesis we test on our ledger
(the metrics job already records bookmarks), not a law.

- **Useful beats about-me.** "I made X" sells the drill; "how to get X" gives the hole. Most posts should
  leave the reader with something they'd hate to lose. Origin/story posts are the exception: they're
  the pinned post and the occasional "why", not the daily diet.
- **Saveable shapes:** comparison tables, step-by-step checklists, a chart with a strong contrast,
  the exact prompt or pipeline, a short how-to clip. Things I have that fit: the bot-playtest setup,
  launch/damage heatmaps, my Claude Code + Codex from-iPhone workflow, the before/after weapon changes,
  real costs.
- **First 3 lines:** lean toward "you" over "I". Challenge a common belief, show a surprising (real)
  number, or offer a clear result. Keep my voice: no "Stop wasting time!" course-seller tone, no
  "100 tools you MUST save" bait.
- **Views → followers:** a post can get 280K views and 11 net follows if nobody can tell who made it.
  Every clip and image carries a small "@50th_ETH" watermark, and the profile (bio, banner, pinned post)
  must say what I do in 3 seconds.

**Example that worked (@coolerwave, 2026-12-06):** a list of 10 tools grouped by job ("the scout",
"the writer", "the editor", "the publisher", "the analyst"), one line each, ending with "Which job would
you hand to a bot?". 947 bookmarks vs 459 likes. Our version: "the AI team behind my game", one line per
job (Claude Code and Codex write it, mostly from my iPhone; headless bots playtest it, heatmaps show where it's too
hard, an AI drafts my X posts and has to ask first). Only list what I actually use. Tag `ranking`.

## Pre-post checklist (30 s, before every original)
1. Has this format worked recently for a small account (ideally with bookmarks > likes)?
2. Are the first 3 lines about the reader, or about me? (Fine if it's an origin post; know which.)
3. Does the hook challenge a belief, show a real number, or offer something useful?
4. Does it fit "the kid who wanted to make games, now building them with AI"?
5. Is there a table, checklist, clip, prompt or number people would hate to lose?
6. Would I save this, or like it and scroll past?
7. If it blows up, does the watermark/profile tell a stranger who I am in 3 seconds?

## Tracking
Ledger field `features.hook_format` = one of: `pov`, `before-after`, `day-n`, `if-you`, `ranking`,
`i-did`, `why-do`, `nobody-tells`, `how-to`, `under-price`, `none`.
