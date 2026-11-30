# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T13:37:30.084318+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0565` n `13`; crypto_alt avg `-0.2993` n `239`; crypto_major avg `-0.3824` n `8`; equity avg `-0.3329` n `168`; fx avg `-0.0222` n `6`; index avg `-0.0381` n `27`; metal avg `-0.1369` n `21`; unknown avg `5.2396` n `1263`
- 1h: commodity avg `0.1003` n `13`; crypto_alt avg `-0.1861` n `239`; crypto_major avg `-0.267` n `8`; equity avg `-0.5321` n `168`; fx avg `-0.0365` n `6`; index avg `-0.0571` n `27`; metal avg `-0.1892` n `21`; unknown avg `6.0061` n `1257`
- 4h: commodity avg `-0.0914` n `13`; crypto_alt avg `-0.0052` n `239`; crypto_major avg `-0.2712` n `8`; equity avg `-0.4556` n `168`; fx avg `-0.0993` n `6`; index avg `-0.0372` n `27`; metal avg `-0.2564` n `21`; unknown avg `152.1004` n `1205`
- 24h: commodity avg `0.1653` n `13`; crypto_alt avg `-0.002` n `239`; crypto_major avg `0.1262` n `8`; equity avg `0.7422` n `168`; fx avg `-0.1979` n `6`; index avg `0.1628` n `27`; metal avg `-0.3199` n `20`; unknown avg `13.0707` n `1021`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1418`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1297`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1082`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1051`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0822`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.076`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0689`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0671`, n `668`, weak_sample_signal
