# PcJ FTMO executor (Windows PC in Nigeria)

Places the FTMO scanner's signals on your FTMO account through your own MT5 terminal, using the official
MetaTrader5 Python package. Orders leave from your terminal and your own internet connection, as if you clicked them.
Check with FTMO support in writing that running your own strategy this way is fine before going live.

## One-time setup
1. Install **Python 3.11+** from python.org (tick "Add Python to PATH").
2. Open Command Prompt and run: `pip install MetaTrader5`
3. Install the **FTMO MT5 terminal**, log in to your FTMO account, and press **Algo Trading** on the toolbar (green).
   Tools → Options → Expert Advisors: tick "Allow algorithmic trading".
4. Download this `executor` folder (Code → Download ZIP on GitHub) to e.g. `C:\PcJ\executor`.
5. Edit `executor.json`:
   - `account_login`: your FTMO login number (the executor refuses to trade any other account)
   - `account_size`: 25000
   - `symbol_suffix` / `symbol_map`: only if FTMO's symbol names differ (e.g. "EURUSD.r")
6. Optional Telegram notices: set Windows environment variables `PCJ_TG_TOKEN` and `PCJ_TG_CHAT_ID`.

## Run
`python ftmo_executor.py` in that folder. Leave the window and MT5 open. The PC must stay on and awake
(Settings → Power → Sleep: Never) during market hours.

- Starts in **DRY RUN**: it logs what it would send (executor.log) and sends nothing. Watch it for a few days.
- Then set `"live": true` in executor.json and restart it.
- `risk_multiplier` 0.5 = half of the scanner's risk (pullback 0.5%, sweep 0.25%). Raise to 1.0 only when the live record holds up.

## Safety switches
- File named `STOP` in the folder: no new orders (existing ones are still managed).
- File named `CLOSEALL`: closes every PcJ position, deletes every PcJ pending order, then exits.
- Daily guard: equity falls 3.5% of $25,000 ($875) below the day's starting balance (Prague midnight, as FTMO) → closes all PcJ trades, no more that day.
- Max-loss guard: equity at or below $22,750 (−9%) → closes all PcJ trades and halts until you restart it.
- Friday 21:45 WAT: closes all PcJ trades and pending orders; no new orders from 18:45 WAT on Friday.
- Max 2% open risk, one trade per symbol, max 2 lots per order, signals older than 40 minutes ignored,
  skipped if the FTMO price is already through the limit or far from the signal.
- Only orders with magic number 31125 are touched. Your own manual trades are left alone.
