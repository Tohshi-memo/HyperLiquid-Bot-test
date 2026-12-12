# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T20:22:30.115212+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0025` n `13`; crypto_alt avg `-0.0849` n `240`; crypto_major avg `0.0115` n `8`; equity avg `0.0096` n `169`; fx avg `-0.0015` n `6`; index avg `-0.0014` n `27`; metal avg `0.0025` n `21`; unknown avg `0.42` n `1270`
- 1h: commodity avg `-0.0293` n `13`; crypto_alt avg `0.2419` n `240`; crypto_major avg `0.1008` n `8`; equity avg `0.0191` n `169`; fx avg `-0.0015` n `6`; index avg `0.0007` n `27`; metal avg `-0.0045` n `21`; unknown avg `6.0885` n `1248`
- 4h: commodity avg `0.0488` n `13`; crypto_alt avg `-0.0401` n `240`; crypto_major avg `-0.6264` n `8`; equity avg `-0.0425` n `169`; fx avg `0.0036` n `6`; index avg `-0.0115` n `27`; metal avg `-0.0143` n `21`; unknown avg `2.7942` n `1212`
- 24h: commodity avg `-0.0882` n `13`; crypto_alt avg `0.4583` n `240`; crypto_major avg `1.7321` n `8`; equity avg `0.8191` n `169`; fx avg `-0.0182` n `6`; index avg `0.0275` n `27`; metal avg `0.1139` n `21`; unknown avg `1.5613` n `1073`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1613`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1309`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1126`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0968`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0888`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0871`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0835`, n `668`, weak_sample_signal
