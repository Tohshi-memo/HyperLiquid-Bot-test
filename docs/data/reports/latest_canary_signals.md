# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-12T13:52:25.294563+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0045` n `13`; crypto_alt avg `-0.0169` n `240`; crypto_major avg `-0.0444` n `8`; equity avg `-0.0076` n `169`; fx avg `-0.0005` n `6`; index avg `-0.0004` n `27`; metal avg `0.0014` n `21`; unknown avg `0.9515` n `1277`
- 1h: commodity avg `0.0205` n `13`; crypto_alt avg `-0.1417` n `240`; crypto_major avg `0.0796` n `8`; equity avg `0.0509` n `169`; fx avg `0.0052` n `6`; index avg `0.0034` n `27`; metal avg `0.0064` n `21`; unknown avg `0.3229` n `1261`
- 4h: commodity avg `0.1099` n `13`; crypto_alt avg `-0.3594` n `240`; crypto_major avg `0.3233` n `8`; equity avg `0.1651` n `169`; fx avg `0.0009` n `6`; index avg `0.0031` n `27`; metal avg `0.0169` n `21`; unknown avg `162.2419` n `1229`
- 24h: commodity avg `-0.6009` n `13`; crypto_alt avg `-0.438` n `240`; crypto_major avg `1.6815` n `8`; equity avg `0.607` n `169`; fx avg `-0.0836` n `6`; index avg `0.1429` n `27`; metal avg `0.0792` n `21`; unknown avg `3.662` n `1107`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1679`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1251`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1246`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1098`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1008`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.0957`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
