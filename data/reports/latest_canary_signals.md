# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T08:07:38.377930+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.8` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0245` n `13`; crypto_alt avg `-0.208` n `240`; crypto_major avg `-0.1913` n `8`; equity avg `-0.2251` n `169`; fx avg `-0.0022` n `6`; index avg `-0.0238` n `27`; metal avg `-0.127` n `21`; unknown avg `28.8092` n `1236`
- 1h: commodity avg `0.1169` n `13`; crypto_alt avg `0.5302` n `240`; crypto_major avg `0.9437` n `8`; equity avg `0.1142` n `169`; fx avg `0.031` n `6`; index avg `0.0059` n `27`; metal avg `0.1159` n `21`; unknown avg `11.7854` n `1238`
- 4h: commodity avg `0.081` n `13`; crypto_alt avg `0.325` n `240`; crypto_major avg `1.1236` n `8`; equity avg `0.0568` n `169`; fx avg `0.0529` n `6`; index avg `-0.0205` n `27`; metal avg `-0.0579` n `21`; unknown avg `6.3843` n `1196`
- 24h: commodity avg `-0.1214` n `13`; crypto_alt avg `-1.1658` n `240`; crypto_major avg `0.6469` n `8`; equity avg `-1.9694` n `169`; fx avg `0.0861` n `6`; index avg `-0.127` n `27`; metal avg `-0.1649` n `21`; unknown avg `0.8975` n `1092`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1543`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1099`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1089`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1026`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0826`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
