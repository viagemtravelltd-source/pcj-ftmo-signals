# PcJ FTMO signals

> **Where it runs now:** the FTMO scanner runs inside the pcj-ict-alerts shift (folder `ftmo/`), which already has the
> secrets. Its signals are published at pcj-ict-alerts `ftmo/ftmo_trades.json`, which the executor reads. This repo holds
> the executor and a standalone copy of the scanner; its own workflow is disabled until the six secrets are added here.

The procedure v3.11 scanner, filtered for an FTMO 2-Step account. **Signals only**: nothing connects to FTMO.
You place each order on FTMO yourself, which keeps clear of FTMO's rules on third-party access and IP location.

## What it sends (Telegram + WhatsApp)
- **FTMO TRADE**: limit order, stop, targets, risk in $ and lots for the account size, cancel time, account status.
- **FTMO FILLED / CLOSED**: when the limit fills and when the trade ends (result in R and $).
- **FTMO CANCEL**: delete a pending limit, high-impact news for its currencies within 15 minutes.
- **FTMO EXPIRED**: delete an unfilled limit at 1:00 AM WAT.
- **FTMO DAILY** at 22:00 WAT and **FTMO WEEKLY REVIEW** on Saturday from 07:00 WAT.
- Warnings if the paper account hits the 5% daily or 10% max loss, and when the phase target is reached.

## Filters on top of v3.11 (ftmo.json)
| Setting | Default | Why |
|---|---|---|
| kinds | with-trend pullback (W1 aligned), counter-trend sweep | the two positive groups in backtests |
| risk_pct | pullback 1%, sweep 0.5% | |
| symbols.txt | 28 FX pairs | gold lost in every v3.11 backtest |
| daily_stop_pct | 3.5% | today's loss + open risk + new trade, under FTMO's 5% |
| max_stop_pct | 9% | balance − open risk − new trade stays above −9%, under FTMO's 10% |
| max_open_risk_pct | 2% | procedure v3.11 session cap |
| max_per_currency | 2 | no stacking of one currency |
| max_spread_of_risk | 0.2 | skip when spread is over 20% of the stop distance |
| news | no new trade 2 h before to 30 min after high-impact news for either currency; cancel pending 15 min before | Forex Factory weekly calendar |
| No new trades after Friday 12:00 New York. | | |

Account: FTMO $25,000 funded account (`account_size` 25000, `phase` funded: no target). A Friday alert at 21:00 WAT lists trades to close before the weekend.

## Backtest (28 FX pairs, ~16 months, live v3.11 rules, H1 bars, Exness spread)
- With-trend pullback (W1 aligned): 279 trades, 58% wins, +41.5R, PF 1.38.
- Counter-trend sweep: 316 trades, 51% wins, +31.8R, PF 1.21.
- FTMO 2-Step simulation, a challenge started every Monday (68 starts), default mix and guards:
  Phase 1 passed in 76% of starts (median 11 weeks), none breached, the rest unfinished at the end of the data.
  Without the guards, the worst drawdown was 10.9%.
- The W1 filter was chosen on this same data, so the live result will very likely be weaker. Paper first.

## Secrets (Settings → Secrets and variables → Actions)
MT_API_KEY, MT_ACCOUNT_ID, TG_BOT_TOKEN, TG_CHAT_ID, WA_PHONE, WA_APIKEY (same values as pcj-ict-alerts).
Optional FTMO_TG_TOKEN + FTMO_TG_CHAT_ID to send FTMO signals to a separate Telegram chat.

## Files
`ftmo_scan.py` (FTMO layer) · `v311_scan.py`, `alert_scan.py`, `pcj_ict_engine.py`, `gate_break.py` (shared scanner code, copied
from pcj-ict-alerts) · `ftmo.json` · `symbols.txt` · `ftmo_state.json`, `ftmo_trades.json` (paper account, written by the scanner).
