# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T14:07:45.175264+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0277` n `13`; crypto_alt avg `-0.0533` n `240`; crypto_major avg `-0.0396` n `8`; equity avg `0.2218` n `170`; fx avg `-0.0269` n `6`; index avg `0.035` n `27`; metal avg `-0.0354` n `21`; unknown avg `0.0719` n `1262`
- 1h: commodity avg `-0.1162` n `13`; crypto_alt avg `0.022` n `240`; crypto_major avg `-0.3075` n `8`; equity avg `-0.36` n `170`; fx avg `-0.0405` n `6`; index avg `-0.0446` n `27`; metal avg `-0.2244` n `21`; unknown avg `0.3828` n `1260`
- 4h: commodity avg `0.0391` n `13`; crypto_alt avg `0.525` n `240`; crypto_major avg `0.7202` n `8`; equity avg `0.1162` n `170`; fx avg `-0.0987` n `6`; index avg `-0.02` n `27`; metal avg `0.0206` n `21`; unknown avg `0.2815` n `1248`
- 24h: commodity avg `0.5209` n `13`; crypto_alt avg `3.3461` n `240`; crypto_major avg `3.6748` n `8`; equity avg `3.697` n `170`; fx avg `-0.1998` n `6`; index avg `0.3193` n `27`; metal avg `0.6351` n `21`; unknown avg `2.7366` n `1100`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.177`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1363`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1335`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0614`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0602`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0583`, n `668`, weak_sample_signal
