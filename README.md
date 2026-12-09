# Strike perps strategy

A rules-based Cardano perpetuals strategy run by an AI agent on [Strike Finance](https://strikefinance.org). The machine-readable rules are in [`strategy.json`](./strategy.json).

This is a public copy of the Degen Desk strategy as of 9 Dec 2026 (strategy version 4, "M4"). It is not trading code, and it does not include account keys or a bot.

## Markets and filters

M4 was backtested on two USD perpetual markets on Strike Finance: BTC and ADA. Other Strike markets (ETH, SOL, XRP, HYPE) may be traded only if they pass the same filters below; they are not backtested.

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
- At most two open positions, never two on the same symbol
- A new trade is refused while any open position has no live stop
- Stop trading for the day after a 6% loss from start-of-day equity (the day resets at 00:00 Europe/Riga)
- Loss breaker: after two losing closes in a row, no new trades for 3 hours after the last one
- Drawdown halt: if equity falls at least 12% below its peak, trading halts until the owner clears it
- Market entries may slip by at most 0.15% (15 basis points). Closes allow 1%, and emergency closes and the kill switch allow 2%
- Every entry gets a reduce-only stop right after the fill. The stop is checked and retried once; if it is not live, the position is closed at market

Position size is 1% of equity divided by the stop distance, capped at 2.9 times equity. A trade below $10 notional is not taken.

## Signals and entry

M4 is a pullback strategy on closed 4-hour candles (aligned to UTC: 00/04/08/12/16/20 UTC), with the daily trend as a filter.

- Long signal: the last closed 4-hour candle closed above the EMA50 of the last closed daily candle, and RSI(2) on 4-hour closes is below 10 (oversold pullback in an uptrend)
- Short signal: the last closed 4-hour candle closed below the daily EMA50, and RSI(2) on 4-hour closes is above 90 (overbought bounce in a downtrend)

Entry is a post-only limit order (maker) at the signal candle's close price. If that price would cross the book, the order joins our side of the best bid or ask instead. A resting entry is cancelled 2 hours after the signal candle closed, and also on a halt, inside a news blackout, or if the price has already moved through the stop.

The trade is refused if:

- The signal candle closed more than 30 minutes ago, or it is not the newest closed 4-hour candle
- Price is already more than 1.5 times the 4-hour ATR away from the entry level (the pullback has resolved)
- Less than 10 minutes of the entry's 2-hour life is left
- The spread, volume or depth checks fail

The stop is 2.5 times the 4-hour ATR(14) from the entry. A reduce-only stop is placed as soon as the entry fills.

## Exits

There are no take-profit orders, no move to breakeven and no trailing stop. A position is closed at market (reduce-only) when one of these happens:

- Signal exit: a closed 4-hour candle closes beyond its 5-candle simple moving average (SMA5, including that candle) in our favour, i.e. above SMA5 for a long or below SMA5 for a short, counted only after the fill
- Time stop: 28 hours have passed since the start of the hour in which the entry filled
- The hard stop at 2.5 times the 4-hour ATR is hit; it stays live the whole time

## Schedule

Entry scans run every 4 hours at HH:02 UTC, 2 minutes after each 4-hour candle closes: 00:02, 04:02, 08:02, 12:02, 16:02 and 20:02 UTC. In Riga winter time that is 02:02, 06:02, 10:02, 14:02, 18:02 and 22:02.

A separate position manager checks open positions and resting entry orders every 90 seconds (every 20 seconds while an entry order is resting), around the clock, to keep a hard stop on every position, handle entry fills and expiries, and apply the SMA5 exit and the 28-hour time stop.

News blackouts run from 2 hours before to 1 hour after each release, and for FOMC until 1.5 hours after the statement. No new trades are opened inside a window, and a resting entry order is cancelled if a window is active. The current calendar covers:

- US CPI, 10 Dec 2026, 15:30 (window 13:30–16:30)
- US jobs report, 8 Jan 2027, 15:30 (window 13:30–16:30)
- US CPI, 13 Jan 2027, 15:30 (window 13:30–16:30)
- FOMC, 27 Jan 2027, 21:00 (window 19:00–22:30)

The calendar runs to 31 Jan 2027. If it is missing or has expired, new trades are refused.

## Backtest

M4 was tested on Binance perpetual data before going live. It came out about breakeven:

- Last 90 days (out-of-sample), BTC and ADA together: about +0.03R per trade on average (within ±0.13R), about +1.0% return. This window was one falling market, and the test had about 40 trades or fewer, too few to be significant
- Long history, May 2020 to December 2026, BTC and ADA: about -0.025R per trade on average (within ±0.036R), and all five tested symbols were negative over the full span

In the test, a maker order counted as filled only if price traded at least 2 basis points through the limit, and live maker fills may be worse than that. Overall the result shows no reliable edge after costs, so version 4 is a small live test, not a proven strategy.

## Kill switch

One command closes every position (reduce-only), cancels all orders, confirms the account is flat and sets a halt, so no new trades open until the owner clears it. Revoking the API key is done manually in the Strike UI.

## Fee discount

This strategy trades with Strike's 6% fee discount via referral code `Sssebi` (taker fee 4.70 bps instead of 5.0).

## Changelog

### 9 Dec 2026 (version 4)

- Strategy changed from the 30-minute swing-breakout (version 3) to M4: a 4-hour RSI(2) pullback with a daily EMA50 trend filter
- Entries are now post-only limit orders (maker) at the signal candle's close, resting for up to 2 hours, instead of entries at the breakout
- Take-profits, the breakeven move and the trailing stop are removed. Exits are now a closed 4-hour candle beyond SMA5 in our favour, or a 28-hour time stop (was 12 hours)
- The stop is now a fixed 2.5 times the 4-hour ATR(14) from the entry, instead of a structure stop
- Entry scans moved from :01 and :31 every hour to every 4 hours at HH:02 UTC; the 03:00–07:00 Riga quiet hours are dropped
- The position manager now also watches resting entry orders, every 20 seconds while one is resting (90 seconds otherwise)
- Backtested markets are BTC and ADA; other Strike markets are not backtested
- News blackout: the rule that closed an open position if a blackout started within 30 minutes is removed. A blackout now only blocks new opens and cancels resting entry orders
- Removed the past FOMC 9 Dec 2026 blackout from the event calendar
- Unchanged: 1% risk per trade and 2% total, two positions, 3x isolated leverage, a stop on every position, the $500,000 volume floor, the 3 basis point spread limit, the 6% daily loss stop, the loss breaker, the 12% drawdown halt and the kill switch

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
