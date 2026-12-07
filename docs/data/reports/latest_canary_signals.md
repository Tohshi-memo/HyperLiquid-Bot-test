# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T00:52:25.351622+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0236` n `13`; crypto_alt avg `-0.0119` n `240`; crypto_major avg `0.0626` n `8`; equity avg `-0.1449` n `169`; fx avg `-0.0002` n `6`; index avg `-0.0638` n `27`; metal avg `-0.0884` n `21`; unknown avg `1.4813` n `1271`
- 1h: commodity avg `-0.0074` n `13`; crypto_alt avg `0.043` n `240`; crypto_major avg `0.1812` n `8`; equity avg `-0.8965` n `169`; fx avg `-0.0067` n `6`; index avg `-0.1873` n `27`; metal avg `-0.0475` n `21`; unknown avg `259.739` n `1241`
- 4h: commodity avg `-0.1289` n `13`; crypto_alt avg `-0.5495` n `240`; crypto_major avg `-0.6308` n `8`; equity avg `-1.073` n `169`; fx avg `-0.068` n `6`; index avg `-0.1696` n `27`; metal avg `0.1456` n `21`; unknown avg `0.8696` n `1195`
- 24h: commodity avg `-0.0533` n `13`; crypto_alt avg `4.2498` n `240`; crypto_major avg `6.3392` n `8`; equity avg `0.829` n `169`; fx avg `-0.0436` n `6`; index avg `0.0708` n `27`; metal avg `0.3124` n `21`; unknown avg `65.0472` n `1033`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1786`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1553`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1486`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1141`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.1071`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0938`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0901`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0725`, n `668`, weak_sample_signal
