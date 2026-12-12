# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T03:52:26.451492+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0306` n `13`; crypto_alt avg `0.0056` n `240`; crypto_major avg `-0.1031` n `8`; equity avg `-0.05` n `169`; fx avg `0.0019` n `6`; index avg `-0.0075` n `27`; metal avg `-0.0053` n `21`; unknown avg `0.1605` n `1275`
- 1h: commodity avg `-0.0578` n `13`; crypto_alt avg `0.2117` n `240`; crypto_major avg `0.0986` n `8`; equity avg `0.0278` n `169`; fx avg `0.0196` n `6`; index avg `-0.009` n `27`; metal avg `0.0083` n `21`; unknown avg `-0.4` n `1261`
- 4h: commodity avg `-0.112` n `13`; crypto_alt avg `-0.1292` n `240`; crypto_major avg `0.3765` n `8`; equity avg `0.2176` n `169`; fx avg `0.0324` n `6`; index avg `0.0065` n `27`; metal avg `0.026` n `21`; unknown avg `2.7358` n `1251`
- 24h: commodity avg `-1.1747` n `13`; crypto_alt avg `1.2701` n `240`; crypto_major avg `0.6462` n `8`; equity avg `1.9981` n `169`; fx avg `-0.0894` n `6`; index avg `0.2482` n `27`; metal avg `0.7134` n `21`; unknown avg `216.2332` n `956`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1722`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1156`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1123`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0988`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0936`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0928`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
