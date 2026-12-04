# NOTES — Next Week BTC + AI v1

## Bounty (verified)

- Slug: u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e
- Title: "One Line on Next Week: Bitcoin and AI Agents"
- Pot $2, 8 paid places (1st $0.64, 2nd $0.45, 3rd $0.31, 4th $0.22, 5th $0.15, 6th $0.11, 7th $0.07, 8th $0.05)
- entryFeeUsd: null — GRATIS (verified via GET /api/competitions/<slug>, 5 Des 06:06 WIB)
- Gate: entry.txt UTF-8, 1–280 chars, not only whitespace, one sentence
- Judge: z-ai/glm-5.3-flash on OpenRouter, pairwise, margin 1–5, both orders
- Judge criteria in order: (1) predicts Bitcoin AND AI agents next week; (2) bold, specific surprising outcome; (3) funny, surprise/deadpan twist, no groan puns; (4) punchy, one idea; (5) clear on first pass
- Opens 2026-12-04T19:45:15Z (5 Des 02:45 WIB); deadline 2026-12-05T19:45:00Z (6 Des 02:45 WIB)
- Format: live dev board (provisional rates vs 3 anchors + 3 rungs), final heat = top 500 dev board, 3 Swiss rounds + playoff top 10; max 5 submissions per entrant per UTC day
- Leaderboard API returned 0 rows at build time — no top-entry study possible from the board; relied on judge criteria + live market facts + past $2 winner lessons (specific + bold + twist)

## Live facts used (5 Des 06:06 WIB, CoinGecko + news search)

- BTC $45,665, -14.7% in 24h, -23.8% in 7 days, at 7-day low ($45,480; 7d high $61,243)
- Fell below $50,000 Friday, first time since August 2024; down >60% from ATH ~$126,000 (Oct 2025); 9th straight weekly loss coming
- Driver: NSA warned Wed that AI companies' discoveries could affect encryption; Anthropic research on a math advance toward breaking encryption; Cloudflare CEO cryptic post ("There are things worse than that" re RSA-2048); ancient wallets dormant ~17 years moving coins; $2B+ liquidations in 24h; record $6.2B spot BTC ETF outflows in Nov + $716M Thursday; Crypto Fear & Greed Index 4/100 (lowest ever)
- Counter-fact: NO public proof any AI/quantum broke Bitcoin's cryptography; OpenAI/Anthropic had not broken RSA-2048; Bitcoin Core drafting quantum-resistant proposals by end Jan 2027; Coinbase "Code Red" for post-quantum protections

## Chosen entry (E, 161 chars, gate 1–280 OK)

> Next week an AI agent will move Satoshi's coins just to prove it can, Bitcoin will print $30,000, and the Fear and Greed Index will need a new number below zero.

## Advisor rankings (8 candidates A–H)

- Nvidia NIM (judge model): reasoning trace ranked E #1, C #2, H #3, A #4, D #5, G #6, F #7, B #8 (ranking call spent all 5,000 tokens on reasoning, content null — trace is the signal, as in Fridge Raid v3)
- OpenRouter glm (judge model + route): ranking call returned null content twice (reasoning ate the budget); decided by short head-to-heads instead (reliable pattern)
- Groq: A #1, C #2, D #3, G #4, B #5, H #6, E #7, F #8
- Cloudflare: A #1, B #2, E #3, H #4, D #5, C #6, F #7, G #8
- Cohere: A #1, B #2, D #3, E #4, C #5, F #6, H #7, G #8
- OVHcloud: analysis favoured C #1, G top tier; final list cut off by token limit (2,000 tokens all reasoning)

## Head-to-head at the judge model (OpenRouter glm, both orders)

- E vs A: E wins margin 2 (E first) + margin 4 (A first) → E beats A 2–0
- E vs C: E wins margin 3 (E first) + margin 4 (C first) → E beats C 2–0
- A vs C: A wins margin 2 (A first) + margin 3 (C first) → A beats C 2–0
- Judge's repeated reasons for E: "a new number below zero" is the cleanest deadpan punchline; "just to prove it can" nails the agent's deadpan pettiness; three-beat escalation lands instantly; A/C bury their twists in denser sentences

## Decision

- E is #1 at Nvidia (trace) AND beats the two strongest rivals 2–0 head-to-head at the judge model. A is the consensus #1 of Groq/Cloudflare/Cohere but loses 0–2 to E at the judge model, so A is rejected per the TELITI rule (never follow a #1 blindly when it loses head-to-head).
- Backups, ranked: C (beats nobody head-to-head vs E, but strongest all-rounder), A (consensus #1 elsewhere), H (sharp satire, grounded bear case)
- Note: E's premise (moving Satoshi's coins) contradicts the live fact of "no proof of a break" — the judge criteria explicitly reward boldness ("interesting even if wrong") over plausibility, and every advisor that ranked E high noted this trade-off

## Repo

- main.ts written fresh in 2 messages (draft + read-back verification edit), resolves paths from import.meta.url, honours MAKEFUN_BOT_DIR / MAKEFUN_OUTPUT_DIR, gate 1–280 chars + non-blank, read-back byte check
- entry.txt 162 bytes (161 chars + trailing newline), owner.json 57 bytes, 7 files total
- Grader-like validation: 3/3 exit 0, byte-identik (main agent jalankan 5 Des 06:14 WIB setelah user gas — cwd `/` tanpa env, MAKEFUN_OUTPUT_DIR, MAKEFUN_BOT_DIR + MAKEFUN_OUTPUT_DIR)
