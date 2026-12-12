# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T06:07:27.454381+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.021` n `13`; crypto_alt avg `-0.0848` n `240`; crypto_major avg `-0.0454` n `8`; equity avg `0.0053` n `169`; fx avg `-0.0039` n `6`; index avg `-0.0016` n `27`; metal avg `0.0019` n `21`; unknown avg `0.0213` n `1235`
- 1h: commodity avg `-0.006` n `13`; crypto_alt avg `-0.4638` n `240`; crypto_major avg `-0.1818` n `8`; equity avg `-0.0667` n `169`; fx avg `-0.0015` n `6`; index avg `-0.0029` n `27`; metal avg `0.0073` n `21`; unknown avg `0.0609` n `1235`
- 4h: commodity avg `-0.113` n `13`; crypto_alt avg `-0.0308` n `240`; crypto_major avg `0.1016` n `8`; equity avg `-0.0278` n `169`; fx avg `0.0135` n `6`; index avg `-0.0172` n `27`; metal avg `0.0132` n `21`; unknown avg `-0.1654` n `1223`
- 24h: commodity avg `-0.8922` n `13`; crypto_alt avg `0.8805` n `240`; crypto_major avg `1.0233` n `8`; equity avg `1.9942` n `169`; fx avg `-0.0493` n `6`; index avg `0.2659` n `27`; metal avg `0.6046` n `21`; unknown avg `6.7223` n `950`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1707`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1093`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1068`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0951`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0933`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0922`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0902`, n `668`, weak_sample_signal
