# Us, Unlocked

A real-time game for long-distance couples — two players, one room, questions that actually go somewhere, and one research-backed nudge to take into the week.

**Play it:** https://tahakhursheed.github.io/us-unlocked/

Not a quiz. A living session you play together across the distance, and every session makes your shared profile a little truer: love-language leanings, communication styles, milestone history, and a growing map of where you two align and where you beautifully don't.

## The five activities

| | Activity | What happens |
|---|---|---|
| ⚡ | **Rapid Sync** | 60 seconds, four unfinished sentences written simultaneously, then a side-by-side reveal with shared-word highlighting |
| 🌊 | **The Deep End** | Arthur Aron's 36 Questions in their original escalating sets — one speaks, the other can only react with emoji |
| 🃏 | **Scenario Duel** | Either/or forks picked in secret, mapped to attachment, support and conflict dimensions |
| 🗺️ | **Memory Map** | A shared world map — pin where it started, where it lives, where it's headed |
| 🪞 | **The Mirror** | Answer as each other, then compare against the truth; accuracy is scored both ways |

## Four ways to play

- **Live** — two tabs in one browser, truly real-time (cursors, typing, reactions) over BroadcastChannel
- **Stand-in** — a simulated partner tuned to the real person with a 20-second persona quiz
- **Solo, invite later** — play your half; their seat stays warm
- **Replay** — the invite link carries the whole room (your answers sealed inside) to your partner's device; when they play, your words appear beside theirs

No accounts, no server, no tracking. Everything lives in `localStorage`, keyed by room code, and travels by link.

## The research

Every insight in the game carries its citation. The load-bearing studies:

- Aron, Melinat, Aron, Vallone & Bator (1997), *Personality and Social Psychology Bulletin* — the 36 Questions / escalating reciprocal self-disclosure
- Gottman & Silver (1999), *The Seven Principles for Making Marriage Work* — Love Maps, turning toward bids, softened startup, rituals of connection
- Gable, Reis, Impett & Asher (2004), *JPSP* — capitalization: responses to good news
- Jiang & Hancock (2013), *Journal of Communication* — intimacy in long-distance relationships
- Algoe (2012), *Social and Personality Psychology Compass* — find-remind-bind gratitude
- Stanley & Markman (1992), *Journal of Marriage and the Family* — commitment and concrete shared futures
- Hazan & Shaver (1987) — adult attachment styles

## Running locally

It's one file. Open `index.html` in a browser, or:

```sh
python3 -m http.server 8641
# → http://127.0.0.1:8641/index.html
```

Append `?fast=1` to compress all timers ~12× for a quick demo run.

## Tech notes

Single HTML file (~165KB), vanilla JS, zero dependencies beyond Google Fonts (Fraunces + DM Sans). Works offline and from `file://`. Activities are pluggable controllers behind a partner-adapter event bus; question sets are seeded per room + session number so two live clients derive identical playlists without negotiation. Respects `prefers-reduced-motion`.
