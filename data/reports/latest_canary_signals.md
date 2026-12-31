# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T23:07:35.761022+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0966` n `13`; crypto_alt avg `-0.1323` n `240`; crypto_major avg `-0.3016` n `8`; equity avg `0.0279` n `212`; fx avg `0.0021` n `6`; index avg `0.0` n `27`; metal avg `0.0001` n `21`; unknown avg `0.1571` n `1480`
- 1h: commodity avg `0.0568` n `13`; crypto_alt avg `0.117` n `240`; crypto_major avg `-0.1253` n `8`; equity avg `-0.0029` n `212`; fx avg `0.0081` n `6`; index avg `0.0063` n `27`; metal avg `-0.0002` n `21`; unknown avg `2.032` n `1480`
- 4h: commodity avg `0.0861` n `13`; crypto_alt avg `0.7085` n `240`; crypto_major avg `0.619` n `8`; equity avg `0.3959` n `212`; fx avg `0.0085` n `6`; index avg `0.0309` n `27`; metal avg `-0.0544` n `21`; unknown avg `0.3237` n `1202`
- 24h: commodity avg `0.9314` n `13`; crypto_alt avg `-0.1267` n `240`; crypto_major avg `0.5052` n `8`; equity avg `-1.0502` n `212`; fx avg `-0.1273` n `6`; index avg `-0.119` n `27`; metal avg `1.3132` n `21`; unknown avg `2.2849` n `1127`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1456`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.142`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1364`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1308`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1295`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1147`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1094`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1059`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0936`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0927`, n `668`, weak_sample_signal
