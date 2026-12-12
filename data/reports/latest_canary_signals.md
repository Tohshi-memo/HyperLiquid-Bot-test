# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T14:07:27.759923+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.008` n `13`; crypto_alt avg `0.2996` n `240`; crypto_major avg `0.1589` n `8`; equity avg `0.0126` n `169`; fx avg `-0.0006` n `6`; index avg `0.0024` n `27`; metal avg `0.0015` n `21`; unknown avg `0.0739` n `1261`
- 1h: commodity avg `0.0323` n `13`; crypto_alt avg `0.1857` n `240`; crypto_major avg `0.1677` n `8`; equity avg `0.0676` n `169`; fx avg `0.0009` n `6`; index avg `0.0087` n `27`; metal avg `0.0103` n `21`; unknown avg `-0.153` n `1261`
- 4h: commodity avg `0.0477` n `13`; crypto_alt avg `0.0043` n `240`; crypto_major avg `0.3793` n `8`; equity avg `0.1444` n `169`; fx avg `0.0022` n `6`; index avg `0.0044` n `27`; metal avg `0.0014` n `21`; unknown avg `162.2445` n `1229`
- 24h: commodity avg `-0.5204` n `13`; crypto_alt avg `0.0471` n `240`; crypto_major avg `2.2591` n `8`; equity avg `0.6643` n `169`; fx avg `-0.0795` n `6`; index avg `0.1514` n `27`; metal avg `0.1763` n `21`; unknown avg `3.8273` n `1107`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1674`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1252`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1185`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1129`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0997`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0959`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0951`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0913`, n `668`, weak_sample_signal
