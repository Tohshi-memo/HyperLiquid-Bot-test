# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T17:52:33.602688+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.046` n `13`; crypto_alt avg `0.0194` n `240`; crypto_major avg `0.1863` n `8`; equity avg `0.3314` n `169`; fx avg `-0.001` n `6`; index avg `0.0307` n `27`; metal avg `0.0015` n `21`; unknown avg `-0.1001` n `1271`
- 1h: commodity avg `0.0175` n `13`; crypto_alt avg `0.5272` n `240`; crypto_major avg `1.121` n `8`; equity avg `0.7814` n `169`; fx avg `-0.0088` n `6`; index avg `0.0542` n `27`; metal avg `0.0416` n `21`; unknown avg `1.6688` n `1254`
- 4h: commodity avg `-0.0495` n `13`; crypto_alt avg `-1.0753` n `240`; crypto_major avg `-0.9307` n `8`; equity avg `-0.2755` n `169`; fx avg `0.0545` n `6`; index avg `-0.0235` n `27`; metal avg `-0.1218` n `21`; unknown avg `40.3287` n `1240`
- 24h: commodity avg `0.041` n `13`; crypto_alt avg `1.1916` n `240`; crypto_major avg `-0.5086` n `8`; equity avg `4.7097` n `169`; fx avg `0.1304` n `6`; index avg `0.1508` n `27`; metal avg `-0.0` n `21`; unknown avg `11.1025` n `1128`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1396`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1284`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1037`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.095`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0935`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0835`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
