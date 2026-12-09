# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T23:22:29.027258+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0314` n `13`; crypto_alt avg `0.0429` n `240`; crypto_major avg `0.0168` n `8`; equity avg `-0.043` n `169`; fx avg `0.0052` n `6`; index avg `0.0063` n `27`; metal avg `0.0554` n `21`; unknown avg `4.0258` n `1272`
- 1h: commodity avg `0.0396` n `13`; crypto_alt avg `0.0574` n `240`; crypto_major avg `0.2814` n `8`; equity avg `0.2861` n `169`; fx avg `0.0098` n `6`; index avg `-0.001` n `27`; metal avg `-0.0674` n `21`; unknown avg `-0.2997` n `1216`
- 4h: commodity avg `0.0349` n `13`; crypto_alt avg `1.1926` n `240`; crypto_major avg `1.4767` n `8`; equity avg `2.2985` n `169`; fx avg `0.0688` n `6`; index avg `0.2` n `27`; metal avg `0.7745` n `21`; unknown avg `0.3406` n `1130`
- 24h: commodity avg `-0.1848` n `13`; crypto_alt avg `0.5263` n `240`; crypto_major avg `3.4311` n `8`; equity avg `3.4714` n `169`; fx avg `0.1115` n `6`; index avg `0.2199` n `27`; metal avg `0.6621` n `21`; unknown avg `151.9949` n `1014`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1282`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1011`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0957`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0814`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0804`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.078`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
