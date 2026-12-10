# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-10T21:52:36.624340+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0323` n `13`; crypto_alt avg `-0.1874` n `240`; crypto_major avg `-0.262` n `8`; equity avg `-0.2179` n `169`; fx avg `-0.0315` n `6`; index avg `-0.0185` n `27`; metal avg `-0.0493` n `21`; unknown avg `0.8702` n `1272`
- 1h: commodity avg `-0.0777` n `13`; crypto_alt avg `-0.2861` n `240`; crypto_major avg `-0.3` n `8`; equity avg `-0.8772` n `169`; fx avg `0.0042` n `6`; index avg `-0.0693` n `27`; metal avg `-0.1685` n `21`; unknown avg `6.0994` n `1224`
- 4h: commodity avg `-0.0683` n `13`; crypto_alt avg `-0.9201` n `240`; crypto_major avg `-1.0181` n `8`; equity avg `-1.6827` n `169`; fx avg `-0.1029` n `6`; index avg `-0.1737` n `27`; metal avg `-0.4394` n `21`; unknown avg `3.5572` n `1178`
- 24h: commodity avg `0.053` n `13`; crypto_alt avg `-1.5542` n `240`; crypto_major avg `-3.4193` n `8`; equity avg `-4.6667` n `169`; fx avg `-0.1982` n `6`; index avg `-0.5524` n `27`; metal avg `-1.4367` n `21`; unknown avg `560.4019` n `1050`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1755`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1504`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1346`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0803`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0792`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.077`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0722`, n `668`, weak_sample_signal
