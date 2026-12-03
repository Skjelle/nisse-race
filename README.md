# Nisse Race · Bigmantingsberg Terminal

A julefrokost drinking game. Up to 10 nisser race on live 24/7 commodity prices (gold, silver, oil, natural gas …), indexed to 0% at the gun. The biggest relative gain wins.

## How to play

1. Open the page on a laptop hooked up to the TV (or on a phone).
2. **Setup:** pick 2–10 nisser (+ ADD NISSE / ×), add as many riders as you need (+ ADD RIDER), type their names, choose which nisse each rider backs and how many sips they bet. Pick a race length (10–15 min is best on weekends).
3. **Load gate:** the page connects to live prices. When every nisse has a price, **fire the gun** (or press Space).
4. **Checkpoints at ⅓ and ⅔:** backers of the nisse in last place drink 1 sip.
5. **Final bell:** backers of the biggest gain hand out 2× their bet. Everyone else drinks their bet.

Sounds (in `sfx/`): an opening bell at the gun, a "CHECKPOINT" voice and a fart at each checkpoint, and a closing bell at the end. The results appear once the closing bell has rung out.

Emojis: 🚀 mooning · 📈💰 stonks · 😴 no trades · 📉💨 leaking · 💩 crashing

## Prices

Live prices are the last trades on Binance USDⓈ-M perpetual contracts (public market-data WebSocket, no account needed): `XAUUSDT`, `XAGUSDT`, `CLUSDT`, `BZUSDT`, `NATGASUSDT`, plus crypto backups (`BTCUSDT`, `ETHUSDT`, `DOGEUSDT`). Platinum (`XPTUSDT`) and palladium (`XPDUSDT`) are unconfirmed symbols: if a nisse shows **NO DATA** at the gate, swap it.

On weekends the real commodity markets are closed, so prices move only on crypto-exchange trading: small and jumpy. **Demo** mode uses fake prices for testing.

## Put it online (GitHub Pages)

Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)` → Save. A free account needs the repo to be public for Pages. The page is one file, `index.html`, with no build step.

Not financial advice. Drink responsibly. Skål.
