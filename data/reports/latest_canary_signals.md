# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T00:37:34.669485+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0183` n `13`; crypto_alt avg `-0.1991` n `240`; crypto_major avg `-0.1179` n `8`; equity avg `0.0026` n `169`; fx avg `-0.0259` n `6`; index avg `0.0163` n `27`; metal avg `0.0998` n `21`; unknown avg `0.6818` n `1272`
- 1h: commodity avg `-0.0305` n `13`; crypto_alt avg `-0.1083` n `240`; crypto_major avg `-0.5641` n `8`; equity avg `-0.1694` n `169`; fx avg `-0.0485` n `6`; index avg `-0.0276` n `27`; metal avg `-0.0767` n `21`; unknown avg `0.7281` n `1238`
- 4h: commodity avg `0.0783` n `13`; crypto_alt avg `1.6987` n `240`; crypto_major avg `1.2324` n `8`; equity avg `2.5136` n `169`; fx avg `-0.0422` n `6`; index avg `0.2134` n `27`; metal avg `0.4478` n `21`; unknown avg `45.1994` n `1138`
- 24h: commodity avg `-0.1713` n `13`; crypto_alt avg `0.5953` n `240`; crypto_major avg `3.2082` n `8`; equity avg `3.3616` n `169`; fx avg `-0.0065` n `6`; index avg `0.2147` n `27`; metal avg `0.5908` n `21`; unknown avg `152.8724` n `1006`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1177`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0992`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0953`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0939`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0903`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0774`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0768`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
