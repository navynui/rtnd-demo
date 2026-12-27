# RTND Demo

Static demo pages hosted on GitHub Pages. No build step, no backend — each page is a single HTML file that runs entirely in the browser.

**Live base URL:** `https://navynui.github.io/rtnd-demo/`

## Pages

| Page | URL | What it does |
|---|---|---|
| Hub | `/index.html` | Links to the three pages below |
| FX Watch | `/fx.html` | Live THB currency converter and exchange-rate board (ExchangeRate-API) |
| QR Studio | `/qr.html` | Turns a link or short text into a downloadable/shareable QR code |
| Lucky Draw | `/spin.html` | Collects names live from people's phones, then spins them on a wheel to pick winners |
| Idea Vote | `/vote.html` | Audience suggests ideas during a countdown, then votes live on the best ones; host declares the winner |

Every page links back to the hub from its footer. Adding a page: see `AGENT.md`.

## Lucky Draw (`spin.html`)

Two views share one file, separated by a `?host=1` flag:

- **Host screen** (projector/TV): `?room=party&host=1`
  Shows the join QR code and link, a live name feed with a participant counter, then `TIME'S UP` → spinning wheel.
- **Participants** (phones): `?room=party`
  Type a name, press `SEND`. Names appear on the host screen instantly; everyone sees a live join count.

Run the flow:

1. Open the host URL and share the QR code (or read out the room name).
2. People join from their phones — names pop into the feed as they arrive.
3. Press `TIME'S UP` to close registration. Late joins are ignored.
4. Press `SPIN`. The wheel picks a winner; confetti and a fanfare fire.
5. `SPIN NEXT PRIZE` removes the winner from the pool and spins again for a second prize. `FINISH` or `RESET` clears the round.

**Rooms** isolate events from each other — use a different `?room=` per event so two draws don't mix. Duplicate names are allowed, so anyone can send another name later.

### How it stays live

Names travel over **MQTT on public WebSocket brokers** (HiveMQ primary, EMQX fallback), which is how a static page gets realtime without a server. Consequences worth knowing:

- It's a demo transport: no password, no storage, nothing persisted. The host screen must be open for names to arrive.
- If a broker has a partial outage, the host and phones could land on different brokers. Refresh both pages to re-sync.
- Connection status is shown in the header pill (`LIVE` / `CONNECTING`); hover it to see which broker is in use.

### Sound

All effects are generated with Web Audio (no files): join blip, TIME'S UP bell, spin whoosh, speed-pitched pointer ticks, winner fanfare. `SOUND ON/OFF` in the host phases mutes everything and is remembered between visits. A **Sound Check** panel at the bottom has a button per effect — tick ramps let you hear the wheel slow down before the crowd does. Audio starts on the first tap (browser autoplay rules).

## Idea Vote (`vote.html`)

Same one-file, two-view setup as the lucky draw, split by `?host=1` and isolated per `?room=`. Names travel over the same MQTT-over-WebSocket transport (HiveMQ primary, EMQX fallback) on `rtnd-demo/vote/<room>/…` topics.

Flow on the host screen (`?room=party&host=1`):

1. **Ideas open** — set a countdown (presets or custom minutes, or `CLOSE IDEAS` by hand). At 00:00 (or CLOSE) ideas lock automatically; phones see the same countdown.
2. **Voting** — `START VOTE`. Phones get the locked, numbered idea list and tap to vote; tapping another idea replaces the vote (one vote per device per round, tracked by a per-tab voter id). The host shows a live ranked leaderboard with vote bars.
3. **Result** — `END VOTE` closes voting and publishes the result; `DECLARE WINNER` reveals the top idea (plus runners-up) with confetti and a fanfare. `NEW ROUND` resets everything.

Same demo caveats as the lucky draw: no persistence, no passwords, and the host screen must stay open — it counts the votes and declares the winner. Sound effects are Web Audio only, with a mute toggle and a sound-check panel like `spin.html`.

## Development

```bash
python3 -m http.server 8000
# http://localhost:8000/spin.html?room=test&host=1
```

Pushing to `main` publishes automatically via GitHub Pages.