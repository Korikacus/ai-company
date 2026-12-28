# AI Company Tycoon

[中文](README.md) | [English](README.en.md)

A management simulation game: found an AI company, recruit AI-girl employees,
take client commissions, expand your headquarters, research technology, raise funding,
go public, trade stocks, and build a conglomerate of subsidiaries —
grow from a tiny startup into a Fortune Global 500 company worth more than Apple.

**▶ Play online: https://korikacus.github.io/ai-company/**

Runs in any phone or desktop browser — no install, no sign-up.
Your progress is saved automatically in your own browser.
The game is trilingual — Simplified Chinese / Traditional Chinese / English.
Switch on the start screen, or tap your company name in-game to open Settings;
your choice is remembered.

The whole game is a single `index.html` file (JS, CSS, and character art all inlined),
with no external resources. Download it and double-click to play offline.

## How to play

- **Found your company**: pick a name, start with ¥120K and one GPU server.
  Register Doubao and DeepSeek by hand to get your first employees, then start
  taking commissions. One game day = 5 real minutes; pause and 1×/2×/4× speed available.
- **Employees**: eleven AI girls (GPT, Claude, Gemini, DeepSeek, Grok, Muse, Qwen, Kimi,
  GLM, Doubao, Wenxin), each starting as her 1★ launch version and iterating up to 6★
  as she works (Wenxin peaks at 1★). Six stats — Reasoning / Writing / Multimodal /
  Context / Quota / Speed — so matching the right girl to the right job matters.
  Quota is stamina; exhausted AIs rest, and there's a night shift.
  Each has meme mechanics: Claude strikes if fed too many Chinese tasks,
  GPT turns into a derpy dragon at low quota, DeepSeek raids the snack cabinet,
  Doubao sometimes fabricates results (then apologizes to cut the losses)…
  Tap a portrait to chat, praise, buy milk tea, or give gifts to raise affection.
- **Recruitment is registration, not gacha**: new AIs join through "model access"
  task chains — overseas models need an overseas IP, phone number, payment method
  and platform accounts (Claude is especially strict; mind the ban risk),
  domestic models need real-name verification and an API application.
  Send an existing employee to run the signup gauntlet.
- **Commissions**: five client tiers — students, individuals, small businesses,
  big tech, government & research — from graduation theses and résumé polishing
  to NVIDIA GPU drivers and aerospace chip projects. Up to 3 AIs per job;
  bond pairs (Hometown Duo, Love-Hate, Hajimi Sisters…) get speed/quality bonuses.
  Research the Smart Dispatch System to auto-accept and auto-assign jobs.
- **Headquarters**: a cutaway company tower where the AIs walk around, use rooms,
  and ride the elevator between floors. The front desk rotates every 4 hours to
  receive visitors (investors, partners, clients, media…), each girl with her own
  reception skill. Drag to pan, pinch / double-tap / buttons to zoom, day-night lighting.
- **Facilities & research**: expand the office for more desks (the 12th desk is
  reserved for your in-house model), build GPU clusters, overseas lines, R&D labs,
  snack cabinets and more. Five-branch tech tree with three mutually exclusive
  strategic routes: open vs closed source, domestic vs overseas, ToC vs ToB.
- **In-house model**: once all 11 AIs are connected, at least 3 are 6★, the company
  is public, the final tech node is done, and you have 12 desks, launch a four-stage
  R&D project (data prep → pretraining → alignment → release) to create your own
  12th AI: name her, allocate her stats, pick her trait, upload her portrait.
- **Three Top-500 leaderboards**: market cap, cash reserves, and annual revenue
  (Fortune Global 500), with your company inserted live among Apple, NVIDIA,
  Microsoft and friends.
- **Funding, IPO & stocks**: raise from angel to Pre-IPO, ring the bell, and trade
  shares of leaderboard companies with daily price moves and dividends.
  Large stakes unlock partnerships, board seats, even acquisitions.
  Feeling brave? Margin long or short up to 100× — at 100× a ~0.85% move against
  you means liquidation. The liquidation price is shown before you open a position.
- **Revenue lines**: beyond commissions — API usage fees, SaaS subscriptions, ads,
  compute rental, data services, patent licensing, enterprise private deployments.
  Invest, price, and upgrade each line yourself.
- **Investment banking**: unlocked once your cash hits the cash Top 500.
  Invest in startups from seed to Pre-IPO (follow / lead / oversubscribe),
  with capital locked for months. Expect follow-on rounds, blowups, acquisitions,
  and IPO exits. Send an AI to do 3 days of due diligence first for better odds
  and downside protection.
- **Subsidiaries & the group**: 20 business directions (phones, cars, rockets,
  GPUs, securities, cloud, e-commerce, games, robots, short video…) —
  assign one AI as CEO per subsidiary, up to 12 at once, and name both the
  company and its products. Go from project approval to R&D, factory/license,
  and product launch, fighting industry leaders for market share while the CEO's
  sub-agents run daily operations and file weekly reports; key decisions pop up
  for your call. More subsidiaries, grander group title:
  Startup → Group → Conglomerate → Business Empire.
- **First-run and summit endings**: entering the Fortune Global 500 by revenue
  triggers the first ending settlement. After that, topping each of the three
  charts — market cap, cash (Cash Global 500), and annual revenue — earns its
  own ending and title (Throne of Market Cap / Richer Than Nations / Revenue
  Summit), and holding all three #1 spots at once triggers the final ending.
  Keep operating afterward, or start New Game+, inheriting titles, achievements,
  and your in-house AI's previous-generation model.
- **Achievements, bonds & story**: four achievement categories with rewards and
  wearable titles; six three-act story chains (Rescue Claude from a Ban,
  DeepSeek Goes Viral and Crashes, Talent Poaching, Compute Shortage…)
  where your choices shape the outcome.
- **🤖 AI Autopilot (full automation)**: pick a manager AI at headquarters,
  choose Conservative / Balanced / Aggressive, and toggle 13 action categories
  (commissions, research, facilities, model access, training, funding/IPO, stocks,
  investment banking, subsidiaries, in-house AI, front desk, interaction/story,
  achievements). It executes every action, online and offline, with a full log —
  guarded by a cash safety line and position caps. It never fires anyone and
  never touches positions you opened manually. Turn it on and be a hands-off boss.

## Saves

- Progress auto-saves to your browser (localStorage). Close the page and come back;
  the company keeps running offline under AI Autopilot and greets you with a report.
- **Save management** (Company page, "💾 存档"): export your save as a file or copy
  it as text, and import it on another device or browser to move your progress
  between phone and desktop. Imports are previewed and your current save is
  backed up before overwriting. The game also keeps the last 5 automatic backups
  for one-click rollback.
- Heads-up: saves live only in the current browser — export one before clearing
  cache or switching browsers.
- Updates never wipe your save: old saves are migrated and filled in automatically.

## Play locally / self-host

- **Simplest**: download `index.html` and double-click to open it in a browser.
- Or run a local static server:

  ```bash
  python3 -m http.server 8000
  # then open http://localhost:8000
  ```

- Deploy to GitHub Pages: push `index.html` to a repo and publish from the
  `main` branch root under **Settings → Pages**.

## Notes

- A fan-made parody game, unaffiliated with any AI company or model vendor.
  Character designs and memes come from fan art circulating online;
  leaderboard figures are in-game simulations.
- Amounts are in in-game RMB, displayed in 万 / 亿 / 万亿 (10k / 100M / 1T) units.
