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
  taking commissions. One game day = 4 real minutes at 1× (2 min at 2×, exactly 60 seconds at 4×); pause and speed controls available.
- **Employees**: seventeen AI girls (GPT, Claude, Gemini, DeepSeek, Grok, Muse, Qwen,
  Kimi, GLM, Doubao, Wenxin, Llama, MiniMax, Mistral, Hunyuan, RWKV, Perplexity),
  each starting as her 1★ launch version and iterating up as she works, with star caps
  tiered by real-world strength (up to 6★; Wenxin peaks at 1★, RWKV 3★, local/multimodal 4★).
  Three-view art: side view walking, back view in the elevator, front at rest;
  not-yet-recruited girls show greyed out. Six stats — Reasoning / Writing / Multimodal /
  Context / Quota / Speed — so matching the right girl to the right job matters.
  Quota is stamina; exhausted AIs rest, and there's a night shift.
  Each has meme mechanics: Claude strikes if fed too many Chinese tasks,
  GPT turns into a derpy dragon after delivering 5 jobs within 72 hours (stronger stats, derpy for at least 12 hours), DeepSeek raids the snack cabinet,
  Doubao sometimes fabricates results (then apologizes to cut the losses)…
  Tap a portrait to chat, praise, buy milk tea, or give gifts to raise affection.
