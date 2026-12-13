# Muse Spaces & Skills

Apps ("Spaces") and agent skills built with [Muse](https://muse.ai), Meta's personal AI agent, in daily real-world use. Everything here was designed, built, and iterated conversationally — no hand-written code.

## Spaces (live apps)

Static spaces are included in this repo as single self-contained HTML files under `spaces/`. Server-backed spaces run on Muse's hosted runtime and are described below.

### Markets & investing
- **Monday Market Direction** (`spaces/weolyoil-jang-banghyangseong-yeceug/`) — Cowboy Bebop-styled dashboard predicting the Korean market open from overnight futures, Hyperliquid perps, crypto, and sentiment. Auto-updates every 30 minutes; a red rose sheds petals on down calls.
- **Fed Pivot Tracker** (`spaces/yeonjun-pibeos-teuraekeo/`) — Tracks the conditions for a Federal Reserve rate-cut pivot and alerts on signal changes.
- **AI Final-Demand Token Tracker** — OpenAI + Claude token usage and revenue as the last-bastion barometer for AI demand. (server-backed)
- **ETF Holdings Movers** — Constituent-level daily moves for Korean semiconductor ETFs in brokerage-app format. (server-backed)
- **Hyperliquid Surge Signals** — HIP-3 tokenized-stock surge signal tracker. (server-backed)
- **Top Trader Maker** — A Princess Maker-style roguelite: raise a nobody trader over 36 months with monthly schedules, market regimes, random events, and 8 endings. (server-backed)
- **UI/UX Pro Max Test Dashboard** (`spaces/ui-ux-pro-max-teseuteu-daesibodeu/`) — Market-direction dashboard rebuilt with a design-system skill.

### Music video production
- **Scene pickers** for three AI music videos (MONSTER, Dreaming, The Nameless Voyage) — per-scene candidate stills with synced lyrics, style prompts, and regenerate/apply workflow. (server-backed)
- **coma MV GPT Handoff** (`spaces/coma-mv-gpt-handoff/`) — Production handoff page for an AI music video.
- **YouTube Activation** — Channel snapshot dashboard with one-click refresh. (server-backed)

### Other
- **HUSTLE** (`spaces/hustle/`) — Memecoin concept homepage.
- **Musk Humanoid Sex-Robot Thesis** (`spaces/musk-humanoid-sex-robot-thesis/`) — Investment thesis page.
- **English Practice Tracker** — Speaking-practice log with weakness queue and spaced review. (server-backed)
- **Info Drawer** — Personal information organizer. (server-backed)

## Skills

Reusable agent playbooks under `skills/`:

- **vet_external_tools_before_install** — Verify an external skill/tool/CLI actually exists, what it requires, and what it risks before installing. Check the source, extract real conditions (subscription tiers, API keys, pinned versions), flag author defaults, separate risky items from blanket approvals, and prove every install with a harmless real run.
- **infographic_as_single_image** — Deliver infographics as one readable ranked image instead of tables.
- **artifact_delivery_fallback** — Fall back to file delivery when an app card won't open on the user's phone.

## License

MIT
