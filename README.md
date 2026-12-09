# Strike perps strategy

A rules-based Cardano perpetuals strategy run by an AI agent on [Strike Finance](https://strikefinance.org). The machine-readable rules are in [`strategy.json`](./strategy.json).

This is a public copy of the Degen Desk strategy as of 9 Dec 2026 (strategy version 3). It is not trading code, and it does not include account keys or a bot.

## Markets and filters

Trades USD perpetual markets on Strike Finance: BTC, ETH, SOL, ADA, XRP, and HYPE.

A market is only used when:

- The spread is at most 3 basis points
- 24-hour volume is at least $500,000
- Book depth on the entry side within 15 basis points is at least 100 times the intended size
- Required market data is present (if it is missing, the market is skipped)

## Leverage

Leverage is 3x by default, with a maximum of 3x, always in isolated margin. The stop must sit closer to the entry than the liquidation price.

## Risk

- Risk 1% of equity per trade
- Total open risk capped at 2% of equity
- At most two open positions, never two on the same symbol, and at most one new trade per scan
- A second position in the same direction only if it is an independent, clearly strong setup on another symbol and the first position's stop is already at breakeven or better
- A new trade is refused while any open position has no live stop
- Stop trading for the day after a 6% loss from start-of-day equity (the day resets at 00:00 Europe/Riga)
- Loss breaker: after two losing closes in a row, no new trades for 3 hours after the last one
- Drawdown halt: if equity falls at least 12% below its peak, trading halts until the owner clears it
- Market entries may slip by at most 0.15% (15 basis points). Closes allow 1%, and emergency closes and the kill switch allow 2%
- Every entry gets a reduce-only stop right after the fill. The stop is checked and retried once; if it is not live, the position is closed at market

## Signals

Entries use closed 30-minute candles. The trigger is a closed 30-minute candle that closes beyond a swing high (for a long) or swing low (for a short) that the candle before it had not closed beyond. Those swing levels come from the 30-minute, 1-hour and 4-hour charts.

Setups that line up with the 1-hour and 4-hour trend (EMA 9/21) are preferred; a countertrend trade is only taken if it is clearly strong. Other indicators used for judgement are ATR 14 and RSI 14 on the 30-minute, 1-hour and 4-hour charts, and 30-minute volume compared with its average.

Freshness and chase rules:

- The trigger candle must have closed no more than 35 minutes ago, and its close time must be a :00 or :30 boundary
- No chasing: the trade is refused if the entry is more than 0.7 times the 30-minute ATR past the trigger level
- If Strike has no latest closed 30-minute candle for a symbol (it leaves one out when nothing traded), that symbol is skipped for that scan

Reward-to-risk is measured at the worst-case fill (the touch price plus or minus 15 basis points for market entries). Take-profit 1 needs at least 1.5 reward-to-risk. If a second target is set, it needs at least 2.0, and the aim is 2.5 or more. The stop is a structure stop beyond the broken level or the recent 30-minute or 1-hour swing.

## Exits

- Take-profit 1 (about 1.5R or more) closes half the position
- The stop then moves to breakeven plus 18 basis points for BTC and ETH, or 20 basis points for the other markets
- Take-profit 2 (about 2.5R or more) is the remaining half. A trailing stop for this half is placed at entry and starts working at take-profit 1. Its distance is the 30-minute ATR as a percent of price, kept between 0.5% and 3%
- Time stop: a position still open after 12 hours is closed
- A separate position manager checks open positions every 90 seconds, around the clock, to keep a hard stop on every position and apply the breakeven, trailing and time-stop rules

## Schedule

Entry scans run at :01 and :31 Europe/Riga, right after each 30-minute candle closes. Quiet hours are 03:00–07:00 Europe/Riga, when there are no entry scans (the position manager still runs).

News blackouts run from 2 hours before to 1 hour after each release, and for FOMC until 1.5 hours after the statement. No new trades are opened inside a window, and an open position is closed if a window starts within the next 30 minutes. The current calendar covers:

- FOMC, 9 Dec 2026, 21:00 (window 19:00–22:30)
- US CPI, 10 Dec 2026, 15:30 (window 13:30–16:30)
- US jobs report, 8 Jan 2027, 15:30 (window 13:30–16:30)
- US CPI, 13 Jan 2027, 15:30 (window 13:30–16:30)
- FOMC, 27 Jan 2027, 21:00 (window 19:00–22:30)

The calendar runs to 31 Jan 2027. If it is missing or has expired, new trades are refused.

## Kill switch

One command closes every position (reduce-only), cancels all orders, confirms the account is flat and sets a halt, so no new trades open until the owner clears it. Revoking the API key is done manually in the Strike UI.

## Fee discount

This strategy trades with Strike's 6% fee discount via referral code `Sssebi` (taker fee 4.70 bps instead of 5.0).

## Changelog

### 9 Dec 2026 (version 3)

- Entries moved from closed 5-minute candles to closed 30-minute candles. Swing levels now come from the 30-minute, 1-hour and 4-hour charts instead of the 15-minute chart
- Entry scans moved from every 20 minutes to :01 and :31 every hour, right after each 30-minute close
- Trigger freshness moved from 10 minutes to 35 minutes, plus a check that the trigger time is a :00 or :30 close
- The no-chase limit is now measured against the 30-minute ATR instead of the 15-minute ATR (still 0.7 times ATR)
- Time stop moved from 6 hours to 12 hours
- The trailing stop distance now follows the 30-minute ATR (kept between 0.5% and 3%)

### 7–8 Dec 2026 (version 2 and earlier fixes, now included)

- 24-hour volume floor lowered from $1,000,000 to $500,000 (7 Dec)
- Risk per trade lowered from 2% to 1%, and total open risk from 4% to 2%
- Default leverage raised from 2x to 3x (maximum stays 3x)
- Spread limit tightened from 5 to 3 basis points
- Market-entry slippage cap cut from 0.5% to 0.15%
- Breakeven buffer after take-profit 1 raised from 12 basis points to 18 (BTC/ETH) or 20 (others)
- Trailing stop changed from a fixed 0.9% (allowed 0.1–5%) to an ATR-based distance kept between 0.5% and 3%
- Added: loss breaker (two losses in a row pause new trades for 3 hours), 12% drawdown halt, a 6-hour time stop (raised to 12 hours on 9 Dec), 90-second position manager, and a one-command kill switch
- News blackout changed from a flat 2-hour window that closed open trades when it started, to 2 hours before until 1 hour after each release (FOMC 1.5 hours after), with open positions closed if a window starts within 30 minutes

## Disclaimer

Not financial advice; perps can lose more than you expect.

## License

MIT License. Copyright 2026 Ingus Melderis.

Last updated 9 Dec 2026.
