# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T06:22:31.028724+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `3.25` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0184` n `13`; crypto_alt avg `0.0453` n `240`; crypto_major avg `0.1068` n `8`; equity avg `-0.0059` n `169`; fx avg `0.0126` n `6`; index avg `-0.0052` n `27`; metal avg `0.0479` n `21`; unknown avg `-0.0946` n `1268`
- 1h: commodity avg `-0.0371` n `13`; crypto_alt avg `0.2653` n `240`; crypto_major avg `0.237` n `8`; equity avg `0.1396` n `169`; fx avg `0.0247` n `6`; index avg `0.016` n `27`; metal avg `-0.0027` n `21`; unknown avg `3.4243` n `1232`
- 4h: commodity avg `-0.0982` n `13`; crypto_alt avg `-0.3832` n `240`; crypto_major avg `0.0359` n `8`; equity avg `-0.6388` n `169`; fx avg `0.014` n `6`; index avg `-0.0605` n `27`; metal avg `0.0608` n `21`; unknown avg `0.1397` n `1218`
- 24h: commodity avg `0.1507` n `13`; crypto_alt avg `-1.7343` n `240`; crypto_major avg `-0.7738` n `8`; equity avg `-2.2912` n `169`; fx avg `0.0693` n `6`; index avg `-0.1703` n `27`; metal avg `-0.3404` n `21`; unknown avg `1.0585` n `1082`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1283`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1231`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1071`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.1063`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0939`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0924`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0861`, n `668`, weak_sample_signal
