# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T13:52:43.010260+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.1254` n `13`; crypto_alt avg `-0.0566` n `240`; crypto_major avg `0.09` n `8`; equity avg `0.1576` n `209`; fx avg `-0.0066` n `6`; index avg `0.0242` n `27`; metal avg `0.046` n `21`; unknown avg `0.2714` n `1505`
- 1h: commodity avg `-0.2546` n `13`; crypto_alt avg `-0.2511` n `240`; crypto_major avg `-0.2629` n `8`; equity avg `0.1514` n `209`; fx avg `-0.0355` n `6`; index avg `0.0308` n `27`; metal avg `0.2582` n `21`; unknown avg `0.2444` n `1483`
- 4h: commodity avg `-0.2276` n `13`; crypto_alt avg `0.0074` n `240`; crypto_major avg `0.6694` n `8`; equity avg `-0.1448` n `209`; fx avg `-0.0945` n `6`; index avg `-0.0006` n `27`; metal avg `0.1107` n `21`; unknown avg `5.5675` n `1465`
- 24h: commodity avg `0.5623` n `13`; crypto_alt avg `1.6577` n `240`; crypto_major avg `3.2553` n `8`; equity avg `-1.5936` n `209`; fx avg `-0.1156` n `6`; index avg `-0.2011` n `27`; metal avg `1.1732` n `21`; unknown avg `18.1538` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1638`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1625`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.138`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1344`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1168`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1041`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1022`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1004`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0955`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
