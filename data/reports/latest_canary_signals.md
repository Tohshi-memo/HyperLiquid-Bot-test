# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T11:22:31.657010+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0658` n `13`; crypto_alt avg `-0.1176` n `240`; crypto_major avg `0.0091` n `8`; equity avg `-0.064` n `170`; fx avg `-0.0043` n `6`; index avg `-0.0098` n `27`; metal avg `-0.0263` n `21`; unknown avg `0.9966` n `1278`
- 1h: commodity avg `0.1387` n `13`; crypto_alt avg `0.2612` n `240`; crypto_major avg `0.8562` n `8`; equity avg `0.2306` n `170`; fx avg `-0.0004` n `6`; index avg `0.0157` n `27`; metal avg `-0.0659` n `21`; unknown avg `0.579` n `1262`
- 4h: commodity avg `0.1575` n `13`; crypto_alt avg `0.5296` n `240`; crypto_major avg `0.9924` n `8`; equity avg `1.0081` n `170`; fx avg `0.0311` n `6`; index avg `0.1272` n `27`; metal avg `-0.065` n `21`; unknown avg `0.2756` n `1170`
- 24h: commodity avg `1.0001` n `13`; crypto_alt avg `2.8841` n `240`; crypto_major avg `3.1556` n `8`; equity avg `4.5863` n `170`; fx avg `-0.1121` n `6`; index avg `0.4079` n `27`; metal avg `0.5685` n `21`; unknown avg `2.9933` n `1101`

## Correlations

- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1816`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0836`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0834`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0779`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0753`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0733`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0639`, n `668`, weak_sample_signal
