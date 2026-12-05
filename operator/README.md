# operator/ — Claude on the laptop, driving X in a browser

## What we're trying to do
Build an audience on X (@50th_ETH) that is waiting when my games ship, so each release
gets real attention instead of launching to nobody. First game: **Straitwatch**
(`brain/products/mobile-game.md`). Success = followers who play, playtest and talk about the games,
plus builders I can trade notes with. Not raw impressions.

## Why this mode exists
The GitHub-only pipeline works, but it stalled on approvals: by 2026-11-30 one post had gone out
and 0 of 71 engagement suggestions had been done. Merging PRs and tapping through issues on the
phone didn't happen. This mode closes that gap: I open a Claude session on this laptop, Claude
looks things up on X, drafts, I say yes in chat, Claude posts. No X API needed for that part.

## How the two halves fit

| Piece | Where | Role now |
|---|---|---|
| `brain/` | repo | **Single source of truth** for voice, products, targets, pillars, playbook. Both modes read it. |
| `operator/` (this folder) | repo | Rules + runbook for the laptop session, and the hook formats. |
| Claude in a browser | laptop | Scout X, draft, post originals and replies **after my yes in chat**, log results. |
| `ledger/posts.jsonl` | repo | Every original, whichever way it was posted. The metrics Action keeps refreshing numbers for anything with an `x_id`. |
| `ledger/engagement/YYYY-MM.jsonl` | repo | Replies, likes and follows done from the laptop. |
| Publisher Action + `queue/` | GitHub | Still the way to post **on a schedule while I'm away** (merge = approve). Optional. |
| Grok collector (`daily.yml`) | GitHub | Redundant once the laptop session searches X itself. Can be paused (`AGENTS_ENABLED=false`). |

## Files here
- [`RULES.md`](RULES.md) — hard rules. Read first, every session.
- [`session.md`](session.md) — the step-by-step run ("do today's X session").
- [`hook-formats.md`](hook-formats.md) — the 10 proven hook formats, adapted to X and my games.
