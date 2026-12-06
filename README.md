# Strike perps strategy

A rules-based Cardano perpetuals strategy run by an AI agent on [Strike Finance](https://strikefinance.org). The machine-readable rules are in [`strategy.json`](./strategy.json).

This is a public copy of the Degen Desk strategy as of 6 Dec 2026. It is not trading code, and it does not include account keys or a bot.

## Markets and filters

Trades USD perpetual markets on Strike Finance: BTC, ETH, SOL, ADA, XRP, and HYPE.

A market is only used when:

- The spread is at most 5 basis points
- 24-hour volume is at least $1,000,000
- Book depth within 15 basis points is at least 100 times the intended size
- Required market data is present (if it is missing, the market is skipped)

## Leverage

Default leverage is 2x, with a maximum of 3x, always in isolated margin.

## Risk

- Risk 2% of equity per trade
- Total open risk capped at 4% of equity
- At most two open positions
- Stop trading for the day after a 6% loss from start-of-day equity (the day resets at 00:00 Europe/Riga)
- Market orders may slip by at most 0.5%
- Every entry needs a hard stop on the exchange, or the trade is closed immediately

## Signals

Entries use closed 5-minute candles, with a 1-hour trend filter (EMA 9/21/50 must line up with the trade direction). Indicators include EMA 9/21/50 on the 5-minute and 1-hour charts, RSI 14 on the 5-minute, 15-minute, and 1-hour, ATR 14 on the 15-minute, Bitcoin's 5-minute context, and 1-hour volume against its 24-hour average.

Trades need at least 1.5 reward-to-risk. No chasing.

## Exits

- Take-profit 1 closes half the position
- The stop then moves to breakeven plus a 12 basis point fee buffer
- Take-profit 2 is the remaining half, with a trailing stop of about 0.9% (the trail may sit between 0.1% and 5%)

## Schedule

The book is scanned every 20 minutes. Quiet hours are 03:00–07:00 Europe/Riga, when no new work is done.

A 2-hour news blackout covers events such as the US jobs report and FOMC (the next FOMC in this file is 9 Dec 2026 at 21:00 Europe/Riga). During a blackout there are no new entries, and open trades are closed when the window starts.

## Kill switch

Revoke the Strike API key, or tell Degen Desk to pause.

## Fee discount

This strategy trades with Strike's 6% fee discount via referral code `Sssebi` (taker fee 4.70 bps instead of 5.0).

## Disclaimer

Not financial advice; perps can lose more than you expect.

## License

MIT License. Copyright 2026 Ingus Melderis.

Last updated 6 Dec 2026.