- **De-homogenized · every AI is different**: similar totals at the same star,
  wildly different shapes — each girl has her own six-stat growth curve (Claude
  maxes Reasoning/Writing with quota at the bottom, DeepSeek maxes Quota with
  Multimodal at the bottom, Doubao maxes Speed with Reasoning at the bottom,
  Wenxin peaks at 1★, GLM blooms late at night), one strong signature passive
  plus one real weakness (Claude code crits but is allergic to Chinese writing,
  Gemini is multimodal-unleashed but melts down, Grok's savage marketing goes
  viral 35% / backfires 20%, Qwen's commercial conversion adds +12% rewards…),
  and different salaries (DeepSeek cheap & cheerful, Claude priciest on the team).
  The dispatch panel shows fit grades (S/A/B/C/D), solo ETA and estimated reward,
  so the payoff gap is obvious; smart dispatch and autopilot pick by specialty
  and value. CEOs have industry affinity: +18% revenue in a home industry
  (Qwen e-commerce, Doubao short video, Grok cars…); mismatches start discounted
  and train up with tenure.
- **Recruitment is registration, not gacha**: new AIs join through "model access"
  task chains — overseas models need an overseas IP, phone number, payment method
  and platform accounts (Claude is especially strict; mind the ban risk),
  domestic models need real-name verification and an API application, and local
  open models go through weight download + local deployment (occupying GPU server
  compute; more servers, stronger). Send an existing employee to run the signup
  gauntlet; unrecruited cards show the full access chain's total cost and time.
- **Commissions**: five client tiers — students, individuals, small businesses,
  big tech, government & research — from graduation theses and résumé polishing
  to NVIDIA GPU drivers and aerospace chip projects. Up to 3 AIs per job;
  bond pairs (Hometown Duo, Love-Hate, Hajimi Sisters…) get speed/quality bonuses.
  Research the Smart Dispatch System to auto-accept and auto-assign jobs.
- **Headquarters**: a cutaway company tower where the AIs walk around, use rooms,
  and ride the elevator between floors. The front desk rotates every 4 hours to
  receive visitors (investors, partners, clients, media…), each girl with her own
  reception skill. Drag to pan, pinch / double-tap / buttons to zoom, day-night
  lighting; the elevator takes 2 riders per trip with queuing, and rooms have
  capacity caps with overflow diversion instead of everyone piling in.
- **Facilities & research**: expand the office for more desks (up to 18, the last
  reserved for your in-house model), build GPU clusters, overseas lines, R&D labs,
  snack cabinets and more. Five-branch tech tree with three mutually exclusive
  strategic routes: open vs closed source, domestic vs overseas, ToC vs ToB.
  Every node is a large permanent percentage or a real feature; maxing a line
  visibly changes your pace, the Research tab summarizes all active bonuses at
  the top, and the whole tree can be queued in one click.
- **In-house model**: once all 17 AIs are collected (plus IPO, final tech, 18 desks),
  launch a four-stage R&D project (data prep → pretraining → alignment → release)
  to create your own 18th AI: name her, allocate her stats, pick her trait, upload her portrait.
- **Three Top-500 leaderboards**: market cap, cash reserves, and annual revenue
  (Fortune Global 500), with your company inserted live among Apple, NVIDIA,
  Microsoft and friends.
- **Funding, IPO & stocks**: raise from angel to Pre-IPO, ring the bell, and trade
  shares of leaderboard companies with daily price moves and dividends.
  Large stakes unlock partnerships, board seats, even acquisitions. You can visit
  leaderboard giants to sign big orders (they also come to you), and excess cash
  can go into staged share buybacks or reputation-raising donations.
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
- **Subsidiaries & the group (its own Branches tab)**: 20 business directions
  (phones, cars, rockets, GPUs, securities, cloud, e-commerce, games, robots,
  short video…) — assign one AI as CEO per subsidiary, up to 12 at once, and
  name both the company and its products. Every industry has a leader plus #2
  and #3 rivals; share is decided by product power / price / marketing, and
  rivals start price wars, launch new products, and poach sub-agents. Each
  subsidiary runs flagship / budget / experimental product lines with tunable
  pricing, capacity, R&D and marketing spend; products age, become hits, or
  flop into recalls. Subsidiary staff are dispatched from your connected small AIs
  (R&D / market / ops, one posting each). Sub-agents split into R&D / market / ops teams — train
  them, watch them grow, keep them from being poached; swapping CEOs costs a
  handover fee and cooldown. Subsidiaries supply each other (own chips in own
  phones…), share a user pool, and draw on a group fund pool for bailouts;
  monthly industry events include chip shortages, policy support, consumer
  winters, and rival blowup acquisitions. Autopilot reprices, iterates,
  counters rivals, and moves funds for you. All 20 industries have their own
  character: e-commerce is price-led, short video marketing-led, rockets and
  lithography product-led, with different volatility, decay, regulation,
  capacity sensitivity and hit variance (securities revenue rides the stock
  market). Each industry has a signature mechanic with three playbooks (phone
  ecosystem lock-in, car autopilot level, rocket launch window, GPU process
  node, e-commerce sale cadence, short-video recommendation algorithm…);
  rivals come in price-war / tech / marketing / conservative personalities with
  different counter styles, and industry events are industry-specific (upgrade
  waves, battery scandals, bull-market frenzies, micro-drama booms…).
  More subsidiaries, grander group
  title: Startup → Group → Conglomerate → Business Empire.
- **First-run and summit endings**: entering the Fortune Global 500 by revenue
  triggers the first ending settlement. After that, topping each of the three
  charts — market cap, cash (Cash Global 500), and annual revenue — earns its
  own ending and title (Throne of Market Cap / Richer Than Nations / Revenue
  Summit), and holding all three #1 spots at once triggers the final ending.
  Keep operating afterward, or start New Game+, inheriting titles, achievements,
  and your in-house AI's previous-generation model.
- **Acquisitions & funds (late-game cash sinks)**: after industry expansion, acquire
  rotating target companies (due diligence, negotiation, cash-only closing, three-way
  integration; talent targets buff the whole team without taking a desk), or lock idle
  cash into steady / industry / venture funds — industry funds discount acquisitions,
  venture funds occasionally incubate a recruitable small AI. Grow fast early and a
  giant may offer to invest in or acquire you: accept and become its strongest division,
  or refuse and turn the tables later — both lines have their own achievements.
- **New-player guidance**: only HQ / Tasks / Staff / Company start open, stocks are
  open from day one, and the rest unlock by milestone with skippable first-use
  tutorials you can revisit in Settings.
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
  never touches positions you opened manually. When understaffed, recruiting new
  AIs comes first: one AI is reserved for the access chain and the front desk
  stays vacant under 4 staff, resuming rotation once staffed. Turn it on and be a hands-off boss.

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
- HQ shows a persistent "one thing to do now" bottleneck card that jumps to the right page.
- Commissions carry trade-off conditions: client personality preferences, confidential bans, rush jobs, strict-acceptance rework negotiation; assignment shows recommendations and risks, deliveries get debriefs remembered by staff.
- Major decisions (funding/IPO/big trades/story) pause for the player by default; autopilot logs become a daily briefing with mistake attribution; a company weekly is generated every week.
- Secondary sections fold by default (preferences remembered), section nav can expand/collapse all — no more endless scrolling.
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
