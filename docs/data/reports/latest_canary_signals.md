# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-11T06:37:39.557868+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0504` n `13`; crypto_alt avg `0.2996` n `240`; crypto_major avg `0.3671` n `8`; equity avg `0.2367` n `169`; fx avg `0.01` n `6`; index avg `0.0192` n `27`; metal avg `0.0724` n `21`; unknown avg `0.4708` n `1268`
- 1h: commodity avg `-0.0267` n `13`; crypto_alt avg `-0.0286` n `240`; crypto_major avg `-0.0118` n `8`; equity avg `0.0195` n `169`; fx avg `-0.0292` n `6`; index avg `-0.0111` n `27`; metal avg `0.0355` n `21`; unknown avg `8.2437` n `1232`
- 4h: commodity avg `-0.2679` n `13`; crypto_alt avg `-0.0558` n `240`; crypto_major avg `-0.169` n `8`; equity avg `0.3992` n `169`; fx avg `-0.0807` n `6`; index avg `-0.0185` n `27`; metal avg `0.1712` n `21`; unknown avg `1.6436` n `1204`
- 24h: commodity avg `-0.3063` n `13`; crypto_alt avg `-2.7915` n `240`; crypto_major avg `-3.1625` n `8`; equity avg `-3.8198` n `169`; fx avg `-0.1795` n `6`; index avg `-0.5685` n `27`; metal avg `-1.0954` n `21`; unknown avg `590.5106` n `988`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.162`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1426`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.138`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1202`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1029`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.084`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0799`, n `668`, weak_sample_signal
