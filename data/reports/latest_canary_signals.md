# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T09:07:36.836917+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0108` n `13`; crypto_alt avg `0.0331` n `240`; crypto_major avg `0.2311` n `8`; equity avg `0.0368` n `169`; fx avg `0.0019` n `6`; index avg `0.0011` n `27`; metal avg `0.0028` n `21`; unknown avg `0.0813` n `1263`
- 1h: commodity avg `-0.0327` n `13`; crypto_alt avg `0.0226` n `240`; crypto_major avg `0.2261` n `8`; equity avg `-0.0269` n `169`; fx avg `0.0061` n `6`; index avg `-0.0015` n `27`; metal avg `-0.0204` n `21`; unknown avg `0.2446` n `1223`
- 4h: commodity avg `-0.1073` n `13`; crypto_alt avg `-0.5669` n `240`; crypto_major avg `0.057` n `8`; equity avg `-0.0025` n `169`; fx avg `-0.0023` n `6`; index avg `0.0025` n `27`; metal avg `-0.0226` n `21`; unknown avg `0.1103` n `1199`
- 24h: commodity avg `-0.8374` n `13`; crypto_alt avg `1.3302` n `240`; crypto_major avg `1.8277` n `8`; equity avg `2.364` n `169`; fx avg `-0.1295` n `6`; index avg `0.3191` n `27`; metal avg `0.2197` n `21`; unknown avg `2.5267` n `1112`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1701`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1049`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1001`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0967`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0943`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
