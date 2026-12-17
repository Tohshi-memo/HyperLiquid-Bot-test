# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T20:22:37.780312+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0236` n `13`; crypto_alt avg `0.1511` n `240`; crypto_major avg `0.3234` n `8`; equity avg `0.1376` n `170`; fx avg `-0.0048` n `6`; index avg `0.0121` n `27`; metal avg `-0.01` n `21`; unknown avg `4.8461` n `1279`
- 1h: commodity avg `0.0313` n `13`; crypto_alt avg `-0.042` n `240`; crypto_major avg `0.084` n `8`; equity avg `0.3458` n `170`; fx avg `0.0244` n `6`; index avg `0.0346` n `27`; metal avg `0.0073` n `21`; unknown avg `8.9112` n `1249`
- 4h: commodity avg `0.1371` n `13`; crypto_alt avg `1.2343` n `240`; crypto_major avg `0.9513` n `8`; equity avg `0.6617` n `170`; fx avg `0.0205` n `6`; index avg `0.12` n `27`; metal avg `0.1989` n `21`; unknown avg `1.2373` n `1244`
- 24h: commodity avg `0.2913` n `13`; crypto_alt avg `6.1881` n `240`; crypto_major avg `5.9512` n `8`; equity avg `5.2392` n `170`; fx avg `-0.1013` n `6`; index avg `0.4972` n `27`; metal avg `0.8428` n `21`; unknown avg `4.0407` n `1096`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1936`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1874`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1783`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1627`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1574`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1386`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0896`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.073`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.068`, n `668`, weak_sample_signal
