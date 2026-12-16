# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T12:52:33.505220+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0479` n `13`; crypto_alt avg `-0.0915` n `240`; crypto_major avg `-0.2022` n `8`; equity avg `0.0281` n `169`; fx avg `0.0005` n `6`; index avg `0.0026` n `27`; metal avg `0.0195` n `21`; unknown avg `0.1381` n `1281`
- 1h: commodity avg `0.0618` n `13`; crypto_alt avg `0.2616` n `240`; crypto_major avg `-0.116` n `8`; equity avg `0.424` n `169`; fx avg `-0.0154` n `6`; index avg `0.0538` n `27`; metal avg `0.0822` n `21`; unknown avg `0.0318` n `1252`
- 4h: commodity avg `0.2498` n `13`; crypto_alt avg `-0.2386` n `240`; crypto_major avg `-0.6782` n `8`; equity avg `0.3969` n `169`; fx avg `-0.0767` n `6`; index avg `0.048` n `27`; metal avg `0.0158` n `21`; unknown avg `-0.1756` n `1248`
- 24h: commodity avg `0.2223` n `13`; crypto_alt avg `-0.9563` n `240`; crypto_major avg `-1.9097` n `8`; equity avg `0.5733` n `169`; fx avg `0.0022` n `6`; index avg `-0.0539` n `27`; metal avg `-0.3182` n `21`; unknown avg `43.6729` n `1148`

## Correlations

- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1598`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.156`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1399`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1369`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0879`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0559`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `0.0523`, n `668`, weak_sample_signal
