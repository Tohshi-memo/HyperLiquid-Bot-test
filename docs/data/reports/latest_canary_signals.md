# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T18:22:34.309492+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0032` n `13`; crypto_alt avg `-0.2718` n `240`; crypto_major avg `-0.3048` n `8`; equity avg `-0.0177` n `169`; fx avg `-0.0013` n `6`; index avg `-0.0031` n `27`; metal avg `-0.0041` n `21`; unknown avg `-0.2081` n `1276`
- 1h: commodity avg `-0.0475` n `13`; crypto_alt avg `-0.2122` n `240`; crypto_major avg `-0.3073` n `8`; equity avg `-0.0532` n `169`; fx avg `0.0015` n `6`; index avg `-0.0085` n `27`; metal avg `-0.0008` n `21`; unknown avg `-0.1746` n `1234`
- 4h: commodity avg `0.0115` n `13`; crypto_alt avg `0.1534` n `240`; crypto_major avg `-0.7704` n `8`; equity avg `-0.1323` n `169`; fx avg `0.0021` n `6`; index avg `-0.0222` n `27`; metal avg `0.0017` n `21`; unknown avg `0.3529` n `1217`
- 24h: commodity avg `-0.3574` n `13`; crypto_alt avg `-0.3101` n `240`; crypto_major avg `1.2259` n `8`; equity avg `0.2124` n `169`; fx avg `-0.0075` n `6`; index avg `-0.0461` n `27`; metal avg `0.0998` n `21`; unknown avg `0.2547` n `1077`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1634`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1111`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0976`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0919`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0848`, n `668`, weak_sample_signal
