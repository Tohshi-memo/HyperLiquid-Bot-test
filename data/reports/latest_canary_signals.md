# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T12:37:33.012631+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0715` n `13`; crypto_alt avg `0.2963` n `240`; crypto_major avg `0.5461` n `8`; equity avg `0.1794` n `209`; fx avg `-0.0145` n `6`; index avg `0.0192` n `27`; metal avg `0.0344` n `21`; unknown avg `0.5928` n `1505`
- 1h: commodity avg `-0.0341` n `13`; crypto_alt avg `0.2176` n `240`; crypto_major avg `0.188` n `8`; equity avg `-0.0963` n `209`; fx avg `-0.0238` n `6`; index avg `0.0003` n `27`; metal avg `-0.1182` n `21`; unknown avg `0.1181` n `1465`
- 4h: commodity avg `0.2473` n `13`; crypto_alt avg `0.0849` n `240`; crypto_major avg `0.5316` n `8`; equity avg `-0.0014` n `209`; fx avg `0.0529` n `6`; index avg `0.0123` n `27`; metal avg `-0.0912` n `21`; unknown avg `4.3566` n `1445`
- 24h: commodity avg `0.6663` n `13`; crypto_alt avg `1.926` n `240`; crypto_major avg `3.5108` n `8`; equity avg `-1.675` n `209`; fx avg `-0.0712` n `6`; index avg `-0.2139` n `27`; metal avg `1.0996` n `21`; unknown avg `16.9499` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.164`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1626`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1381`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.135`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.112`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0999`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0992`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0952`, n `668`, weak_sample_signal
