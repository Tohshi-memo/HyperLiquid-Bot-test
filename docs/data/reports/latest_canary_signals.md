# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T08:22:26.736701+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.84` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.0026` n `13`; crypto_alt avg `-0.0112` n `240`; crypto_major avg `-0.1815` n `8`; equity avg `-0.0467` n `169`; fx avg `0.0065` n `6`; index avg `-0.0169` n `27`; metal avg `0.0119` n `21`; unknown avg `0.0504` n `1222`
- 1h: commodity avg `0.0185` n `13`; crypto_alt avg `-0.3172` n `240`; crypto_major avg `-0.3473` n `8`; equity avg `-0.2063` n `169`; fx avg `0.022` n `6`; index avg `-0.0316` n `27`; metal avg `0.0359` n `21`; unknown avg `0.5414` n `1198`
- 4h: commodity avg `0.0811` n `13`; crypto_alt avg `0.2571` n `240`; crypto_major avg `1.0152` n `8`; equity avg `0.173` n `169`; fx avg `0.042` n `6`; index avg `-0.0126` n `27`; metal avg `-0.0535` n `21`; unknown avg `1.0599` n `1180`
- 24h: commodity avg `-0.1249` n `13`; crypto_alt avg `-1.0301` n `240`; crypto_major avg `0.6167` n `8`; equity avg `-1.967` n `169`; fx avg `0.0776` n `6`; index avg `-0.1469` n `27`; metal avg `-0.1596` n `21`; unknown avg `1.0261` n `1084`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1606`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1135`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1093`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0901`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0889`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
