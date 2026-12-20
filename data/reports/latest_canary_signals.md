# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T12:00:29.090932+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0023` n `13`; crypto_alt avg `-0.1351` n `240`; crypto_major avg `-0.0688` n `8`; equity avg `-0.0392` n `170`; fx avg `0.0006` n `6`; index avg `-0.002` n `27`; metal avg `-0.002` n `21`; unknown avg `0.0149` n `1261`
- 1h: commodity avg `0.0157` n `13`; crypto_alt avg `-0.1137` n `240`; crypto_major avg `0.2088` n `8`; equity avg `0.0144` n `170`; fx avg `0.0041` n `6`; index avg `0.001` n `27`; metal avg `0.0004` n `21`; unknown avg `0.0336` n `1263`
- 4h: commodity avg `-0.0035` n `13`; crypto_alt avg `-0.7397` n `240`; crypto_major avg `0.0241` n `8`; equity avg `-0.2776` n `170`; fx avg `0.0029` n `6`; index avg `-0.0165` n `27`; metal avg `0.0029` n `21`; unknown avg `0.4377` n `1254`
- 24h: commodity avg `0.0477` n `13`; crypto_alt avg `-1.3531` n `240`; crypto_major avg `-0.7616` n `8`; equity avg `-0.5304` n `170`; fx avg `0.0` n `6`; index avg `-0.0275` n `27`; metal avg `-0.0448` n `21`; unknown avg `-0.5125` n `986`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0882`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0851`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0765`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0649`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0565`, n `668`, weak_sample_signal
