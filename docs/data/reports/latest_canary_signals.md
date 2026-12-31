# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T15:22:28.595933+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.14` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0589` n `13`; crypto_alt avg `-0.2736` n `240`; crypto_major avg `-0.2022` n `8`; equity avg `-0.233` n `209`; fx avg `-0.0164` n `6`; index avg `-0.0374` n `27`; metal avg `-0.0901` n `21`; unknown avg `0.1389` n `1505`
- 1h: commodity avg `0.1819` n `13`; crypto_alt avg `-1.125` n `240`; crypto_major avg `-0.8929` n `8`; equity avg `-0.3302` n `209`; fx avg `-0.0123` n `6`; index avg `-0.0278` n `27`; metal avg `-0.0352` n `21`; unknown avg `3.3438` n `1479`
- 4h: commodity avg `-0.0633` n `13`; crypto_alt avg `-1.149` n `240`; crypto_major avg `-0.8057` n `8`; equity avg `-0.4849` n `209`; fx avg `-0.0546` n `6`; index avg `-0.0222` n `27`; metal avg `0.4923` n `21`; unknown avg `3.4143` n `1461`
- 24h: commodity avg `0.9018` n `13`; crypto_alt avg `0.4793` n `240`; crypto_major avg `2.3906` n `8`; equity avg `-1.2581` n `209`; fx avg `-0.1329` n `6`; index avg `-0.1554` n `27`; metal avg `1.3371` n `21`; unknown avg `16.8199` n `1089`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.151`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1493`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1358`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1311`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1302`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1052`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1045`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0977`, n `668`, weak_sample_signal
