# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T11:37:24.813032+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0017` n `13`; crypto_alt avg `-0.0599` n `240`; crypto_major avg `0.0387` n `8`; equity avg `0.0125` n `169`; fx avg `0.0005` n `6`; index avg `0.0004` n `27`; metal avg `0.0024` n `21`; unknown avg `0.2651` n `1277`
- 1h: commodity avg `-0.0184` n `13`; crypto_alt avg `-0.1097` n `240`; crypto_major avg `0.1763` n `8`; equity avg `0.0581` n `169`; fx avg `-0.0049` n `6`; index avg `0.0077` n `27`; metal avg `0.0058` n `21`; unknown avg `-0.1422` n `1263`
- 4h: commodity avg `0.039` n `13`; crypto_alt avg `-0.2363` n `240`; crypto_major avg `0.1779` n `8`; equity avg `0.0857` n `169`; fx avg `-0.0086` n `6`; index avg `0.0023` n `27`; metal avg `-0.0158` n `21`; unknown avg `0.2027` n `1221`
- 24h: commodity avg `-0.683` n `13`; crypto_alt avg `-0.3258` n `240`; crypto_major avg `0.9693` n `8`; equity avg `0.249` n `169`; fx avg `-0.122` n `6`; index avg `0.0975` n `27`; metal avg `-0.0939` n `21`; unknown avg `3.6183` n `1111`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1682`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1197`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.108`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0995`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0958`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0919`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.089`, n `668`, weak_sample_signal
