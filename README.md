# Nisse Race · Bigmantingsberg Terminal

A julefrokost drinking game. Up to 11 nisser race on live 24/7 commodity prices (gold, silver, oil, natural gas …), indexed to 0% at the gun. The biggest relative gain wins.

## How to play

1. Open the page on a laptop hooked up to the TV (or on a phone).
2. **Setup:** pick 2–11 nisser (+ ADD NISSE / ×), add as many riders as you need (+ ADD RIDER), type their names, choose which nisse each rider backs and how many sips they bet. Pick a race length (10–15 min is best on weekends).
3. **Load gate:** the page connects to live prices. When every nisse has a price, **fire the gun** (or press Space).
4. **Checkpoints at ⅓ and ⅔:** backers of the nisse in last place drink 1 sip.
5. **Final bell:** backers of the biggest gain hand out 2× their bet. Everyone else drinks their bet.

## Race types

- **Classic:** every nisse is indexed to 0% at the gun; the biggest % gain at the bell wins. Checkpoints at ⅓ and ⅔ of the time punish last place.
- **Lap race:** no clock. Laps are 20 seconds; every lap starts from zero, and the nisse with the best % move in that lap takes one step, even if every nisse fell (a tie means both step; a lap where no nisse moved at all gives no step). The first nisse to the step goal (3, 5, 7 or 10) wins. Checkpoints fire when the leader reaches about 40% and 80% of the goal (2 and 4 steps for a goal of 5). On the chart the nisser regroup at 0% at the start of every lap, earlier laps are dimmed, and each finished lap shows its winner on top. As a safety stop, a race that runs 15 laps longer than a step-every-lap race could need ends with the most steps winning.
- **Handicap** (live prices only; on by default in the lap race, off by default in classic): each nisse's moves are multiplied by the field's average jumpiness divided by its own, so a nisse can't win just by swinging the most. Jumpiness is the typical size of the half-second price changes since the gate opened, blended with the risk desk's normal move for the first seconds. The multiplier is limited to ×0.2–×5 and shown per nisse (step track in a lap race, leaderboard in classic). In a lap race it is set at the start of each lap; in classic it is refreshed every 10 seconds and the handicapped gain is built up half-second by half-second. The chart shows the handicapped moves. Fake prices all move alike, so demo mode has no handicap.
- If the browser pauses the page (tab in the background), laps that pass meanwhile give no step; keep the game tab in front.

Sounds (in `sfx/`): an opening bell at the gun, a "CHECKPOINT" voice and a fart at each checkpoint, a single bell ding at each new lap in a lap race, and a closing bell at the end. The results appear once the closing bell has rung out.

Emojis: 🚀 mooning · 📈💰 stonks · 😴 no trades · 📉💨 leaking · 💩 crashing

## Risk desk

Under the LOAD GATE bar. It shows how much each nisse usually moves, so riders can pick a calm grandpa or a chaos nisse.

- **Left:** all nisser at the picked time slot, grouped into classic commodities and crypto, with ticker, average move and a 💩 risk score (1–5).
- **Right:** the picked nisse's stats, a weekday × 4-hour heatmap (Copenhagen time by default, other timezones in the dropdown) and one line on what the nisse actually is.

How it is computed: the page downloads 4 weeks of 5-minute candles per ticker from Binance, replays every possible race of the chosen length, takes each one's absolute % move, and averages them by weekday and hour. The risk score uses the 10-minute move: under 0.05% = 1, under 0.10% = 2, under 0.18% = 3, under 0.30% = 4, else 5. It measures how much a nisse moves, not which way.

The result is saved in the browser as a snapshot ("how they moved 5 Nov – 3 Dec") and is only recomputed when you click **RECALC**; the label shows how long the last computation took. If the history can't be loaded, the desk shows rough estimates and says so; a single ticker without history is tagged `EST`.

## Prices

Live prices are the last trades on Binance USDⓈ-M perpetual contracts (public market-data WebSocket, no account needed): `XAUUSDT`, `XAGUSDT`, `CLUSDT`, `BZUSDT`, `NATGASUSDT`, plus crypto (`BTCUSDT`, `ETHUSDT`, `SOLUSDT`, `DOGEUSDT`). Platinum (`XPTUSDT`) and palladium (`XPDUSDT`) are unconfirmed symbols: if a nisse shows **NO DATA** at the gate, swap it.

On weekends the real commodity markets are closed, so prices move only on crypto-exchange trading: small and jumpy. **Demo** mode uses fake prices for testing.

## Put it online (GitHub Pages)

Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save. A free account needs the repo to be public for Pages. The page is one file, `index.html`, with no build step.

Not financial advice. Drink responsibly. Skål.
