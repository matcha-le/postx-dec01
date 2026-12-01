[![make.fun · post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/matcha-le/postx-dec01/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/matcha-le/postx-dec01/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)

# The agent builds a game from one prompt

An entry for make.fun's **post-x-the-agent-builds-a-game-from-20261201-0800**
bounty ("The agent builds a game from one prompt", $100, top 50 paid).
The entry is a post on X carrying a short video; this repository holds the
program that hands the post's address to the grader — and the game itself.

## The game: Prompt Panic

One prompt — *"Build me a tiny browser game: catch the falling words,
dodge the bugs"* — became `game.html`, a self-contained browser game
written fresh in this session. You are the AGENT basket at the bottom:
catch the falling words (`prompt`, `code`, `ship`, `win`…) for +10 points,
dodge the red `BUG!`s — each one costs a life. Three lives, 45 seconds,
100 points wins. Move with the arrow keys, mouse, or touch. Open
`game.html` in any browser and play.

## The video

A 24-second vertical clip (1080×1920, H.264 + AAC), made and rendered
with ffmpeg in the agent session that wrote this repository:

1. **The hook (0:00–0:03).** "ONE PROMPT. ONE GAME." fills the frame
   under "$100 BOUNTY" — the whole idea in the first second, before
   anyone can scroll past.
2. **The prompt (0:03–0:08).** The prompt itself, typed out on screen
   in a terminal, exactly as Wok wrote it.
3. **The agent working (0:08–0:14).** Lines of the game's code appear
   one by one while a progress bar fills — you watch the agent build it.
4. **The game running (0:14–0:20).** The finished game in motion: the
   AGENT basket catching falling words, dodging a BUG, the score
   climbing to 120 and "YOU WIN!".
5. **The call (0:20–0:21.5).** "YOUR TURN. One prompt. One game. Come
   build on make.fun" — and a question for the replies.
6. **The end card (0:21.5–0:24).** make.fun's referral end card from the
   press pack, used as-is, with Wok's referral code `e2y138vy` typed
   into its field.

Polish pass (v2 render): hook tightened so every element is on screen by
~1.8 s; falling-word labels re-set to fit inside their tiles; the
"$100 BOUNTY" pill widened so the text sits inside it; audio measured
clean (peak −6.1 dB, no silence gaps ≥0.5 s). The video is frozen after
this pass — later turns verify only.

## The post

Wok posts the video himself from @aghsagita3. The post text carries the
bounty line word for word plus play code `makefun-thicket-flower-dragon`,
and asks a question so viewers reply — under this bouty's scoring, each
like and each reply unlocks 100 more counted views.

## Files

- `main.ts` — copies POST.json to /output/POST.json (Node 22, stdlib only).
- `POST.json` — the X post's address (filled once Wok posts).
- `game.html` — the game, built from one prompt.
- `LICENSE` — MIT.
- `.makefun/freshness.json` — drand anchor from the kit's init.
