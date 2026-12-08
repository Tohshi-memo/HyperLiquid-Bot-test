# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T11:52:26.348632+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0598` n `13`; crypto_alt avg `-0.0922` n `240`; crypto_major avg `-0.1815` n `8`; equity avg `-0.0849` n `169`; fx avg `-0.0294` n `6`; index avg `-0.0066` n `27`; metal avg `0.0157` n `21`; unknown avg `6.0052` n `1274`
- 1h: commodity avg `-0.1053` n `13`; crypto_alt avg `0.0989` n `240`; crypto_major avg `0.5552` n `8`; equity avg `0.3223` n `169`; fx avg `-0.0436` n `6`; index avg `0.042` n `27`; metal avg `0.0199` n `21`; unknown avg `3.1006` n `1256`
- 4h: commodity avg `0.0245` n `13`; crypto_alt avg `0.598` n `240`; crypto_major avg `0.6574` n `8`; equity avg `-0.3707` n `169`; fx avg `-0.0518` n `6`; index avg `-0.0137` n `27`; metal avg `-0.11` n `21`; unknown avg `2.347` n `1206`
- 24h: commodity avg `-0.435` n `13`; crypto_alt avg `1.4311` n `240`; crypto_major avg `-1.1317` n `8`; equity avg `2.9473` n `169`; fx avg `0.044` n `6`; index avg `0.0156` n `27`; metal avg `-0.0754` n `21`; unknown avg `11.6024` n `1132`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1126`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1012`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.101`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0783`, n `668`, weak_sample_signal
